# Agent design (high level)

## Designed to help with
Planning and deadlines; breaking down assignments; explaining concepts; quizzing and exam preparation; drafting slides, notes, discussion posts and essays for my review; practice support for Excel, SQL, Python and Power BI.

## Workflow
```mermaid
flowchart LR
  I[Material I provide] --> O[OZZY]
  O --> S[Study support: plans, explanations, practice]
  O --> A[Action items: tasks and priorities]
  S --> R[I check, rewrite and decide]
  A --> R
  C[Canvas / OneDrive / To Do] -. not verified .-> O
```

## Prompting approach
Give the agent one job, say who it helps, how to answer and what it must not do, ground it in approved notes and writing samples, then test with questions whose answers are known.

## Example prompts (illustrations, not test results)
| Situation | Prompt |
|---|---|
| A lecture did not click | Explain this two ways, with an example |
| Studying alone | Quiz me one question at a time |
| A large assignment | Break this into one-sitting tasks |
| A presentation is due | Outline slides from my notes |
| An exam is coming | Build a study guide on my weak areas |

## Responsible use
Follow the course AI policy, upload only material you may share, and verify facts and formulas.
