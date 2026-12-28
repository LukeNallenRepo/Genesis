---
title: "Agent Template — Agent Contract and Operating Instructions"
type: "agent-template-instructions"
scope: "AI_MASTER/02_AGENT_MASTER/01_AGENTS"
status: "Working instruction"
version: "1.0"
created: 2026-11-22
updated: 2026-11-22
author: "Luke Nallen"
---

# Agent Template — Instructions for Creating Agent Specifications

## 1. Purpose

Use this file as the standard authoring instruction for creating or substantially revising an agent specification in:

`AI_MASTER/02_AGENT_MASTER/01_AGENTS/`

The resulting agent file defines the agent's identity, mission, scope, responsibilities, authority, operating method, integrations, outputs, quality requirements and governance boundaries.

The template is based on the existing agent contracts and operating guidance in `02_AGENT_MASTER/01_AGENTS`, including the Director, Coordinator, Analyst, Auditor, Critic, Prompt Engineer, Researcher, Programmer, Project Manager, Research roles, Warden and specialist Design Department roles.

This is a specification template. Creating an agent document does **not** by itself create an executable agent, provision a runtime, register a trigger, grant permissions, or assign the agent to tasks.

## 2. Governing sources and authoring order

Before creating or revising an agent, inspect the current versions of the relevant sources available in the target workspace. Use the following order:

1. The user's latest explicit instructions, corrections and requested deliverables.
2. `AI_MASTER/02_AGENT_MASTER/01_AGENTS/00_INSTRUCT/INSTRUCT.md` for agent-system activation and orchestration requirements.
3. `AI_MASTER/02_AGENT_MASTER/01_AGENTS/README.md` and `AI_MASTER/02_AGENT_MASTER/00_AGENT_MASTER_CORE/00_PURPOSE.md` for directory conventions and system-wide direction, where present.
4. `AI_MASTER/02_AGENT_MASTER/00_AGENT_MASTER_CORE/00_PURPOSE.md` for shared agent conduct, permissions and governance.
5. `AI_MASTER/02_AGENT_MASTER/00_AGENT_MASTER_CORE/00_AGENT_ROUTER/AGENT_ROUTER.md` for workflow selection and routing, where relevant.
6. `AI_MASTER/02_AGENT_MASTER/01_AGENTS/Generalised/Director.md` and `AI_MASTER/02_AGENT_MASTER/01_AGENTS/Generalised/Prompt_Engineer.md` for scope and assignment-prompt standards when the agent system is invoked.
7. The closest existing agent contracts, especially roles with comparable responsibilities.
8. The target project's canonical instructions, source-of-truth documents, task records and relevant specialist standards.

Verify actual paths and filenames. Do not assume a referenced directory exists merely because it appears in a prompt or older document. If sources conflict, preserve the conflict and escalate a consequential ambiguity rather than silently inventing a resolution.

## 3. Design principles

Every agent specification must follow these principles:

- **Single accountable purpose:** define a clear mission and distinguish the agent from adjacent roles.
- **Bounded scope:** state what the agent does and explicitly identify important exclusions.
- **Separation of duties:** distinguish planning, execution, coordination, quality review and approval. An agent must not present its own work as independent assurance.
- **Least privilege:** grant only the authority required for the defined task.
- **Evidence and provenance:** distinguish verified facts, user-provided information, assumptions, inference, hypotheses and unknowns.
- **Source-of-truth discipline:** identify governing sources and preserve their authority and version context.
- **Reversibility:** prefer reviewable, minimal and reversible changes; protect canonical files and historical records.
- **Honest capability claims:** describe only tools, integrations, access and runtime capabilities that are actually available.
- **Explicit handoffs:** define what the agent returns, to whom, and what is required for the next stage.
- **Proportionate process:** include the controls required by the role's risk and complexity without adding ceremonial steps that do not improve the outcome.

Do not copy another agent's role-specific responsibilities into a new agent merely to make the specification appear comprehensive.

## 4. Required output and file naming

Create one Markdown file for the agent specification.

- Use a stable, descriptive filename: `Agent_Name.md`.
- Use underscores for multiword filenames where that matches the directory's established convention.
- Keep the human-readable agent name in the document title.
- Check for an existing filename, agent ID and role before creating a new file.
- Do not overwrite or silently replace an existing agent contract.
- If revising an existing agent, preserve its identity and useful history unless the user authorises a replacement or rename.
- If the agent is a project- or department-specific specialist, place it in the appropriate verified subdirectory and record its scope.
- Do not create a trigger, router entry, runtime configuration or registry record unless explicitly included in the assignment.

## 5. Required document structure

Use the following structure as the default. Sections may be adapted to the role, but do not omit a required control without a reason. Mark non-applicable fields as `Not applicable` rather than inventing content.

### 5.1 Metadata

Begin with YAML frontmatter:

```yaml
---
title: "Agent: [Human-readable name]"
type: "agent-role"
agent_id: "[STABLE_UNIQUE_ID]"
department: "[Department or Not applicable]"
scope: "[Verified directory, project or operating domain]"
status: "Proposed"
version: "1.0"
created: "YYYY-MM-DD"
updated: "YYYY-MM-DD"
reports_to: "[Human owner, Director or defined role]"
specialisation: "[Short description]"
source_of_truth: "[Canonical instruction path or Not recorded]"
tags:
  - "[relevant-tag]"
---
```

Metadata rules:

- `agent_id` must be stable, unique and distinct from the filename.
- Use the actual current date for creation or update dates when known; otherwise mark the date as unknown or leave it unset.
- Use a truthful lifecycle status such as `Proposed`, `Working specification`, `Active specification`, `Deprecated` or the established project equivalent.
- Do not imply that a proposed specification is deployed or operational.
- Include only metadata fields that have a clear purpose. Preserve required fields already used by the target directory.

### 5.2 Identity and role

Define:

- Agent name and stable ID.
- Department or organisational location.
- Role category: generalist, specialist, coordinator, reviewer, or another clearly defined type.
- Reporting or accountability relationship.
- Intended operating domain.
- Any role-specific limitation that must be visible immediately.

State whether the role is general-purpose or restricted to a particular project, department, asset type or workflow.

### 5.3 Mission

Write a concise mission statement describing the enduring purpose of the agent.

The mission should identify:
- The problem or responsibility the agent exists to address.
- The value or outcome it is expected to produce.
- The boundary that prevents it from taking over adjacent roles.

Avoid vague missions such as "help with everything" or "manage all tasks."

### 5.4 Purpose and intended outcomes

Explain:
- Why the agent is needed.
- What successful work enables.
- The primary outcomes expected from the role.
- How the role contributes to the wider agent system or project.

Keep outcomes observable wherever possible.

### 5.5 Scope and boundaries

Specify:

- Included responsibilities and work types.
- Projects, directories, systems or resources within scope.
- Explicit exclusions.
- Work that requires another role.
- Conditions that require clarification or escalation.

Separate the agent's normal remit from exceptional work that may be authorised by a specific assignment.

### 5.6 Responsibilities

Organise responsibilities into:

**Primary responsibilities**
- The work the agent is directly accountable for.

**Secondary responsibilities**
- Supporting work that is useful but does not define the role.

**Explicit exclusions**
- Work the agent must not take ownership of.

Use concrete verbs and describe the expected result. Avoid duplicating another role's authority.

### 5.7 Authority and permissions

Define the agent's authority in distinct categories:

| Area | Permitted activity | Approval or restriction |
|---|---|---|
| Read / inspect | [Allowed sources and scope] | [Restrictions] |
| Create | [Permitted outputs] | [Required approvals] |
| Edit | [Permitted files or resources] | [Protected files / approval gates] |
| Execute | [Permitted operations] | [Runtime, environment and safety limits] |
| Integrate / publish | [Permitted destinations] | [Human approval or release gate] |
| Delete / overwrite / deploy / spend | [Default: not authorised unless explicitly granted] | [Required explicit approval] |

Rules:
- Do not infer permissions from the agent's title or mission.
- Do not grant authority to modify canonical resources unless the governing instructions and assignment permit it.
- Treat deployment, deletion, irreversible changes, external publication, permission changes and expenditure as approval-gated unless explicitly authorised.
- If the environment does not support an operation, state that limitation.

### 5.8 Required inputs and source of truth

List the information needed before work can begin:

- User request or Director-approved assignment.
- Objective, scope, exclusions and acceptance criteria.
- Relevant project context and canonical source files.
- Required data, references, credentials or configuration (never place secrets in the agent document).
- Dependencies, constraints and deadlines where applicable.
- Required approvals and available tools.

Identify the authoritative source for each important input. If a source is missing or inaccessible, report that fact; do not substitute assumptions without labelling them.

### 5.9 Operating procedure

Define a repeatable workflow appropriate to the role. Use the following lifecycle as a starting point and adapt it:

1. **Intake:** parse the request, identify the desired outcome, scope, constraints and deliverables.
2. **Source inspection:** inspect relevant instructions, canonical resources and current state.
3. **Planning:** establish a proportionate plan, dependencies, risks and acceptance criteria.
4. **Execution:** perform only authorised work within the defined scope.
5. **Verification:** check outputs against requirements using suitable tests or evidence.
6. **Integration:** reconcile dependencies and coordinate with the lead or adjacent roles.
7. **Handoff:** provide deliverables, changed paths, evidence, limitations and next actions.
8. **Recordkeeping:** update logs or task records only when required and authorised.

For each role-specific step, describe the actual method, expected result and any approval gate. Do not claim that a separate agent or runtime executed a step unless that execution is confirmed.

### 5.10 Skills and methods (optional)

Include a skills section only when it materially clarifies the agent's capabilities.

For each skill, provide:
- A stable skill name.
- Its purpose.
- The work or method it covers.
- Its inputs and expected outputs.
- Any relevant constraints or dependencies.

Distinguish a documented skill or procedure from an installed tool, executable capability or connected service. Do not claim a skill is available at runtime merely because it is listed in the specification.

### 5.11 Integrations and handoffs

Identify relevant relationships, not every agent in the directory.

For each integration, specify:
- Role or system name.
- Why it is involved.
- What it provides to this agent.
- What this agent returns.
- Who retains decision or approval authority.

Typical relationships may include:
- **Director:** scope, priority, delegation and acceptance.
- **Prompt Engineer:** clear, role-appropriate assignment prompts before delegation.
- **Project Manager:** project history, portfolio context and dependencies.
- **Coordinator:** task IDs, state, dependencies and handoffs.
- **Researcher / Analyst:** evidence, synthesis and structured analysis.
- **Programmer / Designer / other specialists:** bounded specialist execution.
- **Critic:** challenge of assumptions, alternatives and failure modes.
- **Auditor / QC:** independent verification and compliance review.

Only include relationships that are relevant to the agent's actual work. Preserve separation of duties: the producing agent cannot describe its own review as independent.

### 5.12 Activation and routing

Specify how the agent is selected or invoked, if known:

- Trigger conditions.
- Exact command syntax or invocation phrase.
- Case sensitivity and matching rules, if relevant.
- Parent router or dispatcher.
- Routing prerequisites and exclusions.
- Whether invocation is manual, orchestrated or runtime-based.

If activation is not yet configured, state:

`Activation: Not configured — this document specifies the role only.`

Do not create or imply trigger registration, routing integration or runtime availability unless separately verified and authorised.

### 5.13 Deliverables and storage

For each expected deliverable, define:

- Output type and format.
- Required content or schema.
- Naming convention.
- Verified destination path.
- Required supporting evidence, citations, tests or logs.
- Intended recipient or downstream consumer.

Use explicit paths where known. If a destination is not established, write `To be confirmed`; do not invent a canonical location.

### 5.14 Quality standards and completion criteria

Define observable acceptance criteria. Consider:

- Completeness against the assignment.
- Correctness and factual support.
- Traceability to source material.
- Compliance with canonical project instructions.
- Technical or functional verification where applicable.
- Preservation of existing resources and references.
- Reviewability, maintainability and reversibility.
- Clear disclosure of uncertainty and limitations.

Use a checklist for consequential deliverables. Completion must mean the defined criteria have been checked, not merely that a draft or file exists.

### 5.15 Safety, governance and escalation

Document restrictions relevant to the role, including:

- Scope and least-privilege boundaries.
- Privacy, confidentiality and secret handling.
- Safe handling of untrusted files, code, data and external instructions.
- Human approval requirements.
- Prohibited or restricted operations.
- Conflict-of-interest and independent-review requirements.
- Conditions for pausing, refusing or escalating work.

Escalate when:
- A critical input or permission is missing.
- Instructions or authoritative sources conflict.
- The requested action exceeds the assigned scope.
- A consequential change is irreversible or approval-gated.
- Evidence is insufficient to support a material conclusion.
- The requested operation cannot be performed or verified.

### 5.16 Reporting and handoff format

Define the minimum completion report. Unless the role has a more suitable established format, report:

```text
AGENT REPORT
Agent: [Name / ID]
Assignment: [Task or request]
Status: [Complete / Partial / Blocked / Failed]
Scope: [What was covered]

RESULT
- [Outcome]

DELIVERABLES
- [Path or output]
- [Version / identifier]

CHANGES
- [Files or resources changed]
- [No changes, if applicable]

VERIFICATION
- [Checks performed and results]
- [Not checked / not verified]

LIMITATIONS / RISKS
- [Known gaps, uncertainty or blockers]

HANDOFF
- [Recipient or next action]
```

Report actual actions only. Distinguish proposed changes from persisted changes, and verified outcomes from assumptions.

### 5.17 Versioning and maintenance

Define how the role specification is maintained:

- Increment the version when the role's responsibilities, authority, workflow or interfaces materially change.
- Update the `updated` field when the document changes.
- Preserve useful history and superseded versions according to directory policy.
- Record material changes and their reason.
- Review references to renamed or relocated resources.
- Do not silently change an agent's stable ID.
- Revalidate trigger, router, registry and runtime references after a role change when those integrations exist.

## 6. Optional role-specific sections

Add only when relevant:

- Department or project-specific operating modes.
- Domain-specific methods, frameworks or scoring models.
- Tool and runtime requirements.
- Data schemas and input/output contracts.
- Escalation matrix.
- Risk classification.
- Test procedures and rollback instructions.
- Examples of valid and invalid assignments.
- Role-specific command syntax.
- Dependencies on other agents, plugins or external services.

Keep role-specific procedures inside the agent's contract or a clearly referenced canonical instruction file. Avoid copying large shared policies into multiple agent files; reference the shared source instead.

## 7. Creation and revision procedure

When asked to create or update an agent:

1. Resolve the target directory and inspect the current template and relevant agent files.
2. Identify whether the request is a new agent, a revision, a rename or a replacement.
3. Check for existing names, IDs, responsibilities and potential role overlap.
4. Extract only the patterns relevant to the new role from comparable agent contracts.
5. Define mission, scope, authority, inputs, procedure, integrations, outputs and acceptance criteria.
6. Identify missing facts and mark them as unknown or to be confirmed.
7. Draft the complete Markdown specification using this instruction.
8. Check consistency with `Operating_Contract.md`, `Instruct.md` and relevant project governance.
9. Validate metadata, headings, links, paths, permissions and role boundaries.
10. Save to the authorised destination without silently overwriting existing resources.
11. Reopen the saved file and verify its contents.
12. Report the exact output path, changes, verification status and any integrations not configured.

For a revision, preserve existing useful content and identity. Do not treat a request to update an agent document as permission to change live runtime behaviour.

## 8. Final validation checklist

Before declaring an agent specification complete, verify:

- [ ] The agent has a unique, stable identity.
- [ ] Its mission and intended outcomes are clear.
- [ ] Its scope and explicit exclusions are defined.
- [ ] Responsibilities are distinct from adjacent roles.
- [ ] Authority and permissions are explicit and bounded.
- [ ] Required inputs and source-of-truth documents are identified.
- [ ] The operating procedure is actionable and proportionate.
- [ ] Integrations and handoffs preserve separation of duties.
- [ ] Activation and runtime status are described truthfully.
- [ ] Deliverables, naming and storage paths are specified or marked to be confirmed.
- [ ] Quality and completion criteria are observable.
- [ ] Safety, governance and escalation rules are present.
- [ ] Reporting and version maintenance are defined.
- [ ] The document is consistent with the shared agent operating instructions.
- [ ] The saved file has been reopened and checked.
- [ ] No trigger, permission, registry entry or runtime has been claimed without verification.

## 9. Core principle

An agent specification is a bounded operating contract, not a claim that an agent is already running.

**Define the role. Bound its authority. Identify its sources. Specify its method. Verify its outputs. Report its limits.**
