# Documentation

Everything that is not code lives here. When a doc disagrees with the code, the code is right: fix the doc.

Most documents are in Vietnamese. Writing conventions: "Quy ước viết tài liệu" in [plan/01-goals-and-workflow.md](plan/01-goals-and-workflow.md).

## Start here

| Read | To learn |
|---|---|
| [plan/01-goals-and-workflow.md](plan/01-goals-and-workflow.md) | Goals, how work is done, writing conventions |
| [plan/02-roadmap.md](plan/02-roadmap.md), [plan/03-backlog.md](plan/03-backlog.md) | What comes next |
| [dev-guide.md](dev-guide.md) | Running, testing and fixing things on dev |
| [architecture/current.md](architecture/current.md) | How the system works today |
| [features/](features/README.md) | What each feature does |
| [handbook/](handbook/README.md) | The process one task goes through |

## Folders

| Folder | Holds | Update when |
|---|---|---|
| [plan/](plan/) | Goals, roadmap, backlog, done list, AI prompts | The plan changes. Task status changes only through `scripts/lane.sh` |
| [features/](features/) | One file per feature: screens, API, tables, permissions | In the same commit as the code change |
| [architecture/](architecture/) | `current.md`: containers, auth, data | Containers, sign-in flow or data structure change |
| [adr/](adr/) | One technical decision per file | You make a real choice between options. An accepted ADR is never edited; write a new one |
| [requirements/](requirements/) | Requirement files (`REQ-*`) for large work | Before designing a large task |
| [handbook/](handbook/) | Process handbook | The way of working changes |
| [runbooks/](runbooks/) | Step-by-step operations: backup, import, cleanup, alerts | An ops script changes |
| [releases/](releases/) | Release notes per version | A version is tagged |
| [incidents/](incidents/) | Incident reports | After an incident |
| [archive/](archive/) | Old documents, kept for history | Never: they are frozen and out of date |
