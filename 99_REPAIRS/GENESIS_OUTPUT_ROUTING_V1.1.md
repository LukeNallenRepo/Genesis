---
author: "Genesis"
generated_by: "Genesis"
title: "Genesis Output Routing V1.1"
---

# Genesis Output Routing V1.1

Genesis now performs workspace-runtime detection before generation. When an authorised writable Agent Master workspace runtime is connected, it persists assets to canonical destinations and verifies each file. When no such runtime is connected, it delivers one generated Markdown-native asset as a `.md` file and any multi-file generation (including projects) as a `.zip` preserving the required directory hierarchy.

This policy is defined globally in `INSTRUCT.md` and referenced by AgentGen, SkillGen, WorkflowGen, TriggerGen, PersonaGen and ProjectGen. It overrides conflicting legacy fallback wording.
