---
author: "Luke Nallen"
project: "Genesis"
version: "1.0"
license: "CC0 1.0 Universal"
---

# ◈ GENESIS

## AI Project Construction & Architecture Engine

**From concept to architecture. From architecture to execution.**

Genesis is a modular construction engine for designing, generating and maintaining intelligent AI ecosystems.

---

## Overview

Genesis transforms ideas, requirements and existing project context into structured, modular and interconnected AI ecosystems.

Operating as a core component of **AI Master**, Genesis provides a template-driven environment for creating:

- AI agents
- Reusable skills
- Command triggers
- Project architectures
- Personas
- Workflows
- User interfaces
- Configuration and documentation

Genesis supports two distinct construction modes:

| Mode | Purpose |
|---|---|
| **Standard Generation** | Creates components from explicitly supplied requirements using canonical templates. |
| **Context-Aware Forge** | Extracts context from the current ChatGPT project, identifies requirements and constructs components from that context. |

---

## Architecture

Genesis is organised into specialised construction modules.

| Module | Responsibility |
|---|---|
| Agent Forge | AI agent construction |
| Skill Forge | Reusable skill construction |
| Trigger Forge | Command and trigger construction |
| Project Forge | Complete project architecture |
| Persona Forge | Behavioural and interaction profiles |
| Workflow Forge | Operational workflow construction |
| UI Forge | Interfaces and dashboards |
| Migration Engine | Project architecture migration |

Each construction module uses its corresponding canonical template.

---

## Command Interface

Genesis commands are case-insensitive and use a consistent naming convention.

### Standard Commands

| Command | Function |
|---|---|
| `Genesis Project(Name)` | Create a project architecture |
| `Genesis Agent(Name)` | Create an AI agent |
| `Genesis Skill(Name)` | Create a reusable skill |
| `Genesis Trigger(Name)` | Create a command trigger |
| `Genesis Persona(Name)` | Create a persona |
| `Genesis Workflow(Name)` | Create a workflow |

Example:

```text
Genesis Project(LocalForge)
Genesis Agent(Project Manager)
Genesis Skill(Data Analysis)
Genesis Trigger(Project Audit)
Genesis Persona(Technical Architect)
Genesis Workflow(Release Management)
```

### Forge Commands

Forge commands construct components using context extracted from the current ChatGPT project.

| Command | Function |
|---|---|
| `Genesis Project Forge(Name)` | Construct a project from ChatGPT project context |
| `Genesis Agent Forge(Name)` | Construct an agent from ChatGPT project context |
| `Genesis Skill Forge(Name)` | Construct a skill from ChatGPT project context |
| `Genesis Trigger Forge(Name)` | Construct a trigger from ChatGPT project context |
| `Genesis Persona Forge(Name)` | Construct a persona from ChatGPT project context |
| `Genesis Workflow Forge(Name)` | Construct a workflow from ChatGPT project context |

Example:

```text
Genesis Project Forge(Market Master)
Genesis Agent Forge(Research Director)
Genesis Skill Forge(Research Analysis)
Genesis Trigger Forge(Weekly Report)
Genesis Persona Forge(Technical Director)
Genesis Workflow Forge(Project Deployment)
```

---

## Genesis Forge

### Context-Aware Project Construction

Genesis Forge transforms existing ChatGPT project context into structured architecture.

Rather than requiring the user to manually specify every requirement, Forge analyses the available project information and determines what needs to be constructed.

### Forge Process

```mermaid
flowchart TD
    A["ChatGPT Project Context"] --> B["Context Extraction"]
    B --> C["Requirements Analysis"]
    C --> D["Architecture Mapping"]
    D --> E["Prompt Master"]
    E --> F["Canonical Template"]
    F --> G["Component Construction"]
    G --> H["Project Integration"]
    H --> I["Verification"]
```

### Example: Constructing an Agent

Suppose a ChatGPT project contains extensive discussions about building an autonomous research ecosystem.

The user invokes:

```text
Genesis Agent Forge(Research Director)
```

Genesis Forge then:

1. Extracts relevant project conversations and available files.
2. Identifies the research ecosystem's objectives.
3. Determines the Research Director's responsibilities.
4. Identifies relevant existing agents, skills and workflows.
5. Establishes dependencies and integration requirements.
6. Uses Prompt Master to structure the generation specification.
7. Loads the canonical Agent Template.
8. Constructs the Research Director using the extracted context.
9. Integrates the component into the appropriate project architecture.
10. Checks structural completeness and consistency.

**Result:** An agent designed around the actual project architecture, rather than a generic interpretation of its name.

> **Forge restriction:** Genesis Forge is exclusively used for context extraction and context-dependent construction from a ChatGPT project. It is not a general-purpose generation mode.

---

## Construction Modules

### 1. Agent Forge

Creates specialised AI agents with defined roles, responsibilities, capabilities and operational boundaries.

Generated specifications can include:

- Agent identity and purpose
- Roles and responsibilities
- Instructions and operational boundaries
- Tools and capabilities
- Dependencies
- Workflow requirements
- Activation conditions

```text
Genesis Agent(Agent Name)
Genesis Agent Forge(Agent Name)
```

### 2. Skill Forge

Creates reusable skills that extend agent capabilities and establish repeatable procedures.

Generated specifications can include:

- Purpose and functionality
- Required inputs
- Processing instructions
- Operational procedures
- Expected outputs
- Dependencies and integrations

```text
Genesis Skill(Skill Name)
Genesis Skill Forge(Skill Name)
```

### 3. Trigger Forge

Creates command-based triggers that activate predefined instructions and workflows.

Generated specifications can include:

- Activation commands
- Recognition rules
- Execution instructions
- Required inputs
- Workflow definitions
- Output requirements

```text
Genesis Trigger(Trigger Name)
Genesis Trigger Forge(Trigger Name)
```

### 4. Project Forge

Creates project architectures with the directories and components required to operate them.

Generated structures can include:

- Project documentation
- Directory structures
- Agent systems
- Skills and triggers
- Workflows and personas
- Configuration files
- Integration requirements

```text
Genesis Project(Project Name)
Genesis Project Forge(Project Name)
```

### 5. Persona Forge

Creates reusable personas that define behavioural characteristics, communication styles and interaction profiles.

```text
Genesis Persona(Persona Name)
Genesis Persona Forge(Persona Name)
```

### 6. Workflow Forge

Creates structured workflows defining how processes, agents and system components interact.

Generated specifications can include:

- Execution sequences
- Conditional logic
- Dependencies
- Agent handoffs
- Required inputs
- Expected outputs
- Completion conditions

```text
Genesis Workflow(Workflow Name)
Genesis Workflow Forge(Workflow Name)
```

### 7. UI Forge

Generates application interfaces, dashboards and user experiences using established design systems and component libraries.

Capabilities can include:

- Dashboard architecture
- Navigation systems
- Application layouts
- Reusable components
- Interactive controls
- Theme configurations
- Responsive interfaces

---

## Migration Engine

Genesis includes a migration engine for reconstructing existing projects within a target architecture.

### Command Syntax

```text
Genesis Migrate project_name(target)
```

| Parameter | Description |
|---|---|
| `project_name` | Workspace root folder of the source project |
| `target` | Destination architecture or location |

Example:

```text
Genesis Migrate LocalForge(AI_MASTER)
```

### Migration Process

1. Locate and inspect the source project.
2. Identify existing directories and components.
3. Analyse the current architecture.
4. Map components to the destination structure.
5. Identify broken references and inconsistencies.
6. Reconstruct the project architecture.
7. Preserve relevant information and functionality.
8. Update internal references where required.
9. Verify the migrated structure.

Migration should preserve existing functionality and avoid unnecessary duplication or destructive overwrites.

---

## Template Architecture

Genesis uses canonical templates as the foundation of its construction system.

Each module references its corresponding template to ensure consistent generation.

Templates establish:

- Document structures
- Metadata requirements
- Naming conventions
- Content specifications
- Operational instructions
- Integration requirements

Generated components should follow their canonical templates rather than introducing arbitrary structures.

---

## Prompt Master Integration

Genesis integrates with Prompt Master to improve the quality and consistency of generated components.

Prompt Master operates as the prompt-engineering layer, interpreting requirements and structuring generation instructions.

### Standard Generation

```mermaid
flowchart LR
    A["User"] --> B["Genesis"]
    B --> C["Prompt Master"]
    C --> D["Canonical Template"]
    D --> E["Component"]
```

### Forge Generation

```mermaid
flowchart TD
    A["User"] --> B["Genesis Forge"]
    B --> C["Project Context"]
    C --> D["Requirements Analysis"]
    D --> E["Prompt Master"]
    E --> F["Canonical Template"]
    F --> G["Component Construction"]
    G --> H["Project Integration"]
```

| Component | Responsibility |
|---|---|
| Genesis | Construction and architecture |
| Genesis Forge | Context extraction and context-dependent construction |
| Prompt Master | Prompt engineering |
| Templates | Structural standardisation |

---

## Directory Architecture

Genesis maintains a modular directory structure.

```text
GENESIS/
├── GENESIS_CORE/
├── GENESIS_AGENTS/
├── GENESIS_TRIGGERS/
├── GENESIS_TEMPLATES/
├── GENESIS_CONFIG/
└── WORKSPACES/
```

| Directory | Purpose |
|---|---|
| `GENESIS_CORE/` | Core instructions and architecture |
| `GENESIS_AGENTS/` | Genesis-specific agents |
| `GENESIS_TRIGGERS/` | Command triggers |
| `GENESIS_TEMPLATES/` | Canonical templates |
| `GENESIS_CONFIG/` | Configuration |
| `WORKSPACES/` | Project destinations |

Actual paths and project structures are governed by the installed Genesis package and its configuration.

### Example Generated Project

```text
PROJECT_NAME/
├── 00_PROJECT_SUMMARY.md
├── 00_PURPOSE.md
├── 01_AGENTS/
├── 02_TRIGGERS/
├── 03_WORKFLOWS/
├── 04_SKILLS/
├── 05_PERSONAS/
└── PROJECT_CONFIG/
```

Individual project architectures can extend this structure according to their requirements.

---

## AI Master Integration

Genesis operates as a core construction component within AI Master. It establishes the architectural foundations that other ecosystem components can use.

| Component | Primary Function |
|---|---|
| Genesis | Project and component construction |
| Prompt Master | Prompt engineering |
| Agent Master | Agent organisation and management |
| Questmaster | Project and task management |
| File Warden | File organisation and provenance |
| LocalForge | Local AI and execution infrastructure |

These components provide complementary capabilities within the wider AI Master ecosystem.

---

## Design Philosophy

Genesis is built around seven architectural principles.

| Principle | Description |
|---|---|
| Modularity | Independently maintainable components |
| Standardisation | Consistent templates and conventions |
| Extensibility | Expandable project architectures |
| Interoperability | Connected ecosystem components |
| Context Awareness | Context-dependent construction |
| Structural Integrity | Preservation of project relationships |
| Separation of Responsibilities | Clearly defined system boundaries |

---

## Output and Persistence

Genesis is designed to produce portable, structured project assets.

Supported output formats include:

- Markdown documentation
- Agent definitions
- Skill definitions
- Trigger instructions
- Workflow specifications
- Project directory structures
- Configuration files
- Interface assets
- ZIP project packages

Depending on the execution environment, components can be written directly into authorised workspaces or packaged for transfer.

---

## Intended Applications

Genesis can be used to construct:

- Autonomous AI ecosystems
- Multi-agent systems
- Research environments
- Business operating systems
- Project management systems
- Software development environments
- Knowledge management architectures
- AI-powered applications
- Automated operational workflows
- Modular GPT applications

Its architecture supports both individual projects and larger interconnected systems.

---

## Project Objective

Genesis aims to simplify the construction of sophisticated AI systems by translating natural-language requirements into structured, reusable and interconnected architectures.

Standard Generation allows users to explicitly define what they want to build.

Context-Aware Forge allows users to extract existing ChatGPT project context and construct the necessary architecture from it.

Together, these capabilities establish a consistent construction environment for designing, organising, extending and maintaining increasingly complex AI ecosystems.

---

<div align="center">

# ◈ GENESIS

**FROM CONCEPT TO ARCHITECTURE.**  
**FROM ARCHITECTURE TO EXECUTION.**

AI Project Construction & Architecture Engine

Created by **Luke Nallen**

</div>
w
