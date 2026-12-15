# Process handbook

How one task moves from request to production in this project. Each chapter also has a "Làm việc với …" ("Working with …") section: notes on how an experienced developer works with requesters, tech leads, testers, operators, security and users. These are experience notes. They are not a script for the AI to play those roles.

Why it exists: goal 5 in [01-goals-and-workflow.md](../plan/01-goals-and-workflow.md) and [ADR-0018](../adr/0018-lifecycle-practice-track.md).

## Lifecycle of a task

```
Request ─► Clarify ─► Ready? ─► Design ─► Code ─► Test, accept ─► Release, hand over ─► Operate
   ▲          ▲          │ no                                                            │
   │          └──────────┘                                                               │
   └──────────────────── user feedback, incidents, retrospectives ◄──────────────────────┘
```

| Step | Chapter | Main output |
|---|---|---|
| Overview: fast path or full process, who does what | [01-tong-quan.md](01-tong-quan.md) | The right path for this task |
| Request → ready | [02-yeu-cau.md](02-yeu-cau.md) | A proposal or a `REQ-…` file with acceptance criteria |
| Design | [03-thiet-ke.md](03-thiet-ke.md) | An approved option, an ADR |
| Code | [04-lam-code.md](04-lam-code.md) | Small commits through `scripts/lane.sh` |
| Test and accept | [05-test-nghiem-thu.md](05-test-nghiem-thu.md) | Automated tests, test plan, bug reports, sign-off; the definition of done |
| Release and hand over | [06-phat-hanh-ban-giao.md](06-phat-hanh-ban-giao.md) | Tag, release notes, handover docs |
| Operate, incidents, retrospectives, docs | [07-van-hanh-tai-lieu.md](07-van-hanh-tai-lieu.md) | Runbooks, incident reports, retrospectives |

## How it differs from other docs

| Doc | Answers |
|---|---|
| This handbook | **How** to do a task, and in what order |
| [docs/plan/](../plan/) | **What** to do, and what comes first |
| [docs/dev-guide.md](../dev-guide.md) | **Which commands** to run on dev |
| [docs/features/](../features/README.md) | What each feature does **today** |

## Changing the handbook

- Change it like code: its own commit, with the reason (usually from a retrospective).
- Delete a rule that nobody used for two releases in a row.
