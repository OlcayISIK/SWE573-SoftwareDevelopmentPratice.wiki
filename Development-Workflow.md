# Development Workflow

Every change starts as an issue and reaches `main` only through a pull request that passed all tests. This page describes each step.

```mermaid
flowchart LR
    A[Issue<br/>template, SLA, milestone] --> B[Branch<br/>task/N-name]
    B --> C[Commits<br/>add: / fix: / update:]
    C --> D[Pull request<br/>Closes #N]
    D --> E[CI<br/>backend, frontend, e2e]
    E -->|all green| F[Merge commit<br/>into main]
    F --> G[Issue closes,<br/>pipeline deploys]
```

## 1. Issues

Every piece of work is an issue, created from the **Task** template (blank issues are turned off). The template asks for:

| Field | Purpose |
|---|---|
| Description | What needs to be done and why |
| Acceptance criteria | A checklist; every box is ticked before the issue closes |
| Estimation time | Expected effort, for example "2 days" |
| SLA level | SLA1 to SLA4: the issue must be resolved within 1 to 4 days |

Each issue also gets:

- **An assignee and a milestone.** Both are required.
- **Labels:** the SLA label, and area labels such as `backend`, `frontend`, `feature`, `bug`, or `deliverable`.
- **A parent issue.** Implementation tasks are sub-issues of [#12](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/12), so the parent shows overall progress.
- **A place on the [project board](https://github.com/users/OlcayISIK/projects/2)** with a start and target date, which builds the roadmap.

### Automatic checks on issues

Two GitHub Actions workflows keep issues complete and on time:

| Workflow | When | What it does |
|---|---|---|
| Issue open checklist | An issue is opened | Comments and adds `needs-triage` when the assignee, milestone, or SLA label is missing |
| Issue close SLA check | An issue is closed | Comments and adds `overdue` when it closed after its milestone's due date |

## 2. Branches

- One branch per issue, named `task/<issue number>-<short-name>`, for example `task/139-craft-stories`.
- Branches start from the latest `main`.
- When a task builds on another that is still in review, its branch starts from that branch and is moved onto `main` after the first one merges.

## 3. Commits

Commit messages are short and start with a type:

| Type | Use | Example |
|---|---|---|
| `add:` | New behavior | `add: craft stories by users` |
| `fix:` | A bug fix | `fix: draft saved again after publishing` |
| `update:` | A change to existing behavior | `update: reuse database connections` |

A task usually has one commit; fixes found in review are added as `fix:` commits on the same branch.

## 4. Pull requests

- The title names the change, for example "Stories accordion on the craft page".
- The body summarizes what changed and ends with `Closes #N`, so merging closes the issue. A PR that is only one step of a larger issue uses `Refs #N` instead.
- PRs are merged with a **merge commit**, so `main` shows which commits each task brought in.

## 5. Protection of `main`

`main` is protected by a branch protection rule:

| Rule | Setting |
|---|---|
| Changes only through pull requests | Required |
| Status checks that must pass | Backend tests, Frontend tests, End-to-end tests |
| Branch must be up to date with `main` before merging | Required |
| Conversations resolved before merging | Required |
| Force pushes and deletion | Blocked |
| Rules apply to admins | Yes |

## 6. Dependencies

Dependabot alerts and security updates are on. Dependabot opens pull requests for vulnerable packages; they run through the same CI as any other change.

## Definition of done

A task is done when:

1. Every acceptance criterion in the issue is met and ticked.
2. New behavior has tests: backend API tests, frontend component tests, and an end-to-end test for new user journeys.
3. Lint, formatting, type checks, and the migrations check pass.
4. CI is green and the pull request is merged.
5. The issue is closed by the merge, and the pipeline has deployed the change.
