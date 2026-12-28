---
title: Genesis Start Trigger
author: "Genesis"
generated_by: "Genesis"
type: genesis-trigger
status: active
trigger: start
interface: GUI
target_agent: "Genesis (02_AGENT_MASTER/01_AGENTS/Generalised/Genesis.md)"
---

# Genesis Start

## Purpose

Initialize the Genesis GUI and open its canonical portal.

## Canonical Portal

Load the portal from:

`01_GENESIS/00_GENESIS_CORE/00_PORTAL/PORTAL`

The portal/dashboard has been renamed to **Portal**. Treat the path above as the canonical location.

## Execution

1. Resolve the Genesis root directory.
2. Locate `01_GENESIS/00_GENESIS_CORE/00_PORTAL/PORTAL`.
3. Load the portal entry point and its linked navigation resources.
4. Display the portal as the primary Genesis GUI landing page.
5. If the canonical portal cannot be found, report the exact missing path and stop. Do not silently load an obsolete dashboard or create a replacement.

## Path and Naming Rules

- Use `00_PORTAL/PORTAL` as the authoritative portal location.
- Do not use the former dashboard location as the active entry point.
- Preserve the existing portal contents and structure.
- Do not create duplicate portal/dashboard directories.

## Status

On successful initialization, report that Genesis is active and that the canonical Portal has been loaded. Do not report success until the portal location has been resolved.
