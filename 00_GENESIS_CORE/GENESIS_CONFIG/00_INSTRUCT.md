---
title: "Genesis Project Root Configuration"
type: "genesis-configuration"
status: "Active"
version: "2.0"
updated: "2026-12-08"
author: "Luke Nallen"
---

# Genesis Project Root

## Default project root

`AI_MASTER/01_GENESIS/01_WORKSPACES`

This is the default directory where Genesis creates and stores newly generated projects. This path matches the current mounted archive.

## User configuration

This file is the single source of truth for the location of newly generated Genesis projects. The user may change the path; all Genesis generators must read this file at execution time rather than hard-code a historical path.

## Application

1. Read the configured project-root path from this file.
2. Resolve it against the mounted `AI_MASTER/` root.
3. Create the new project inside that directory, preserving the configured root.
4. If the configured directory is unavailable or cannot be written to, report the issue and request or apply only an explicitly authorised alternative.
5. Existing projects are not moved when this setting changes.
