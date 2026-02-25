# PPC-PATTERN.md (Parallel Plan Composition Pattern)

## Overview

The **Parallel Plan Composition (PPC)** pattern is a structured approach for executing complex, long-horizon implementation tasks in Cursor IDE while maintaining strict adherence to architectural constraints and initial specifications.

### Purpose
Solve the "plan drift" problem where AI agents deviate from initial requirements, coding standards, and architectural patterns as implementation progresses through multiple files and directories.

### Core Innovation
PPC creates a **Directed Acyclic Graph (DAG)** of execution stages. Think of it like a river delta: context flows forward through the system, splitting into multiple parallel streams (child plans working in isolated directories), then merging back together (outputs synthesized by the next set's main file), splitting again, merging again—always flowing forward, never backward. No loops, no cycles, just progressive refinement through staged parallel execution.

```
Set 1 Main ──┬──> Child 1 (components/) ──┐
             ├──> Child 2 (styles/)     ──┼──> Set 2 Main ──┬──> Child 1 ──┐
             └──> Child 3 (utils/)      ──┘                 └──> Child 2 ──┴──> Complete
             
    SPLIT (exhale)  →  PARALLEL WORK  →  MERGE (inhale)  →  SPLIT  →  MERGE
```

Alternatively, think of PPC as a **breathing pattern**:
- **Exhale**: The main file fans out context, scope, and assignments to multiple children
- **Execute**: Children work in parallel in their isolated scopes
- **Inhale**: The system gathers all child outputs back into the next set's main file
- **Repeat**: Continuous rhythm of expansion and consolidation until completion

This staged approach prevents drift by maintaining strict scope boundaries at each stage while allowing the system to synthesize cross-cutting concerns between stages.

---

## The Problem This Solves

### Long-Horizon Drift Symptoms
- **Early steps**: Strict adherence to patterns (styles in style directory, components properly imported)
- **Later steps**: Rule violations (inline styles, components coded directly in screens)
- **Inconsistency**: Even with DSA (Document System Architecture) and Cursor Rules, complex multi-file workflows lose alignment to the original spec

### Example Drift Scenario
```
Step 1: Figma → Design Spec → Styles (in /styles dir) → Component (in /components) → Import to screen ✅
Step 5: Figma → Design Spec → Inline styles ❌ → Component coded in screen file ❌
```

---

## Core Concepts

### 1. Main Orchestrator
The root plan file (`PPC-1.main.md`) that:
- Receives initial context dump and requirements
- Breaks down work into semantic chunks
- Creates the first set of child plans
- Assigns directory scopes to each child

### 2. Sets (Breathing Pattern / DAG Stages)
Sequential stages of parallel execution:
- **Exhale/Split**: Main file creates multiple child plans, assigns scopes
- **Execute**: All children in a set run in parallel (separate Cursor chats)
- **Inhale/Merge**: Children write outputs, next set's main file reads all outputs
- **Repeat**: Until work complete

### 3. Child Plans
Individual execution units that:
- Work **only** in their assigned directory scope
- Execute their portion of the implementation
- Write structured output declaring completed work and cross-directory dependencies
- Follow SLA agreements defined by their set's main file

### 4. Output Files
Each child writes to a separate output file (e.g., `c1-output.md`, `c2-output.md`) to avoid conflicts. Outputs contain:
- Work completed
- Cross-directory dependencies needed
- Remaining work for this scope
- Status (complete/incomplete)

### 5. SLA Agreements
Service Level Agreements between children, negotiated by main files:
- **Child A** declares: "I need auth token validation from `/utils`"
- **Main file** creates SLA: "Child B will provide `validateToken(token: string): boolean` in `/utils/auth.ts`"
- **Child B** receives SLA and implements to spec

---

## File Structure

```
/PPC/
  └── PPC-01-feature-name/
      ├── PPC-1.main.md              # Root orchestrator
      │
      ├── set-01/
      │   ├── PPC-1.s01.c1.md        # Child 1: /components/home-screen
      │   ├── PPC-1.s01.c2.md        # Child 2: /styles/home-screen
      │   ├── PPC-1.s01.c3.md        # Child 3: /utils/validation
      │   └── outputs/
      │       ├── c1-output.md
      │       ├── c2-output.md
      │       └── c3-output.md
      │
      ├── set-02/
      │   ├── PPC-1.s02.main.md      # Reads all Set 1 outputs
      │   ├── PPC-1.s02.c1.md        # Potentially fewer children
      │   ├── PPC-1.s02.c2.md
      │   └── outputs/
      │       ├── c1-output.md
      │       └── c2-output.md
      │
      └── set-03/
          └── ... (continues until complete)
```

### Naming Conventions

**Root Orchestrator:**
```
PPC-{number}.main.md
Example: PPC-1.main.md
```

**Child Plans:**
```
PPC-{project-number}.s{set-number}.c{child-number}.md
Examples:
- PPC-1.s01.c1.md  (Project 1, Set 1, Child 1)
- PPC-1.s02.c3.md  (Project 1, Set 2, Child 3)
```

**Set Main Files:**
```
PPC-{project-number}.s{set-number}.main.md
Examples:
- PPC-1.s02.main.md  (Project 1, Set 2, Main orchestrator)
- PPC-1.s03.main.md  (Project 1, Set 3, Main orchestrator)
```

**Output Files:**
```
c{child-number}-output.md
Examples:
- c1-output.md
- c2-output.md
```

---

## Execution Flow

### Phase 1: Initialization
1. User provides context dump to root orchestrator (`PPC-1.main.md`)
2. Orchestrator asks clarifying questions
3. Orchestrator reports confidence, requirements, scope, assumptions
4. User responds with clarifications

### Phase 2: Set 1 Execution
1. Root orchestrator creates Set 1 children
2. Each child assigned to specific directory scope
3. **All children execute in parallel** (separate Cursor chat instances)
4. Each child works only in assigned directory
5. Each child writes output to `set-01/outputs/c{n}-output.md`

### Phase 3: Set 2 Planning
1. `PPC-1.s02.main.md` reads ALL Set 1 outputs
2. Main file synthesizes context
3. Main file creates SLA agreements for cross-directory dependencies
4. Main file creates Set 2 children (potentially fewer than Set 1)
5. Each Set 2 child receives:
   - Directory scope assignment
   - Work requirements
   - SLA contracts for dependencies

### Phase 4: Repeat
Continue Set execution → Output → Next Set until:
- All work complete
- Main file determines no more children needed
- All children report "no remaining work"

---

## Directory Assignment Rules

### Principle: Scope-Based Specificity
Assign children to directories where **all contents share semantic scope**.

### Examples

**❌ Too Broad:**
```
Child 1: /components  (contains home-screen, profile, global components)
```

**✅ Appropriately Scoped:**
```
Child 1: /components/home-screen
Child 2: /components/profile-settings
Child 3: /components/global
```

### Decision Framework
Ask: "Do all files in this directory serve the same feature/purpose?"
- **Yes** → Valid child scope
- **No** → Split into subdirectories

### Let the AI Decide
The root orchestrator should determine granularity based on:
- Semantic chunking of work
- Shared scope within directories
- Manageable complexity per child

---

## Cross-Directory Dependency Handling

### Pattern: Declare → Negotiate → Implement

**Step 1: Children Declare Dependencies**
```markdown
## Child 1 Output (components/home-screen)
### Work Completed
- Created HomeScreenWidget.tsx

### Cross-Directory Dependencies
- Needs: `validateInput()` from `/utils/validation`
- Needs: `primaryColor` variable from `/styles/colors`
```

**Step 2: Main File Negotiates SLAs**
```markdown
## Set 2 Main File SLA Agreements

### SLA-001: Validation Utility
- **Provider**: Child 2 (assigned to /utils/validation)
- **Consumer**: Child 1 (components/home-screen)
- **Contract**: 
  - Function: `validateInput(input: string): boolean`
  - Export from: `/utils/validation/index.ts`
  - Validation rules: non-empty, max 100 chars

### SLA-002: Color Variables
- **Provider**: Child 3 (assigned to /styles/colors)
- **Consumer**: Child 1 (components/home-screen)
- **Contract**:
  - Variable: `primaryColor: string`
  - Export from: `/styles/colors/palette.ts`
  - Format: hex code
```

**Step 3: Children Implement to SLA**
Set 2 children receive SLAs and implement exactly to specification.

---

## Stopping Conditions

### Natural Convergence
As sets progress, expect:
- **Fewer children per set** (work consolidates)
- **Simpler outputs** (less cross-directory dependency)
- **More "complete" statuses**

### Explicit Termination
Main file decides "no more children needed" when:
- All declared work items complete
- No outstanding cross-directory dependencies
- All children report "no remaining work in scope"

### User Intervention
User can review at any set boundary and:
- Approve continuation
- Modify scope
- Terminate early if requirements met

---

## Best Practices

### 1. DSA Integration
PPC works **alongside** your existing DSA (Document System Architecture):
- DSA provides directory-level context and rules
- PPC provides execution structure and parallel workflows
- Children should reference relevant DSA docs for their assigned scope

### 2. Context Management
- **Root orchestrator**: Maximum context dump
- **Child plans**: Minimal, scope-focused context
- **Output files**: Structured, actionable summaries

### 3. Parallel Execution
- Open separate Cursor chat instances for each child in a set
- Execute all children simultaneously
- Do not proceed to next set until ALL current set children complete

### 4. QA Checkpoints
- Review outputs at end of each set
- Validate SLA agreements before next set executes
- Test cross-directory integrations incrementally

### 5. Output File Templates
Let Cursor agent generate output templates based on existing codebase markdown conventions. Templates should include:
- Work completed section
- Cross-directory dependencies section
- Remaining work section
- Status indicator

---

## Integration with Cursor Planning Mode

### Triggering PPC
In Cursor Planning Mode, use this command structure:
```
I want to create a Parallel Plan Composition for the following feature:

[CONTEXT DUMP]

Please follow the PPC-PATTERN.md guidelines to:
1. Clarify requirements
2. Break down into sets
3. Create Set 1 children with directory assignments
```

### File Location
Reference this pattern document in Cursor Rules or place in project root for easy `@PPC-PATTERN.md` referencing.

---

## Evolution Notes

PPC is designed to evolve with your workflow. Expected future refinements:
- Optimal child granularity (per-file vs per-subdirectory)
- Output file template standardization
- SLA negotiation automation
- Set convergence metrics

---

## Summary

**PPC = Staged Parallel Execution with Scope Isolation**

1. **Exhale/Split**: Create children, assign directory scopes
2. **Execute**: Parallel work in isolation
3. **Inhale/Merge**: Gather outputs, synthesize context
4. **Negotiate**: Define SLAs for next set
5. **Repeat**: Until convergence

By maintaining strict scope boundaries and explicit dependency contracts, PPC prevents the drift that plagues long-horizon implementations.
