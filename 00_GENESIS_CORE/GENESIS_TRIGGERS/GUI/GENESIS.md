---
title: Genesis GUI Trigger
author: "Genesis"
generated_by: "Genesis"
type: genesis-trigger
status: active
trigger: genesis
interface: GUI
target_agent: "Genesis (02_AGENT_MASTER/01_AGENTS/Generalised/Genesis.md)"
---

# Genesis GUI

## Purpose

Provide the primary GUI entry point for Genesis and load its canonical portal.

## Canonical Portal Location

`01_GENESIS/00_GENESIS_CORE/00_PORTAL/PORTAL`

The dashboard has been renamed to **Portal**. All Genesis GUI navigation and startup references must use this location.

## Initialization Workflow

When the `GENESIS` GUI trigger is invoked:

1. Resolve the Genesis root directory.
2. Load the canonical portal at `01_GENESIS/00_GENESIS_CORE/00_PORTAL/PORTAL`.
3. Use the portal as the primary navigation and status interface for Genesis.
4. Preserve the portal's existing layout, linked resources, and internal structure.
5. Make no assumptions about files that are not present.

## Failure Handling

If the portal path is missing or inaccessible:

- Report the exact path that could not be resolved.
- Identify the failure as a portal-loading failure.
- Do not fall back to the previous dashboard path.
- Do not create, rename, or relocate files automatically.

## Naming and Reference Rules

- Use **Portal** as the GUI landing-page name.
- Use `00_PORTAL/PORTAL` as the canonical location.
- Update future Genesis GUI references to point to this location.
- Treat old dashboard references as obsolete unless explicitly reactivated by the user.

## Completion State

Only report the Genesis GUI as initialized after the canonical portal has been located and loaded.
