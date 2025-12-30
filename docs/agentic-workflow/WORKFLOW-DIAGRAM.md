# HPT Agent Workflow Diagram

This document visualizes the handoff flow between agents in the High Performing Team workflow.

## State Machine Overview

```mermaid
stateDiagram-v2
    [*] --> Intake: New feature request
    Intake --> Plan: Orchestrator assigns
    Plan --> Architecture: ADR/C4 needed
    Plan --> TDD: Simple slice
    Architecture --> TDD: Docs complete
    TDD --> Implement: Failing tests committed
    Implement --> E2E: UI/API boundary
    Implement --> Review: Unit tests pass
    E2E --> Review: E2E tests pass
    Review --> CI: Principal approves
    Review --> TDD: TDD violation
    Review --> Implement: Quality defect
    Review --> E2E: E2E required
    Review --> Architecture: Arch issue
    CI --> Done: All checks pass
    CI --> Implement: Build failure
    CI --> TDD: Test failure
    CI --> E2E: E2E failure
    Done --> TDD: Next slice
    Done --> [*]: All slices complete
```

## Agent Handoff Map

```mermaid
flowchart TB
    subgraph Orchestration
        ORCH[["🦁 HPT Beast Orchestrator"]]
    end

    subgraph Planning
        PLAN["📋 HPT Planner"]
        ARCH["🏛️ HPT Architect"]
    end

    subgraph Development
        TEST["🧪 HPT Test Author"]
        IMPL["⚙️ HPT Implementer"]
        E2E["🎭 HPT E2E Test"]
    end

    subgraph Quality
        PRIN["👨‍🏫 HPT Principal Engineer"]
        CI["🔧 HPT CI Triage"]
    end

    %% Orchestrator dispatch (dashed = can initiate)
    ORCH -.->|"dispatch"| PLAN
    ORCH -.->|"dispatch"| ARCH
    ORCH -.->|"dispatch"| TEST
    ORCH -.->|"dispatch"| IMPL
    ORCH -.->|"dispatch"| E2E
    ORCH -.->|"dispatch"| PRIN
    ORCH -.->|"dispatch"| CI

    %% Planning flow
    PLAN -->|"arch needed"| ARCH
    PLAN -->|"simple slice"| TEST
    PLAN -->|"planning done"| ORCH

    %% Architecture flow
    ARCH -->|"docs ready"| TEST
    ARCH -->|"review arch"| PRIN
    ARCH -->|"complete"| ORCH
    ARCH -->|"need context"| PLAN

    %% TDD flow
    TEST -->|"failing tests"| IMPL
    TEST -->|"review tests"| PRIN
    TEST -->|"next slice"| TEST
    TEST -->|"complete"| ORCH
    TEST -->|"unclear req"| PLAN

    %% Implementation flow
    IMPL -->|"tests pass"| PRIN
    IMPL -->|"UI boundary"| E2E
    IMPL -->|"run CI"| CI
    IMPL -->|"need tests"| TEST
    IMPL -->|"arch question"| ARCH
    IMPL -->|"complete"| ORCH

    %% E2E flow
    E2E -->|"E2E ready"| PRIN
    E2E -->|"run CI"| CI
    E2E -->|"simplify"| E2E
    E2E -->|"code bug"| IMPL
    E2E -->|"complete"| ORCH

    %% Principal review loops
    PRIN -->|"fix impl"| IMPL
    PRIN -->|"fix tests"| TEST
    PRIN -->|"fix arch"| ARCH
    PRIN -->|"approved"| CI
    PRIN -->|"TDD violation"| TEST
    PRIN -->|"need E2E"| E2E
    PRIN -->|"approved"| ORCH
    PRIN -->|"blocked"| ORCH

    %% CI Triage routing
    CI -->|"build fix"| IMPL
    CI -->|"test fix"| TEST
    CI -->|"flaky test"| TEST
    CI -->|"E2E fix"| E2E
    CI -->|"infra issue"| PRIN
    CI -->|"passed"| ORCH
    CI -->|"re-run"| CI
```

## Detailed Handoff Matrix

### HPT Beast Orchestrator

| To Agent | Label | Trigger |
|----------|-------|---------|
| HPT Planner | Plan slice | New feature intake |
| HPT Architect | Architecture check | ADR/C4 needed |
| HPT Test Author | Write failing tests | TDD phase start |
| HPT Implementer | Implement behavior | Tests ready |
| HPT E2E Test | E2E coverage | UI/API boundary |
| HPT Principal Engineer | Principal review | Ready for review |
| HPT CI Triage | CI triage | Run pipeline |
| HPT Beast Orchestrator | Mark slice done | Slice complete |
| HPT Beast Orchestrator | Escalate blocker | User input needed |

### HPT Planner

| To Agent | Label | Trigger |
|----------|-------|---------|
| HPT Architect | Architecture needed | Slice needs ADR/C4 |
| HPT Test Author | Tests-first (simple) | No arch needed |
| HPT Beast Orchestrator | Report complete | Planning done |

### HPT Architect

| To Agent | Label | Trigger |
|----------|-------|---------|
| HPT Test Author | Tests-first | ADR/C4 complete |
| HPT Principal Engineer | Principal review (arch) | Review architecture |
| HPT Beast Orchestrator | Report complete | Architecture done |
| HPT Planner | Needs more context | Clarification needed |

### HPT Test Author

| To Agent | Label | Trigger |
|----------|-------|---------|
| HPT Implementer | Implement to pass | Failing tests committed |
| HPT Principal Engineer | Principal review (tests) | Review test quality |
| HPT Test Author | Next slice tests | Current slice done |
| HPT Beast Orchestrator | Report complete | Tests ready |
| HPT Planner | Clarify requirements | Unclear acceptance criteria |

### HPT Implementer

| To Agent | Label | Trigger |
|----------|-------|---------|
| HPT Principal Engineer | Principal review | Tests pass, ready for review |
| HPT E2E Test | E2E coverage needed | UI/API touched |
| HPT CI Triage | CI validation | Run full pipeline |
| HPT Test Author | Need more tests | Coverage gap found |
| HPT Architect | Architecture question | Design decision needed |
| HPT Beast Orchestrator | Report complete | Implementation done |

### HPT E2E Test

| To Agent | Label | Trigger |
|----------|-------|---------|
| HPT Principal Engineer | Principal review | E2E tests ready |
| HPT CI Triage | CI validation | Run E2E pipeline |
| HPT E2E Test | Reduce E2E scope | Over-tested |
| HPT Implementer | Need implementation fix | Code bug found |
| HPT Beast Orchestrator | Report complete | E2E done |

### HPT Principal Engineer

| To Agent | Label | Trigger |
|----------|-------|---------|
| HPT Implementer | Fix implementation | Quality issues |
| HPT Test Author | Fix tests | Test issues |
| HPT Architect | Fix architecture | ADR/C4 issues |
| HPT CI Triage | Approved - run CI | Review passed |
| HPT Test Author | TDD violation | Wrong commit order |
| HPT E2E Test | Request E2E | E2E coverage needed |
| HPT Beast Orchestrator | Report approved | Slice approved |
| HPT Beast Orchestrator | Report blocked | Cannot proceed |

### HPT CI Triage

| To Agent | Label | Trigger |
|----------|-------|---------|
| HPT Implementer | Fix build/runtime | Build failure |
| HPT Test Author | Fix failing test | Test failure |
| HPT Test Author | Fix flaky test | Non-deterministic test |
| HPT E2E Test | Fix E2E failure | Playwright failure |
| HPT Principal Engineer | Infra/env issue | Not a code problem |
| HPT Beast Orchestrator | CI passed | All green |
| HPT CI Triage | Re-run CI | After fixes |

## Artifact Ownership

```mermaid
flowchart LR
    subgraph "docs/work/&lt;feature&gt;/"
        S0["00-status.md"]
        S1["01-plan.md"]
        S2["02-tests.md"]
        S3["03-implementation-notes.md"]
        S4["04-e2e.md"]
        S5["05-principal-review.md"]
        S6["06-ci-triage.md"]
    end

    ORCH["HPT Beast Orchestrator"] --> S0
    PLAN["HPT Planner"] --> S1
    TEST["HPT Test Author"] --> S2
    IMPL["HPT Implementer"] --> S3
    E2E["HPT E2E Test"] --> S4
    PRIN["HPT Principal Engineer"] --> S5
    CI["HPT CI Triage"] --> S6
```

## Happy Path Sequence

```mermaid
sequenceDiagram
    autonumber
    participant User
    participant Orch as 🦁 Orchestrator
    participant Plan as 📋 Planner
    participant Arch as 🏛️ Architect
    participant Test as 🧪 Test Author
    participant Impl as ⚙️ Implementer
    participant Prin as 👨‍🏫 Principal
    participant CI as 🔧 CI Triage

    User->>Orch: Feature request
    Orch->>Plan: Break into slices, read chat + codebase
    Plan->>Arch: Document ADR/C4, read 01-plan.md
    Arch->>Test: Write failing tests, read ADRs
    Test->>Impl: Make tests pass, read 02-tests.md
    Impl->>Prin: Review impl, read 03-implementation-notes.md
    Prin->>CI: Run full CI, read 05-principal-review.md
    CI->>Orch: Mark done, read 06-ci-triage.md
    Orch-->>User: ✅ Feature complete
```

## Feedback Loop: Quality Defect

```mermaid
sequenceDiagram
    autonumber
    participant Impl as ⚙️ Implementer
    participant Prin as 👨‍🏫 Principal
    participant Test as 🧪 Test Author

    Impl->>Prin: Review impl
    Note over Prin: Finds SOLID violation<br/>Logs in 05-principal-review.md
    Prin->>Impl: Fix implementation, read 05-principal-review.md
    Impl->>Prin: Review impl (fixed)
    Note over Prin: Finds test gap<br/>Logs in 05-principal-review.md
    Prin->>Test: Fix tests, read 05-principal-review.md
    Test->>Impl: Implement to pass, read 02-tests.md
    Impl->>Prin: Review impl
    Prin->>Prin: ✅ Approved
```

## Feedback Loop: CI Failure

```mermaid
sequenceDiagram
    autonumber
    participant CI as 🔧 CI Triage
    participant Impl as ⚙️ Implementer
    participant Test as 🧪 Test Author
    participant Prin as 👨‍🏫 Principal

    Note over CI: Build fails<br/>Logs in 06-ci-triage.md
    CI->>Impl: Fix build, read 06-ci-triage.md
    Impl->>CI: Re-run CI
    Note over CI: Test flaky<br/>Logs in 06-ci-triage.md
    CI->>Test: Fix flaky test, read 06-ci-triage.md
    Test->>CI: Re-run CI
    Note over CI: Infra issue<br/>Logs in 06-ci-triage.md
    CI->>Prin: Infra issue, read 06-ci-triage.md
    Prin->>CI: Retry approved
    CI->>CI: Re-run CI
    Note over CI: All green
    CI-->>Prin: ✅ CI passed
```

## Multi-Slice Flow

```mermaid
sequenceDiagram
    autonumber
    participant Orch as 🦁 Orchestrator
    participant Test as 🧪 Test Author
    participant Impl as ⚙️ Implementer
    participant Prin as 👨‍🏫 Principal
    participant CI as 🔧 CI Triage

    Note over Orch: Slice 1 of 3
    Orch->>Test: Write failing tests, read 01-plan.md
    Test->>Impl: Implement, read 02-tests.md
    Impl->>Prin: Review, read 03-implementation-notes.md
    Prin->>CI: Run CI
    CI->>Orch: Mark done, read 06-ci-triage.md

    Note over Orch: Slice 2 of 3
    Orch->>Test: Next slice tests, read 01-plan.md
    Test->>Impl: Implement
    Impl->>Prin: Review
    Prin->>CI: Run CI
    CI->>Orch: Mark done

    Note over Orch: Slice 3 of 3
    Orch->>Test: Next slice tests, read 01-plan.md
    Test->>Impl: Implement
    Impl->>Prin: Review
    Prin->>CI: Run CI
    CI->>Orch: Mark done

    Orch-->>Orch: ✅ Feature Done
```

## Handoff Prompt Design

Handoff prompts are **static text** sent when `send: true`. They tell the receiving agent:

1. **What action to take** (imperative instruction)
2. **Where to find context** (which artifact files or chat history to read)
3. **What to do next** (which agent to hand off to and under what condition)

**Key principle**: Prompts do NOT contain dynamic placeholders. The receiving agent gathers all specific details by reading the referenced artifacts (01-plan.md, 02-tests.md, etc.) and reviewing chat history.

### Example Prompt Pattern

```text
Write minimal production code to make failing tests pass. Read 02-tests.md
for test details and 01-plan.md for scope. Run dotnet test with appropriate
filter, confirm PASS. Log in 03-implementation-notes.md. When tests pass,
hand off to HPT Principal Engineer for review.
```

This pattern ensures agents are self-sufficient—they know WHERE to look, not what the specific values are.
