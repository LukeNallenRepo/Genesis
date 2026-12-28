---
title: "Genesis Resource Mapping Trigger"
name: "GenesisMap"
type: "genesis-cli-trigger"
status: "Proposed"
version: "3.0"
owner: "Genesis"
author: "Genesis"
generated_by: "Genesis"
scope: "01_GENESIS/GENESIS/00_GENESIS_CORE/GENESIS_TRIGGERS/CLI/GenesisMap.md"
---

# GenesisMap — Resource Mapping

## 1. Purpose

GenesisMap creates and maintains explicit relationships between Agent Master agents and canonical Agent Master resources. It supports mapping one or more agents to a trigger, skill, workflow or persona, and mapping one resource to multiple agents.

Mappings are references to canonical resources. GenesisMap must not copy, move, rename, regenerate or duplicate the resource definitions being linked.

## 2. Activation and command parsing

### 2.1 Supported command forms

All commands are case-insensitive. Command words, resource types and names may use any letter case. Whitespace around tokens, parentheses, commas and the arrow is insignificant. The arrow may be written as `->` with optional surrounding whitespace.

**One agent to one resource**

- `genesis map agent(agent_name) -> trigger(trigger_name)`
- `genesis map agent(agent_name) -> skill(skill_name)`
- `genesis map agent(agent_name) -> workflow(workflow_name)`
- `genesis map agent(agent_name) -> persona(persona_name)`

**Multiple agents to one resource**

- `genesis map agents(agent1, AGENT2, AGENT3) -> trigger(trigger_name)`
- `genesis map agents(agent1, AGENT2, AGENT3) -> skill(skill_name)`
- `genesis map agents(agent1, AGENT2, AGENT3) -> workflow(workflow_name)`
- `genesis map agents(agent1, AGENT2, AGENT3) -> persona(persona_name)`

The `agents(...)` parameter accepts an unlimited number of comma-separated agent names, subject to practical input and runtime limits. A single-agent command may also be used repeatedly to associate additional resources with the same agent.

### 2.2 Order-insensitive interpretation

The command parser must recognise the command phrase, agent parameter(s), arrow and typed resource parameter regardless of their order in the user's command text, provided that each agent parameter and exactly one typed resource parameter can be identified unambiguously.

The canonical documented form remains `genesis map agent(s)(...) -> resource_type(resource_name)`. Do not require the user to preserve letter case or exact spacing.

If the command contains multiple resource parameters, conflicting arrows, malformed parentheses, an empty name or otherwise ambiguous associations, do not guess. Ask one concise clarification identifying the ambiguity.

### 2.3 Activation boundary

Activate only when the user is instructing Genesis to perform a mapping. Do not execute when the command is merely quoted, discussed, explained or included as an example unless the user explicitly requests execution.

## 3. Canonical Agent Master locations

Resolve these paths from the mounted AI Master root. The following directories are the authoritative resource locations:

| Resource | Canonical directory |
|---|---|
| Agents | `02_AGENT_MASTER/AGENT_MASTER/01_AGENTS` |
| Triggers | `02_AGENT_MASTER/AGENT_MASTER/02_TRIGGERS` |
| Workflows | `02_AGENT_MASTER/AGENT_MASTER/03_WORKFLOWS` |
| Skills | `02_AGENT_MASTER/AGENT_MASTER/04_SKILLS` |
| Personas | `02_AGENT_MASTER/AGENT_MASTER/05_PERSONAS` |

Do not substitute Genesis workspace copies or similarly named folders for these canonical Agent Master directories. If the mounted version uses a different root prefix, resolve the equivalent path within that mounted version without changing the directory names above.

## 4. Resource resolution

For every requested mapping:

1. Inspect the relevant canonical directory.
2. Resolve each supplied name against actual files or registered resources in that directory.
3. Match names case-insensitively. Ignore harmless differences in whitespace, underscores and hyphens when comparing names, but retain the canonical filename and path in the saved mapping.
4. If more than one candidate matches, ask the user to select the intended resource.
5. If no candidate matches, report the missing name and canonical directory. Do not create a resource as a side effect of mapping.
6. Confirm that each target agent exists in `01_AGENTS` and each requested resource exists in its corresponding directory.
7. Resolve nested resources by their full relative path when names are duplicated across subdirectories. Never choose an arbitrary duplicate.

A resource name in a command is a lookup key, not permission to rename the canonical file.

## 5. Mapping behaviour

### 5.1 Agent to trigger

For `agent(agent_name) -> trigger(trigger_name)`, resolve the agent from `01_AGENTS` and the trigger from `02_TRIGGERS`. Add a relationship so the specified agent is associated with that trigger.

For `agents(agent1, agent2, ...) -> trigger(trigger_name)`, resolve every agent independently and associate the same canonical trigger with each valid agent. This explicitly supports multiple agents mapped to one trigger.

### 5.2 Agent to skill

Resolve the agent from `01_AGENTS` and the skill from `04_SKILLS`. Associate the canonical skill with the specified agent or every agent in the `agents(...)` list.

### 5.3 Agent to workflow

Resolve the agent from `01_AGENTS` and the workflow from `03_WORKFLOWS`. Associate the canonical workflow with the specified agent or every agent in the `agents(...)` list.

### 5.4 Agent to persona

Resolve the agent from `01_AGENTS` and the persona from `05_PERSONAS`. Associate the canonical persona with the specified agent or every agent in the `agents(...)` list.

## 6. Persistence and mapping representation

Persist each successful relationship in the relevant agent definition, using a clearly labelled `## Agent Master Mappings` section with typed subsections:

- `### Triggers`
- `### Skills`
- `### Workflows`
- `### Personas`

Each entry must be a relative path from the Agent Master root to the canonical resource, preferably as a Markdown link. Example:

```markdown
## Agent Master Mappings

### Triggers
- [ExampleTrigger](02_TRIGGERS/ExampleTrigger.md)

### Skills
- [ExampleSkill](04_SKILLS/ExampleSkill.md)

### Workflows
- [ExampleWorkflow](03_WORKFLOWS/ExampleWorkflow.md)

### Personas
- [ExamplePersona](05_PERSONAS/ExamplePersona.md)
```

Use the actual canonical filename and relative path; the example names above are illustrative only.

If the agent file already contains an equivalent mapping section, update that section in place. Preserve all unrelated agent content, frontmatter, formatting and existing mappings. Do not create duplicate headings or duplicate entries.

If Agent Master defines a more specific canonical mapping registry or schema, inspect and use that mechanism instead, while ensuring the relationship remains explicit and traceable from the agent. Do not invent a parallel registry when an authoritative one exists.

## 7. Idempotency and conflict handling

- Repeating an existing mapping is a no-op; do not add a duplicate.
- Adding a new mapping must preserve all existing mappings of other resource types.
- Mapping one resource to multiple agents is valid and must not overwrite associations on other agents.
- Mapping multiple resources to one agent is valid and must append or update only the relevant typed subsection.
- Never remove an existing mapping unless the user explicitly requests an unmapping operation through a separately defined command.
- Do not silently overwrite files or replace resource definitions.

## 8. Execution procedure

1. **Parse:** Identify the GenesisMap command, one or more agent names, one resource type and one resource name.
2. **Validate syntax:** Confirm parentheses, non-empty values, comma-separated agent list and a single unambiguous resource target.
3. **Resolve paths:** Locate the five canonical Agent Master directories from Section 3.
4. **Resolve resources:** Find every agent and the requested trigger, skill, workflow or persona. Resolve case-insensitively and disambiguate duplicate names.
5. **Inspect agent files:** Read the target agent definitions and identify existing mapping sections or an authoritative Agent Master mapping mechanism.
6. **Plan changes:** Prepare the minimal changes required. Preserve all unrelated content and existing mappings.
7. **Apply changes:** Add the canonical resource reference to each target agent. For multiple agents, process each independently; a failure for one agent must not corrupt or silently skip the others.
8. **Validate:** Re-read each changed agent file and verify that the intended reference resolves to the canonical resource, no duplicate was introduced, and unrelated content remains intact.
9. **Report:** List successful mappings, unchanged mappings, unresolved names and any failed writes separately.

## 9. Permissions and runtime requirements

- Read access to the mounted Agent Master directories is required for resolution.
- Write access to the relevant agent definitions or authoritative mapping registry is required to persist mappings.
- If no authorised writable workspace runtime is connected, do not claim that Agent Master has been modified. Produce the updated agent file(s) or a ZIP package containing multiple changed files, preserving their relative paths.
- Do not modify the source archive in place unless the runtime explicitly supports and authorises that operation.
- Ask for approval before destructive or ambiguous changes. Ordinary additive mapping is permitted when the user has explicitly invoked GenesisMap and the write destination is authorised.

## 10. Error handling

Report a clear, actionable error when:

- An agent name cannot be found in `01_AGENTS`.
- A trigger, skill, workflow or persona cannot be found in its designated directory.
- A name resolves to multiple candidates.
- A required directory or file is inaccessible.
- The workspace is read-only or no authorised write runtime is available.
- An agent file cannot be safely updated or validated.

For a multi-agent request, continue validating the remaining agents where safe. Report per-agent results and never imply that the entire request succeeded if only some mappings were persisted.

## 11. Completion report

After execution, report:

- Resource type and canonical resource path.
- Each agent successfully mapped.
- Any already-existing mappings left unchanged.
- Any unresolved or ambiguous agent/resource names.
- Files modified and validation outcome.
- Whether changes were persisted to the connected Agent Master runtime or delivered as files for manual placement.

## 12. Acceptance tests

The implementation is correct when all of the following hold:

1. Each of the four singular command forms maps the named resource to the named agent.
2. Each command works regardless of letter case.
3. Harmless whitespace variations do not affect parsing.
4. The `agents(...)` form accepts multiple comma-separated agent names and maps each to the same workflow.
5. The `agents(...)` form also supports trigger, skill and persona resource types.
6. Multiple agents can reference one trigger without overwriting one another.
7. One agent can reference multiple resources of the same or different types.
8. Names are resolved only from their designated canonical directories.
9. Missing or ambiguous resources are reported rather than guessed.
10. Repeating a mapping does not create duplicates.
11. Existing agent content and unrelated mappings remain unchanged.
12. A successful report is issued only after persisted changes have been re-read and validated.
