---
title: "A.I Master Canonical Path Registry"
type: "path-registry"
status: "Active"
version: "2.0"
updated: "2026-12-08"
author: "Luke Nallen"
---

# A.I Master Canonical Path Registry

All paths below are relative to the mounted archive root `AI_MASTER/`. The current numbered roots in the mounted archive are authoritative. Never use the retired `ECOSYSTEM_MASTER/`, `01_AGENT_MASTER/`, or `02_GENESIS/` roots.

## Canonical roots

| System | Canonical root |
|---|---|
| AI Master Core | `00_AI_Master_Core/` |
| Genesis | `01_GENESIS/` |
| Agent Master | `02_AGENT_MASTER/` |
| File Master | `03_FILE_MASTER/` |
| Prompt Master | `04_PROMPT_MASTER/` |
| Questmaster | `05_QUESTMASTER/20_QUESTMASTER/` |
| GPT CLI Tools | `06_GPT_CLI_TOOLS/GPT_CLI_TOOLS/` |
| GPT UI Extension Library | `07_GPT_UI_EXTENSION_LIBRARY/GPT_UI_EXTENSION_LIBRARY/` |
| Document Master | `08_DOCUMENT_MASTER/` |
| MediaMaster | `09_MEDIAMASTER/ASSETMASTER_CORE/` |
| LocalForge | `10_LOCALFORGE/` |

## Genesis generation chain

| Generator | Trigger instruction | Canonical template | Output destination | Handler |
|---|---|---|---|---|
| AgentGen | `01_GENESIS/00_GENESIS_CORE/GENESIS_TRIGGERS/CLI/AgentGen.md` | `01_GENESIS/00_GENESIS_CORE/GENESIS_TEMPLATES/00_Agents/TEMPLATE.md` | `02_AGENT_MASTER/01_AGENTS/Generalised/` or `02_AGENT_MASTER/01_AGENTS/DEPARTMENTS/<DEPARTMENT>/` | Genesis agent: `02_AGENT_MASTER/01_AGENTS/Generalised/Genesis.md` (governed by `01_GENESIS/INSTRUCT.md`) |
| TriggerGen | `01_GENESIS/00_GENESIS_CORE/GENESIS_TRIGGERS/CLI/TriggerGen.md` | `01_GENESIS/00_GENESIS_CORE/GENESIS_TEMPLATES/01_Triggers/TEMPLATE.md` | `02_AGENT_MASTER/02_TRIGGERS/` | Genesis agent: `02_AGENT_MASTER/01_AGENTS/Generalised/Genesis.md` (governed by `01_GENESIS/INSTRUCT.md`) |
| SkillGen | `01_GENESIS/00_GENESIS_CORE/GENESIS_TRIGGERS/CLI/SkillGen.md` | `01_GENESIS/00_GENESIS_CORE/GENESIS_TEMPLATES/02_Skills/TEMPLATE.md` | `02_AGENT_MASTER/04_SKILLS/` | Genesis agent: `02_AGENT_MASTER/01_AGENTS/Generalised/Genesis.md` (governed by `01_GENESIS/INSTRUCT.md`) |
| PersonaGen | `01_GENESIS/00_GENESIS_CORE/GENESIS_TRIGGERS/CLI/PersonaGen.md` | `01_GENESIS/00_GENESIS_CORE/GENESIS_TEMPLATES/04_Personas/TEMPLATE.md` | `02_AGENT_MASTER/05_PERSONAS/` | Genesis agent: `02_AGENT_MASTER/01_AGENTS/Generalised/Genesis.md` (governed by `01_GENESIS/INSTRUCT.md`) |
| WorkflowGen | `01_GENESIS/00_GENESIS_CORE/GENESIS_TRIGGERS/CLI/WorkflowGen.md` | `01_GENESIS/00_GENESIS_CORE/GENESIS_TEMPLATES/05_WorkFlows/TEMPLATE.md` | `02_AGENT_MASTER/03_WORKFLOWS/` | Genesis agent: `02_AGENT_MASTER/01_AGENTS/Generalised/Genesis.md` (governed by `01_GENESIS/INSTRUCT.md`) |
| ProjectGen | `01_GENESIS/00_GENESIS_CORE/GENESIS_TRIGGERS/CLI/ProjectGen.md` | `01_GENESIS/00_GENESIS_CORE/GENESIS_TEMPLATES/03_Projects/TEMPLATE/` | `01_GENESIS/01_WORKSPACES/` (configurable) | Genesis agent: `02_AGENT_MASTER/01_AGENTS/Generalised/Genesis.md` (governed by `01_GENESIS/INSTRUCT.md`) |
| ForgeUI | `01_GENESIS/00_GENESIS_CORE/GENESIS_TRIGGERS/CLI/ForgeUI.md` | UI library templates and profiles | `[configured project root]/<project>/UI/` | Genesis agent: `02_AGENT_MASTER/01_AGENTS/Generalised/Genesis.md` (governed by `01_GENESIS/INSTRUCT.md`) |
| Migrate | `01_GENESIS/00_GENESIS_CORE/GENESIS_TRIGGERS/CLI/Migrate.md` | Existing project, moved intact | User-specified destination | Genesis agent: `02_AGENT_MASTER/01_AGENTS/Generalised/Genesis.md` (governed by `01_GENESIS/INSTRUCT.md`) |

## Shared source references

- Agent Master purpose: `02_AGENT_MASTER/00_AGENT_MASTER_CORE/00_PURPOSE.md`
- Agent Master router: `02_AGENT_MASTER/00_AGENT_MASTER_CORE/00_AGENT_ROUTER/AGENT_ROUTER.md`
- Agent Master agents: `02_AGENT_MASTER/01_AGENTS/`
- Agent Master triggers: `02_AGENT_MASTER/02_TRIGGERS/`
- Genesis purpose: `01_GENESIS/00_GENESIS_CORE/00_PURPOSE.md`
- Genesis core instructions: `01_GENESIS/00_GENESIS_CORE/REQUIRES/Instruct.md`
- Genesis runtime instructions: `01_GENESIS/INSTRUCT.md`
- Genesis portal: `01_GENESIS/00_GENESIS_CORE/00_PORTAL/PORTAL.md`
- Genesis templates root: `01_GENESIS/00_GENESIS_CORE/GENESIS_TEMPLATES/`
- Genesis trigger root: `01_GENESIS/00_GENESIS_CORE/GENESIS_TRIGGERS/`
- Genesis workspace root: `01_GENESIS/01_WORKSPACES/`

## Persistence contract

1. Resolve the trigger instruction, template, shared source references and destination from this registry and the live archive.
2. Verify each required source exists and is readable before generation.
3. Generate from the matching canonical template only.
4. Check for name/ID collisions in the destination before writing. Never overwrite without explicit authorisation.
5. Save AgentGen, TriggerGen, SkillGen, PersonaGen and WorkflowGen outputs to their matching Agent Master destinations above. ProjectGen outputs go to the configured Genesis workspace root.
6. Reopen each saved file and verify non-zero size, expected content, provenance and correct destination.
7. If no write-capable workspace runtime is available, provide a standalone package preserving the destination hierarchy and explicitly state that persistence did not occur.

## Path change rule

When the archive structure changes, update this registry and every trigger/template/dashboard/router reference in the same revision. Do not retain duplicate legacy roots or silently create missing directories to conceal a stale path.
