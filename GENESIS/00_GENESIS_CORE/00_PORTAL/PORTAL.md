---
title: "Genesis Dashboard"
type: "application-dashboard"
application: "GENESIS"
updated: "2026-11-26"
author: "Luke Nallen"
---

# GENESIS

**Project creation · Agent orchestration · Skills · Workflows · Personas · Triggers**

> Genesis home interface. Navigate workspaces, access the Genesis core, and invoke the documented creation workflows.

## Primary actions

| Action | Command / destination |
|---|---|
| Open Genesis | `Genesis` |
| Create a project | `Genesis Project(Name)` |
| Forge a project from context | `Genesis Project Forge(Name)` |
| Generate an agent | `Genesis Agent(Name)` |
| Generate a skill | `Genesis Skill(Name)` |
| Generate a persona | `Genesis Persona(Name)` |
| Generate a trigger | `Genesis Trigger(Name)` |
| Generate a workflow | `Genesis Workflow(Name)` |

Command actions are copy-and-run commands, not self-executing Markdown buttons. Copy the exact command into the active Genesis chat/runtime. See [[V1.0/01_GENESIS/00_GENESIS_CORE/GENESIS_CONFIG/PATH_REGISTRY|Action and trigger map]] for source paths and status.

## Workspace centre

**Project root:** `Workspaces/`

- [[AI_MASTER/01_GENESIS/01_WORKSPACES/README.md|Open Workspaces]]
- New project: `Genesis Project(Name)`
- Project Forge: `Genesis Project Forge(Name)`

The Workspaces directory is currently empty in this source snapshot. ProjectGen reads the configured root from `00_GENESIS_CORE/GENESIS_CONFIG/00_INSTRUCT.md`.

## Genesis core

| Module | Open |
|---|---|
| Triggers | [[../GENESIS_TRIGGERS/GUI/GENESIS|Genesis trigger]] · [[../GENESIS_TRIGGERS/GUI/START|Genesis Start / Home]] |
| CLI — Agent generation | [[../GENESIS_TRIGGERS/CLI/AgentGen|AgentGen]] |
| CLI — Project generation | [[../GENESIS_TRIGGERS/CLI/ProjectGen|ProjectGen]] |
| CLI — Skill generation | [[../GENESIS_TRIGGERS/CLI/SkillGen|SkillGen]] |
| CLI — Persona generation | [[../GENESIS_TRIGGERS/CLI/PersonaGen|PersonaGen]] |
| CLI — Trigger generation | [[../GENESIS_TRIGGERS/CLI/TriggerGen|TriggerGen]] |
| CLI — Workflow generation | [[../GENESIS_TRIGGERS/CLI/WorkflowGen|WorkflowGen]] |
| Templates | [[../GENESIS_TEMPLATES/00_Agents/TEMPLATE|Agent]] · [[../GENESIS_TEMPLATES/01_Triggers/TEMPLATE|Trigger]] · [[../GENESIS_TEMPLATES/02_Skills/TEMPLATE|Skill]] · [[../GENESIS_TEMPLATES/04_Personas/TEMPLATE|Persona]] · [[../GENESIS_TEMPLATES/05_WorkFlows/TEMPLATE|Workflow]] |
| Configuration | [[../GENESIS_CONFIG/00_INSTRUCT|Project root configuration]] |

## Canonical path registry

- [[V1.0/01_GENESIS/00_GENESIS_CORE/GENESIS_CONFIG/PATH_REGISTRY|Generation and storage path registry]]

## UI system

Genesis uses the mounted GPT UI Extension Library at `AI_MASTER/07_GPT_UI_EXTENSION_LIBRARY/GPT_UI_EXTENSION_LIBRARY/` for design standards, components, implementation guidance and app profiles.

- [[AI_MASTER/07_GPT_UI_EXTENSION_LIBRARY/GPT_UI_EXTENSION_LIBRARY/12_APP_PROFILES/PROJECT_WORKSPACE_PROFILE.md|Project workspace UI profile]]
- [[V1.0/01_GENESIS/00_GENESIS_CORE/GENESIS_CONFIG/PATH_REGISTRY|Action and trigger map]]
- [[AI_MASTER/07_GPT_UI_EXTENSION_LIBRARY/GPT_UI_EXTENSION_LIBRARY/INSTRUCT.md|GPT UI Extension Library]]
- [[AI_MASTER/07_GPT_UI_EXTENSION_LIBRARY/GPT_UI_EXTENSION_LIBRARY/01_DESIGN_SYSTEM/INSTRUCT.md|Design system]]
- [[AI_MASTER/07_GPT_UI_EXTENSION_LIBRARY/GPT_UI_EXTENSION_LIBRARY/02_COMPONENT_LIBRARY/INSTRUCT.md|Component library]]
- [[AI_MASTER/07_GPT_UI_EXTENSION_LIBRARY/GPT_UI_EXTENSION_LIBRARY/12_APP_PROFILES/PROJECT_WORKSPACE_PROFILE.md|Genesis Forge app profile]]

## System status

| Area | Snapshot status |
|---|---|
| Genesis core | Present |
| Workspaces | Present; currently empty |
| Dashboard | Configured in this package |
| UI resources | Referenced from the mounted `07_GPT_UI_EXTENSION_LIBRARY/` package |
| UI library dependency | Resolved to the mounted `07_GPT_UI_EXTENSION_LIBRARY/` package |
| Trigger execution | Requires host dispatcher/runtime |
| Standalone executable frontend | Not included |

## Navigation

- [[AI_MASTER/01_GENESIS/00_GENESIS_CORE/00_PURPOSE.md|Genesis purpose]]
- [[../GENESIS_TEMPLATES|Genesis templates]]
- [[../GENESIS_TRIGGERS|Genesis triggers]]
- [[AI_MASTER/07_GPT_UI_EXTENSION_LIBRARY/GPT_UI_EXTENSION_LIBRARY/INSTRUCT|UI library resources]]

---

<sub>Genesis Dashboard · Local UI package · 2026-11-26</sub>
