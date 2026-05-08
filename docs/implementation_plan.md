# syntax_trainer Implementation Plan

## Goal

Build a standalone Go CLI tool that helps reinforce programming syntax through short drills, starting with Java. The tool uses JSON-backed exercise packs, a fairly-strict grader, and spaced repetition.

## Project Layout

```text
syntax_trainer/
  cmd/
    syntax-trainer/
      main.go
  internal/
    app/
      app.go
      commands.go
    content/
      loader.go
      validate.go
      types.go
    grader/
      grade.go
      normalize.go
      feedback.go
    scheduler/
      scheduler.go
      queue.go
      types.go
    session/
      practice.go
      review.go
      topic.go
      mistakes.go
      stats.go
    ui/
      input.go
      output.go
      render.go
  data/
    packs/
      java/
        basics.json
        control_flow.json
        methods.json
    progress.json
  tests/
    sampledata/
      valid_pack.json
      invalid_pack.json
  go.mod
  README.md
```

## Package Responsibilities

### `cmd/syntax-trainer/main.go`
1. Parse CLI args
2. Construct app
3. Dispatch command
4. Exit with proper status codes

### `internal/app`
1. Wire dependencies together
2. Load packs and progress
3. Route commands like `practice`, `review`, `stats`

### `internal/content`
1. Define exercise structs
2. Load JSON pack files
3. Validate required fields and uniqueness
4. Return filtered exercises by language/topic/mode

### `internal/grader`
1. Normalize user input
2. Compare against canonical answers
3. Run token-based checks
4. Return pass/fail plus precise failure reasons

### `internal/scheduler`
1. Read per-card progress state
2. Determine due cards
3. Update intervals after answers
4. Requeue missed cards inside a session

### `internal/session`
1. Build session card queues
2. Run prompt/answer/grade loop
3. Apply spaced repetition updates
4. Produce session summaries

### `internal/ui`
1. Print prompts and results
2. Capture multiline input
3. Show stats in readable terminal format

## Commands

### `syntax-trainer practice`
1. Load due cards first
2. Fill remaining session with unseen cards
3. Default session size: 10
4. Mixed modes allowed, but V1 can start with recall only

### `syntax-trainer review`
1. Show due cards only
2. No new cards unless user passes a flag later

### `syntax-trainer topic loops`
1. Restrict to topic
2. Prefer due cards in that topic
3. Fill with unseen topic cards

### `syntax-trainer mistakes`
1. Pull cards with recent incorrect answers
2. Prefer lowest accuracy cards first

### `syntax-trainer stats`
1. Cards seen
2. Accuracy
3. Due today
4. Weakest topics
5. Current streak

### `syntax-trainer list`
1. Languages
2. Topics
3. Modes
4. Card counts per topic

## CLI UX

Recommended session flow:
1. Print card number, topic, mode
2. Print prompt and instruction
3. Accept multiline answer
4. End input with sentinel line `:done`
5. Grade answer
6. Show `Correct` or `Incorrect`
7. Show canonical answer
8. Show explanation
9. If correct, ask self-rating: `easy` or `hard`
10. Move to next card
11. Print final summary

## Core Go Structs

### `internal/content/types.go`
```go
package content

type Exercise struct {
	ID               string   `json:"id"`
	Language         string   `json:"language"`
	Topic            string   `json:"topic"`
	Mode             string   `json:"mode"`
	Prompt           string   `json:"prompt"`
	Instruction      string   `json:"instruction"`
	Answers          []string `json:"answers"`
	AlternateAnswers []string `json:"alternate_answers"`
	Strictness       string   `json:"strictness"`
	Checks           Checks   `json:"checks"`
	Explanation      string   `json:"explanation"`
	Difficulty       int      `json:"difficulty"`
	Tags             []string `json:"tags"`
	BrokenCode       string   `json:"broken_code,omitempty"`
	Pseudocode       string   `json:"pseudocode,omitempty"`
}

type Checks struct {
	NormalizeWhitespace bool     `json:"normalize_whitespace"`
	RequireTokens       []string `json:"require_tokens"`
	ForbidTokens        []string `json:"forbid_tokens"`
}
```

### `internal/scheduler/types.go`
```go
package scheduler

type CardProgress struct {
	Seen         int     `json:"seen"`
	Correct      int     `json:"correct"`
	Incorrect    int     `json:"incorrect"`
	Streak       int     `json:"streak"`
	Ease         float64 `json:"ease"`
	IntervalDays int     `json:"interval_days"`
	DueOn        string  `json:"due_on"`
	LastResult   string  `json:"last_result"`
	LastMode     string  `json:"last_mode,omitempty"`
}

type ProgressStore struct {
	Cards map[string]CardProgress `json:"cards"`
}
```

### `internal/grader/grade.go`
```go
package grader

type Result struct {
	Passed         bool
	MatchedAnswer  string
	FailureReasons []string
	MissingTokens  []string
	ForbiddenFound []string
}
```

## JSON Pack Format

Example `data/packs/java/control_flow.json`:

```json
[
  {
    "id": "java-if-else-positive-check",
    "language": "java",
    "topic": "control_flow",
    "mode": "recall",
    "prompt": "Write a Java if/else statement that prints \"positive\" when x > 0, otherwise prints \"not positive\".",
    "instruction": "Return only the code snippet.",
    "answers": [
      "if (x > 0) {\n    System.out.println(\"positive\");\n} else {\n    System.out.println(\"not positive\");\n}"
    ],
    "alternate_answers": [],
    "strictness": "fairly_strict",
    "checks": {
      "normalize_whitespace": true,
      "require_tokens": ["if", "(", "x > 0", ")", "else", "System.out.println"],
      "forbid_tokens": []
    },
    "explanation": "Java if/else requires parentheses around the condition and braces around each branch.",
    "difficulty": 1,
    "tags": ["if", "else", "conditionals"]
  }
]
```

## Validation Rules

Reject:
1. Missing `id`
2. Duplicate `id`
3. Empty `answers`
4. Unsupported `language`
5. Unsupported `mode`
6. Unsupported `strictness`
7. Empty `prompt`
8. Empty `explanation`
9. `difficulty < 1`
10. malformed JSON

Supported V1 constants:
1. `language`: `java`
2. `mode`: `recall`, `error_fix`, `translation`
3. `strictness`: `fairly_strict`

## Grading Algorithm

Step order:
1. Normalize line endings
2. Trim outer whitespace
3. If configured, normalize indentation and repeated internal whitespace
4. Compare against normalized canonical answers
5. If no match, compare against normalized alternate answers
6. If still no match, run token checks
7. Fail if any required token is missing
8. Fail if any forbidden token is present
9. Return specific reasons

Normalization rules for `fairly_strict`:
1. Ignore leading/trailing whitespace
2. Ignore blank line differences
3. Ignore indentation width differences
4. Preserve punctuation significance
5. Preserve semicolon significance
6. Preserve brace significance
7. Preserve token order indirectly via answer comparison and exact token phrases

## Scheduler Rules

Defaults for unseen cards:
1. `ease = 2.5`
2. `interval_days = 0`
3. `due_on = today`

After incorrect:
1. `incorrect++`
2. `streak = 0`
3. `interval_days = 0`
4. `due_on = today`
5. add card to current-session retry queue

After correct + `hard`:
1. `correct++`
2. `streak++`
3. `interval_days = max(1, current interval + 1)`
4. `ease = max(1.3, ease - 0.15)`

After correct + `easy`:
1. `correct++`
2. `streak++`
3. if first success, interval `= 1`
4. second success, interval `= 3`
5. later, interval `= round(interval * ease)`
6. `ease += 0.1`, capped like `3.0`

Session policy:
1. wrong cards reappear after 2-3 other cards
2. max 2 retries per session in V1

## Session Selection Logic

### `practice`
1. due cards first
2. then unseen cards
3. then weakest cards if still short

### `review`
1. due cards only
2. sort by oldest due first, then lowest accuracy

### `mistakes`
1. cards with `incorrect > 0`
2. sort by lowest success ratio, then most recent due

Topic filtering:
1. filter cards before scheduling
2. if topic has too few cards, use only available ones

## Seed Content Plan

Start with 24 cards:
1. variable declaration
2. reassignment
3. `if`
4. `if/else`
5. `switch`
6. counted `for`
7. enhanced `for`
8. `while`
9. method declaration
10. method returning `int`
11. `void` method
12. array literal
13. array access
14. `ArrayList` declaration
15. `ArrayList` add
16. constructor
17. class field
18. `try/catch`
19. `public static void main`
20. generic `List<String>`
21. error-fix: missing semicolon
22. error-fix: broken `for`
23. translation: pseudocode to `if/else`
24. translation: pseudocode to loop

## Testing Plan

### `content`
1. loads multiple files
2. rejects duplicates
3. rejects invalid modes
4. rejects missing answers

### `grader`
1. exact canonical match passes
2. whitespace-only differences pass
3. missing semicolon fails
4. required token missing fails
5. forbidden token present fails
6. alternate answer passes

### `scheduler`
1. unseen cards are due
2. incorrect resets interval
3. easy grows interval
4. hard grows interval slowly
5. due filter works by date

### `session`
1. practice queue order is correct
2. retries are reinserted
3. stats summary counts right

## README Outline

1. What the tool is
2. Why it exists
3. Install and run
4. Command reference
5. JSON pack format
6. How grading works
7. How progress is stored
8. How to add a new language pack later

## Implementation Sequence

1. content types and loader
2. scheduler storage
3. grader
4. UI
5. practice session
6. other commands
7. seed content
8. tests
9. README

## Acceptance Criteria

1. `syntax-trainer practice` runs a 10-card session
2. answers are graded fairly strictly
3. wrong cards can reappear in the same session
4. progress persists in JSON across runs
5. `review`, `topic`, `mistakes`, `stats`, and `list` all work
6. Java starter pack is usable
