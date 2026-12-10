---- 

author: "Luke Nallen"
project: "Genesis"
version: "1.0"
description: "AI Project Construction & Architecture Engine"

GENESIS

AI Project Construction & Architecture Engine

From concept to architecture. From architecture to execution.

1. Overview

Genesis is an intelligent project construction and architecture engine designed to transform ideas, concepts and requirements into structured, modular and operational AI ecosystems.

Operating as a core component of AI Master, Genesis provides a template-driven environment for designing, constructing, extending and maintaining projects through natural-language commands.

Genesis automates the creation of project architectures and their constituent components, including:

- Projects and directory structures.
- Specialised AI agents.
- Reusable skills.
- Command-based triggers.
- Personas.
- Workflows.
- User interfaces.
- Configuration and documentation.

Genesis constructs interconnected components designed to follow consistent architectural standards and integrate into their designated project environments.

Its defining capability is the ability to operate in two construction modes: Standard Generation and Context-Aware Forge.

---

2. Dual Construction Architecture

Genesis supports two distinct approaches to project construction.

2.1 Standard Generation

Standard generation creates components using explicitly supplied requirements.

The user defines the component name and provides additional requirements where necessary. Genesis selects the appropriate canonical template and constructs the requested component.

For example:

"Genesis Agent(Research Analyst)"

Genesis creates a Research Analyst agent using the canonical Agent Template.

Standard generation is appropriate when the user already knows what they want to build.

2.2 Context-Aware Forge

Genesis Forge enables users to construct components directly from existing ChatGPT project context.

Instead of requiring users to manually specify every requirement, Forge extracts relevant information from the current project, identifies the necessary architecture and constructs the requested component using the appropriate Genesis template.

For example:

"Genesis Agent Forge(Research Director)"

Genesis analyses the current ChatGPT project to determine:

- The purpose of the requested agent.
- Relevant project objectives.
- Existing operational requirements.
- Required responsibilities.
- Existing agents and their relationships.
- Relevant skills and triggers.
- Dependencies and integrations.
- Appropriate operational boundaries.

It then uses Prompt Master to structure the generation requirements, loads the canonical Agent Template and constructs the agent using the extracted context.

The resulting agent is designed around the actual project rather than a generic interpretation of its name.

Important: Forge is exclusively used for context extraction and context-dependent construction from a ChatGPT project. It is not a general-purpose replacement for standard Genesis generation.

---

3. Command Reference

Genesis recognises natural-language commands using a consistent naming convention.

Commands are case-insensitive.

3.1 Standard Commands

Command| Function
"Genesis Project(Name)"| Create a project architecture
"Genesis Agent(Name)"| Create an AI agent
"Genesis Skill(Name)"| Create a reusable skill
"Genesis Trigger(Name)"| Create a command trigger
"Genesis Persona(Name)"| Create a persona
"Genesis Workflow(Name)"| Create a workflow

Examples:

Genesis Project(LocalForge)

Genesis Agent(Project Manager)

Genesis Skill(Data Analysis)

Genesis Trigger(Project Audit)

Genesis Persona(Technical Architect)

Genesis Workflow(Release Management)

3.2 Forge Commands

Forge commands follow the same naming convention but include the "Forge" modifier.

Command| Function
"Genesis Project Forge(Name)"| Construct a project from ChatGPT project context
"Genesis Agent Forge(Name)"| Construct an agent from ChatGPT project context
"Genesis Skill Forge(Name)"| Construct a skill from ChatGPT project context
"Genesis Trigger Forge(Name)"| Construct a trigger from ChatGPT project context
"Genesis Persona Forge(Name)"| Construct a persona from ChatGPT project context
"Genesis Workflow Forge(Name)"| Construct a workflow from ChatGPT project context

Examples:

Genesis Project Forge(Market Master)

Genesis Agent Forge(Research Director)

Genesis Skill Forge(Research Analysis)

Genesis Trigger Forge(Weekly Report)

Genesis Persona Forge(Technical Director)

Genesis Workflow Forge(Project Deployment)

---

4. Core Construction Modules

4.1 Agent Forge

Creates specialised AI agents using the canonical Agent Template.

Generated agents can include:

- Identity and purpose.
- Roles and responsibilities.
- Instructions and operational boundaries.
- Capabilities and tools.
- Workflow requirements.
- Dependencies and integrations.
- Activation conditions.

Standard:

"Genesis Agent(Name)"

Context-aware:

"Genesis Agent Forge(Name)"

4.2 Skill Forge

Creates reusable skills that extend agent capabilities and establish standardised operational procedures.

Skills can define:

- Purpose and functionality.
- Required inputs.
- Processing instructions.
- Operational procedures.
- Expected outputs.
- Dependencies.
- Integration requirements.

Standard:

"Genesis Skill(Name)"

Context-aware:

"Genesis Skill Forge(Name)"

4.3 Trigger Forge

Creates command-based triggers that activate predefined instructions, processes and workflows.

Triggers can include:

- Activation commands.
- Trigger recognition rules.
- Execution instructions.
- Required inputs.
- Workflow definitions.
- Output requirements.
- Dependencies.

Standard:

"Genesis Trigger(Name)"

Context-aware:

"Genesis Trigger Forge(Name)"

4.4 Project Forge

Creates complete project architectures, including directory structures and the components required to operate the project.

Project construction can include:

- Project documentation.
- Project objectives.
- Directory structures.
- Agent directories.
- Skill directories.
- Trigger directories.
- Workflow directories.
- Persona directories.
- Configuration files.
- Required integrations.

Standard:

"Genesis Project(Name)"

Context-aware:

"Genesis Project Forge(Name)"

4.5 Persona Forge

Creates reusable personas that establish behavioural characteristics, communication styles and interaction profiles.

Standard:

"Genesis Persona(Name)"

Context-aware:

"Genesis Persona Forge(Name)"

4.6 Workflow Forge

Creates structured workflows defining how tasks, processes and system components interact.

Workflows can establish:

- Execution sequences.
- Conditional logic.
- Component dependencies.
- Agent handoffs.
- Required inputs.
- Expected outputs.
- Completion conditions.

Standard:

"Genesis Workflow(Name)"

Context-aware:

"Genesis Workflow Forge(Name)"

---

5. Genesis Forge: Context Extraction Process

Forge transforms existing project information into structured, reusable architecture.

The construction process follows these stages:

Stage 1 — Context Extraction

Analyse relevant conversations, project instructions, uploaded files and available project documentation.

Stage 2 — Context Analysis

Identify objectives, requirements, existing components, architectural relationships and dependencies.

Stage 3 — Requirements Identification

Determine what the requested component needs to accomplish and which specifications are necessary.

Stage 4 — Architecture Mapping

Identify how the new component should interact with the existing project architecture.

Stage 5 — Prompt Engineering

Use Prompt Master to structure the extracted requirements into a precise generation specification.

Stage 6 — Template Selection

Load the corresponding canonical Genesis template.

Stage 7 — Construction

Populate the template with the extracted requirements and generate the requested component.

Stage 8 — Integration

Organise the generated component within the appropriate project structure and establish relevant references.

Stage 9 — Verification

Check structural completeness, naming conventions, dependencies and consistency with available project specifications.

Forge should distinguish confirmed project information from assumptions and unresolved requirements.

It must not invent existing components, dependencies or project decisions.

---

6. Migration Engine

Genesis includes a migration capability for reconstructing existing projects within a target architecture.

Command Syntax

"Genesis Migrate project_name(target)"

The command is case-insensitive.

- "project_name": The workspace root folder of the project being migrated.
- "target": The destination architecture or location.

Example:

"Genesis Migrate LocalForge(AI_MASTER)"

Migration Process

1. Locate and inspect the existing project.
2. Identify existing directories and components.
3. Analyse the current architecture.
4. Map existing components to the destination structure.
5. Identify broken references and inconsistencies.
6. Reconstruct the project architecture.
7. Preserve relevant information and functionality.
8. Update internal references where required.
9. Verify the migrated structure.

Migration should avoid unnecessary duplication, data loss and destructive overwrites.

---

7. Template Architecture

Genesis uses canonical templates to standardise the creation of every component.

Each construction module references its corresponding template.

Templates establish:

- Required document structures.
- Metadata.
- Naming conventions.
- Content requirements.
- Operational instructions.
- Integration requirements.

This approach ensures generated components maintain consistent structures across different projects.

Generated files should follow the canonical template rather than introducing arbitrary structures.

---

8. Prompt Master Integration

Genesis integrates with Prompt Master to improve generation quality and consistency.

Prompt Master acts as the prompt-engineering layer responsible for interpreting requirements and structuring generation instructions.

Standard Generation

User → Genesis → Prompt Master → Template Processing → Component Generation

Forge Generation

User → Genesis Forge → Project Context Extraction → Requirements Analysis → Prompt Master → Template Processing → Component Construction → Project Integration

This separation establishes clear responsibilities:

- Genesis manages construction.
- Genesis Forge manages context-dependent construction.
- Prompt Master manages prompt engineering.
- Templates establish structural consistency.

---

9. Project Architecture

Genesis maintains a modular directory structure with dedicated locations for its core functionality.

Core architecture includes:

GENESIS/
│
├── GENESIS_CORE/
│
├── GENESIS_AGENTS/
│
├── GENESIS_TRIGGERS/
│
├── GENESIS_TEMPLATES/
│
├── GENESIS_CONFIG/
│
└── WORKSPACES/

The core directories serve the following purposes:

Directory| Purpose
GENESIS_CORE| Core instructions and architecture
GENESIS_AGENTS| Genesis-specific agents
GENESIS_TRIGGERS| Command triggers
GENESIS_TEMPLATES| Canonical construction templates
GENESIS_CONFIG| Configuration and generation settings
WORKSPACES| Project construction destinations

Exact paths are governed by the installed Genesis package and its configuration.

Example Generated Project

PROJECT_NAME/
│
├── 00_PROJECT_SUMMARY.md
├── 00_PURPOSE.md
│
├── 01_AGENTS/
├── 02_TRIGGERS/
├── 03_WORKFLOWS/
├── 04_SKILLS/
├── 05_PERSONAS/
│
└── PROJECT_CONFIG/

Individual project architectures can extend this structure according to their requirements.

---

10. Design Principles

Genesis follows seven architectural principles.

Modularity: Components should be independently maintainable and reusable.

Standardisation: Generated components should follow canonical templates and naming conventions.

Extensibility: Projects should expand without requiring complete reconstruction.

Interoperability: Components should integrate with compatible ecosystem components.

Context Awareness: Forge should use available ChatGPT project context for context-dependent construction.

Structural Integrity: Migrations and updates should preserve relevant information and component relationships.

Separation of Responsibilities: Construction, prompt engineering, execution and project management should remain distinct responsibilities.

---

11. Output and Persistence

Genesis is designed to produce structured, portable project assets.

Depending on the available execution environment, outputs can be written directly into an authorised workspace or packaged for transfer.

Supported output types include:

- Markdown documentation.
- Agent definitions.
- Skill definitions.
- Trigger instructions.
- Workflow definitions.
- Project directory structures.
- Configuration files.
- Application interface assets.
- ZIP project packages.

Where direct workspace persistence is unavailable, generated components should be packaged into transferable archives.

---

12. Relationship With AI Master

Genesis is a core construction component of AI Master.

Its responsibility is to create and maintain the architectural foundations of projects and their constituent components.

Component| Responsibility
Genesis| Project and component construction
Prompt Master| Prompt engineering
Agent Master| Agent organisation and management
Questmaster| Project and task management
File Warden| File organisation and provenance
LocalForge| Local AI and execution infrastructure

These components provide complementary capabilities rather than duplicating one another's responsibilities.

Genesis establishes the architecture that other ecosystem components can use.

---

13. Intended Applications

Genesis can be used to construct:

- Autonomous AI agent ecosystems.
- Research environments.
- Business operating systems.
- Project management systems.
- Software development environments.
- Knowledge management architectures.
- AI-powered applications.
- Automated operational workflows.
- Modular GPT-based applications.
- Complex multi-agent projects.

Its modular construction approach makes it suitable for individual projects and larger interconnected systems.

---

14. Project Objective

Genesis aims to simplify the construction of sophisticated AI systems by translating natural-language requirements into structured, reusable and interconnected architectures.

Through standard generation, users can explicitly define what they want to construct.

Through Genesis Forge, users can extract existing project context and allow Genesis to identify the requirements and construct the necessary components.

Together, these capabilities establish a consistent construction environment for designing, organising, extending and maintaining increasingly complex AI ecosystems.

---

Genesis

From concept to architecture. From architecture to execution.

A construction engine for the next generation of modular AI ecosystems.
