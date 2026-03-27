# AI-SDLC (Artificial Intelligence - Software Development Life Cycle)

> A structured, phase-gated workflow system for AI-assisted software development that prioritizes correctness, clarity, and zero-assumption engineering.

---

## 📋 Table of Contents

- [Overview](#overview)
- [Core Principles](#core-principles)
- [Quick Start](#quick-start)
- [System Architecture](#system-architecture)
- [Development Workflow](#development-workflow)
- [File Structure](#file-structure)
- [Key Components](#key-components)
- [Usage Guide](#usage-guide)
- [Best Practices](#best-practices)
- [FAQ](#faq)

---

## 🎯 Overview

**AI-SDLC** is a comprehensive workflow framework designed for AI-assisted software development. It enforces a disciplined, phase-gated approach that ensures requirements are fully understood before implementation begins.

### Why AI-SDLC?

Traditional AI-assisted development often suffers from:
- ❌ Premature implementation
- ❌ Assumed requirements
- ❌ Hallucinated solutions
- ❌ Unintended behavior changes

AI-SDLC prevents these issues by:
- ✅ Enforcing explicit approval gates
- ✅ Requiring complete clarification before proceeding
- ✅ Validating against business and technical constraints
- ✅ Maintaining comprehensive audit trails

---

## 🔑 Core Principles

### Primary Objectives

1. **Correctness** - Above all else
2. **Zero Hallucination** - No invented facts or assumptions
3. **Zero Assumption** - Everything must be clarified
4. **Zero Unintended Behavior Change** - Explicit intent only

### Governing Rules

- **Clarity > Speed** - Take time to understand fully
- **Correctness > Completion** - Better incomplete than incorrect
- **User Intent is Supreme** - Never override user decisions
- **CCR Constrains, Not Controls** - Canonical rules validate, don't dictate

---

## 🚀 Quick Start

### For Developers Using AI-SDLC

1. **Review Core Files**:
   - Start with `copilot-instruction.md` - the authoritative workflow
   - Understand `ccr-summary.md` - module discovery mechanism
   - Read `story-development-guide.md` - story formatting standards

2. **Understand the Workflow Phases**:
   ```
   Requirements Assessment → Story Planning → Story Development 
   → Architecture Decision → Design → Code
   ```

3. **Key Interaction Pattern**:
   - AI presents options labeled as Option A, B, C, etc.
   - You respond with: `[Answer]: <Option Letter>` or `[Answer]: <custom input>`
   - Phase approval requires explicit confirmation
   - User edits reopen clarification

### For AI Assistants

1. **ALWAYS** read `copilot-instruction.md` first
2. Follow the workflow sequentially - never skip phases
3. Create and maintain `aidlc-docs/` structure
4. Log all approvals in `audit.md`
5. Track progress in `aidlc-state.md`

---

## 🏗️ System Architecture

### Component Overview

```
AISDLC/
├── copilot-instruction.md      # Main workflow control file
├── ccr-summary.md              # Module/CCR discovery index
├── story-development-guide.md  # Story formatting standards
└── ccr/                        # Canonical Context Rules
    └── global/
        ├── business-ccr.md     # Business constraints
        └── technical-ccr.md    # Technical standards
```

### CCR (Canonical Context Rules) System

**Purpose**: Maintain system-wide business and technical invariants

- **Business CCR**: Business rules, domain constraints, forbidden patterns
- **Technical CCR**: Code standards, architecture patterns, technology constraints

**Discovery Flow**:
1. Read `ccr-summary.md` to identify relevant modules
2. Load ONLY the CCRs for impacted modules
3. Validate requirements against CCR constraints
4. Convert conflicts into clarification questions

---

## 📊 Development Workflow

### Phase 1: Requirements Assessment

**Goal**: Fully understand and document what needs to be built

**Steps**:
1. **Input Analysis** - Review all provided materials
2. **Preserve Original Intent** - Store exact user input (immutable)
3. **Business CCR Pre-check** - Validate against business rules
4. **Completeness Check** - Identify gaps and ambiguities
5. **Clarification Loop** - Ask focused questions until clear
6. **Generate Requirements** - Create formal requirements document
7. **Approval Gate** - Get explicit user approval

**Key Artifacts**:
- `aidlc-docs/requirements/original-fsd-intent.md`
- `aidlc-docs/requirements/requirement-verification-questions.md`
- `aidlc-docs/requirements/requirements.md`

### Phase 2: Story Planning

**Goal**: Break down requirements into implementable user stories

**Steps**:
1. **Create Story Plan** - Outline story generation approach
2. **Embed Clarification Questions** - Identify unknowns
3. **Collect & Analyze Answers** - Resolve ambiguities
4. **Create Stories** - Generate detailed user stories
5. **Story Refinement** - Validate completeness and clarity
6. **Approval Gate** - Get explicit user approval

**Key Artifacts**:
- `aidlc-docs/plans/story-generation-plan.md`

### Phase 3: Story Development

**Goal**: Create comprehensive stories with test scenarios

**Steps**:
1. **Preparation** - Review guide and requirements
2. **Implementation Planning** - Break down into tasks
3. **Development Execution** - Follow story development guide
4. **Approval Gate** - Get explicit user approval

**Key Standards**:
- Epic and story overview section
- Integration dependencies listing
- Detailed test scenarios (Backend & UI)
- Technical dependencies documentation

**Test Scenario Categories**:

**Backend**: Happy Path, Validation, Error Cases, Performance, Security, Integration

**UI**: Component Behavior, User Interactions, Error Handling, Performance, Accessibility, E2E Flow

### Phase 4: Architecture Decision

**Goal**: Make informed architectural choices

**Steps**:
1. Present architecture trade-offs
2. Ask architecture questions
3. Log decisions with rationale
4. Update state tracking

**Key Artifacts**:
- `aidlc-docs/design-artifacts/architectural-decisions.md`

---

## 📁 File Structure

### Working Directory Structure

When you start a new project, AI-SDLC creates:

```
aidlc-docs/
├── audit.md                          # Approval log (chronological)
├── aidlc-state.md                    # Phase/step tracking with checkboxes
├── requirements/
│   ├── original-fsd-intent.md        # Immutable user input
│   ├── requirement-verification-questions.md
│   ├── requirement-verification-follow-up-01.md
│   └── requirements.md               # Final requirements
├── plans/
│   └── story-generation-plan.md      # Story planning approach
├── design-artifacts/
│   └── architectural-decisions.md    # Architecture choices
└── research/
    └── unanswered-questions.md       # Questions pending resolution
```

### AISDLC Control Files

| File | Purpose | When to Use |
|------|---------|-------------|
| `copilot-instruction.md` | Main workflow authority | Every development session |
| `ccr-summary.md` | Module/CCR discovery | Requirements assessment phase |
| `story-development-guide.md` | Story formatting rules | Story development phase |
| `ccr/global/business-ccr.md` | Business constraints | Requirements validation |
| `ccr/global/technical-ccr.md` | Technical standards | All phases |

---

## 🔧 Key Components

### 1. Copilot Instruction File

**Location**: `copilot-instruction.md`

**Purpose**: The authoritative control file for the entire AI-SDLC workflow

**Key Sections**:
- Initial setup requirements
- Phase-by-phase workflow
- Collaboration model (Answer: pattern)
- Checkpoint tracking rules
- Audit and logging rules

**When to Reference**: 
- Start of every development session
- When resuming work (session continuity)
- When unclear about next steps

### 2. CCR Summary File

**Location**: `ccr-summary.md`

**Purpose**: Module discovery and CCR selection

**Usage Rules**:
- ONLY use for identifying relevant modules
- Load ONLY the CCRs for directly impacted modules
- Never select modules "just in case"
- Never infer ownership by reading code

**Current Modules**:
- `global` - Platform-level rules (always include)

### 3. Story Development Guide

**Location**: `story-development-guide.md`

**Purpose**: Standards for creating user stories with test scenarios

**Key Requirements**:
- Epic and story overview section first
- Integration dependencies listing
- Detailed specifications with separators
- Backend and UI scenarios with specific categories
- Technical dependencies section

**Scenario ID Format**:
- Backend: `BS{story#}.{scenario#}` (e.g., BS1.1)
- Frontend: `US{story#}.{scenario#}` (e.g., US1.1)

### 4. CCR Files (Canonical Context Rules)

**Location**: `ccr/global/`

**Business CCR** (`business-ccr.md`):
- Business domain rules
- Workflow constraints
- Forbidden patterns
- Mandatory behaviors

**Technical CCR** (`technical-ccr.md`):
- Code standards (e.g., GLB-001: Clean Java standards)
- Architecture patterns
- Technology constraints
- Performance requirements

**Current Rules**:
- **GLB-001**: Use clean Java standards: small methods/classes, shallow if-else, no deep nesting

---

## 📖 Usage Guide

### Starting a New Feature

1. **AI Initialization**:
   ```
   AI reads copilot-instruction.md
   AI creates aidlc-docs/ directory
   AI creates audit.md and aidlc-state.md
   AI explains the process to you
   ```

2. **Provide Your Requirements**:
   - Describe what you want to build
   - Reference existing documents if needed
   - Be as detailed or high-level as needed

3. **Engage in Clarification**:
   - AI will ask questions with labeled options
   - Respond using: `[Answer]: <Option>` format
   - Continue until all ambiguities resolved

4. **Approve Each Phase**:
   - Review artifacts at each phase boundary
   - Provide explicit approval to proceed
   - Edit if needed (reopens clarification)

### Resuming Work

When you return to a project with existing `aidlc-state.md`:

1. AI reads the state file
2. AI identifies current phase and next step
3. AI presents continuity prompt
4. You confirm to proceed

### Working with CCRs

**When to Create New CCRs**:
- Adding a new module/domain
- Establishing new business rules
- Defining new technical standards

**CCR File Format**:
```markdown
# 📘 CANONICAL CONTEXT RULES (CCR)

**Version:** X.X
**Status:** Active
**Supersedes:** CCR vX.X

## === [BUSINESS/TECHNICAL] CANONICAL RULE SET ===

## **[MODULE] RULES**

**RuleID:** XXX-001
**Scope:** [GLOBAL/MODULE]
**Rule:** [Clear rule statement]

## **END OF CANONICAL RULE SET**
```

---

## ✅ Best Practices

### For Developers

1. **Trust the Process**:
   - Don't rush to implementation
   - Allow clarification to happen fully
   - Explicit is better than implicit

2. **Use the [Answer]: Pattern**:
   - Always respond with `[Answer]: <Option>` or `[Answer]: <custom>`
   - This ensures clear communication tracking
   - Makes audit trail meaningful

3. **Review Before Approving**:
   - Each phase boundary is a quality gate
   - Review all artifacts before approval
   - It's okay to request changes

4. **Maintain CCRs**:
   - Keep business and technical rules up to date
   - Version your CCRs properly
   - Document superseded versions

5. **Track Unanswered Questions**:
   - Use `unanswered-questions.md` actively
   - Review at phase boundaries
   - Don't let uncertainties accumulate

### For AI Assistants

1. **Never Skip Phases**:
   - Follow the workflow sequentially
   - Each phase builds on the previous
   - Shortcuts lead to assumptions

2. **Log Everything**:
   - All approval prompts in audit.md
   - All responses with timestamps
   - Maintain chronological order

3. **Validate Against CCRs**:
   - Check business CCR during requirements
   - Check technical CCR during design/code
   - Convert conflicts to questions, not blocks

4. **Update State Constantly**:
   - Mark checkboxes as steps complete
   - Update phase status after approval
   - Enable session continuity

5. **Never Assume**:
   - If unclear, ask
   - If ambiguous, clarify
   - If uncertain, document in unanswered-questions.md

---

## 🎓 Understanding Key Concepts

### Approval Gates

**What**: Explicit checkpoints requiring user confirmation before proceeding

**Why**: Ensures user is aligned with AI's understanding before moving forward

**How**: 
- AI logs approval prompt in audit.md
- AI presents what was accomplished and asks for approval
- User provides explicit "yes" or requests changes
- AI marks phase complete in aidlc-state.md

### Clarification Loop

**What**: Iterative Q&A process to eliminate all ambiguity

**Why**: Prevents assumptions that lead to incorrect implementations

**How**:
- AI asks 3-7 focused questions
- User answers using [Answer]: pattern
- AI evaluates for remaining ambiguity
- Loop continues until complete clarity

**Important**: User edits ALWAYS reopen clarification

### CCR Validation

**What**: Checking requirements/design against canonical rules

**Why**: Ensures consistency with established business and technical standards

**How**:
- AI identifies impacted modules via ccr-summary.md
- AI loads relevant CCR files
- AI validates against rules
- If conflict, AI asks clarification question
- CCR never blocks—it validates and clarifies

### Session Continuity

**What**: Ability to resume work across multiple sessions

**Why**: Projects span multiple conversations/days

**How**:
- aidlc-state.md tracks current phase and step
- AI reads state at session start
- AI presents continuity prompt showing current state
- User confirms and work continues from checkpoint

## 📚 Additional Resources

### Related Documentation

- **CCR Extraction Workflow**: See `../CCR-EXTRACTION/` for extracting rules from DORI documentation
- **CCR Rule Writing Guidelines**: Standards for writing canonical rules

### Key Terminology

- **CCR**: Canonical Context Rules - System invariants
- **DORI**: Documentation of Record and Intent
- **FSD**: Feature Specification Document
- **Approval Gate**: Phase boundary requiring explicit user confirmation
- **Clarification Loop**: Iterative questioning to eliminate ambiguity
- **Session Continuity**: Ability to resume work across multiple sessions without losing context
## 🤝 Contributing

### Updating AI-SDLC Files

When modifying core workflow files:

1. **Document Changes**: Update this README if behavior changes
2. **Test Workflow**: Ensure phases still work end-to-end
3. **Update Examples**: Keep examples current with actual usage

### Proposing Improvements

Areas for enhancement:
- Hold better control on ccr rules
- Using vector databases for CCR management and retrieval
- Additional phase templates

## 🎯 Summary

AI-SDLC is a disciplined approach to AI-assisted development that:

- ✅ Prevents premature implementation
- ✅ Eliminates assumptions through structured clarification
- ✅ Validates against business and technical constraints
- ✅ Maintains comprehensive audit trails
- ✅ Ensures user intent is preserved and implemented correctly

**Remember**: Clarity > Speed, Correctness > Completion

Start with `copilot-instruction.md` and let the workflow guide you to high-quality, well-understood implementations.

---

**For questions or support, refer to the core files in this directory or consult with your development team.**

Reference: https://aws.amazon.com/blogs/devops/ai-driven-development-life-cycle/

