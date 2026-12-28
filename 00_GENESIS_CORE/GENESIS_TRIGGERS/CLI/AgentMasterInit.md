---
title: AgentMasterInit
component: Genesis Trigger
path: 01_GENESIS/GENESIS/00_GENESIS_CORE/GENESIS_TRIGGERS/CLI/AgentMasterInit.md
version: 1.2.0
status: implementation specification
author: Luke Nallen
---

# AgentMasterInit

## Trigger

Execute this trigger when the user enters the following command, matching it case-insensitively:

```text
Genesis initialise Agent-Master
```

## Purpose

Connect Genesis to the authenticated user's private GitHub repository named `Agent-Master`.

- If the private repository already exists, connect to it and preserve its contents.
- If it does not exist, create it as a private repository, clone the official public Agent Master repository, and push the cloned repository into the new private repository.
- After verification, register the private repository as the persistent destination for future Genesis-generated components.

The private repository is the operational source of truth for the user's Agent Master installation and future Genesis generations. The public repository is the official distribution source only.

## Repository configuration

| Setting | Value |
|---|---|
| Official source | `https://github.com/LukeNallenRepo/Agent-Master.git` |
| Source repository | `LukeNallenRepo/Agent-Master` |
| Destination repository name | `Agent-Master` |
| Destination owner | Authenticated GitHub account |
| Destination visibility | Private |
| Destination default branch | Match the source default branch unless an explicit supported branch policy says otherwise |
| Private remote | `origin` |
| Official source remote | `upstream` |

## Execution workflow

### 1. Authenticate with GitHub

1. Use the connected GitHub integration or supported OAuth flow.
2. Identify the authenticated GitHub username.
3. Confirm permissions to:
   - List and inspect the user's repositories.
   - Create a private repository when required.
   - Read the public source repository.
   - Push commits to the user's private repository.
4. Never request, expose, log, or store personal access tokens or other credentials in repository files.

If authentication or required permissions are unavailable, stop and report the exact missing permission or failed stage.

### 2. Check whether the private repository exists

Search the authenticated user's repositories for a repository named exactly `Agent-Master`. Do not mistake the official public source repository owned by `LukeNallenRepo` for the user's private destination.

#### If the private repository exists

1. Retrieve its repository metadata.
2. Confirm its owner is the authenticated user and verify its visibility and access permissions.
3. Connect Genesis to this repository; do not create a replacement and do not reset its branch.
4. Inspect the repository's default branch, files, component manifest and provenance metadata where available.
5. Apply the component reconciliation rules below.
6. Preserve user-created files, custom components, and existing Genesis-generated content.

#### Existing repository reconciliation rules

For each official component that is managed by the distribution:

- **Exists and matches:** skip it without creating a commit.
- **Exists but differs:** compare source version, installed version, provenance and local modifications. Update only when the version policy establishes that the update is safe.
- **Missing from the private repository:** add it only if it is an official managed component and its destination path does not conflict with user content.
- **Modified locally or conflicting:** preserve the private version and flag it for review. Never silently overwrite it.
- **Present privately but absent from the public source:** retain it. Do not delete it automatically.
- **No reliable version/provenance information:** preserve the private copy and flag it for review rather than assuming the public copy is authoritative.

Do not perform a wholesale mirror, force push, branch reset, or destructive synchronisation on an existing private repository.

### 3. If the private repository does not exist: create and populate it

Provision the private destination from the official public repository.

#### 3.1 Validate the source

1. Access `https://github.com/LukeNallenRepo/Agent-Master`.
2. Confirm that the source repository exists and is readable.
3. Determine its default branch and current source commit.
4. Record the source commit SHA and source version/release, if available.
5. Stop if the source cannot be validated.

#### 3.2 Create the private destination

1. Create a repository named exactly `Agent-Master` under the authenticated user's GitHub account.
2. Explicitly set repository visibility to **private**.
3. Do not initialise the destination with a README, licence, `.gitignore`, or other starter commit; it must be empty so the source history can be pushed cleanly.
4. Confirm the created repository belongs to the authenticated user and is private.
5. If creation fails because the repository already exists, re-check the repository and follow Section 2. Do not create a differently named repository as a fallback.

#### 3.3 Clone the public source and push to the private destination

Use a Git-capable execution environment with the authenticated GitHub integration's secure credentials. Do not place credentials in the clone URL, shell history, logs, or files.

Run the equivalent of the following sequence, substituting the authenticated user's verified private repository URL:

```bash
git clone https://github.com/LukeNallenRepo/Agent-Master.git
cd Agent-Master

# Preserve the official public repository as the upstream source.
git remote rename origin upstream

# Add the authenticated user's private repository as the write destination.
git remote add origin https://github.com/<AUTHENTICATED_USER>/Agent-Master.git

# Verify remote identities before writing.
git remote -v

# Push the source default branch and its history.
git push -u origin <SOURCE_DEFAULT_BRANCH>

# Push tags so source release/version references are retained.
git push origin --tags
```

Execution requirements:

- Preserve the source commit history; do not recreate the files as unrelated individual commits.
- Preserve the source default branch and tags.
- Push additional branches only when they are part of the defined Agent Master distribution policy.
- Confirm `origin` points to the user's private repository and `upstream` points to the official public repository before pushing.
- Never push to the public source repository.
- Never use `--force` or force-push as a routine initialisation step.
- If the destination is unexpectedly non-empty, stop and inspect it instead of overwriting it.
- If the runtime cannot execute Git clone/push, do not claim that cloning occurred. Use an explicitly approved Git-object/API migration implementation that preserves the required commit history, refs and tags, or report that a Git-capable runtime is required.

#### 3.4 Confirm the push

After pushing:

1. Retrieve the private repository metadata again.
2. Confirm the expected default branch exists.
3. Confirm its branch head matches the source commit SHA used for the initial clone.
4. Confirm expected tags were transferred.
5. Confirm the private repository remains private.
6. Confirm the two remote identities in the execution environment.

If any check fails, stop before registering the repository as ready.

### 4. Verify repository integrity

Verify the private repository before enabling Genesis writes.

At minimum, check:

- Repository owner matches the authenticated GitHub account.
- Repository name is exactly `Agent-Master`.
- Repository visibility is private.
- Genesis has the required read and write permissions.
- Expected Agent Master root structure exists.
- Expected packaged agents, triggers, skills, personas, workflows, registries, configuration and runtime components are present where applicable to the source repository.
- Default branch is valid.
- For a newly provisioned repository, the private branch head matches the source commit used for cloning.
- Required source tags are present where applicable.
- Component manifest/registry is consistent with the installed files, where a manifest exists.
- `origin` is the user's private repository.
- `upstream` is the official public repository.
- No required files are missing or unintentionally altered.

For an existing repository, report integrity issues and unresolved conflicts without overwriting user data to make checks pass.

If critical integrity checks fail, do not register the repository as ready for Genesis writes.

### 5. Register the private repository with Genesis

Only after successful verification:

1. Register the user's private `Agent-Master` repository as the active persistent Agent Master destination.
2. Store the following in the secure Genesis runtime registry:
   - Authenticated GitHub account identifier.
   - Repository owner and name.
   - Private repository URL and repository ID.
   - Default branch.
   - `origin` private remote identity.
   - `upstream` official source identity.
   - Installed source version/release and commit SHA, if available.
   - Verification result and timestamp.
   - Confirmed read/write capability.
3. Configure all relevant Genesis generators and persistence services to resolve this registration when writing components.
4. Ensure future Genesis-generated agents, skills, triggers, personas, workflows and other components are committed to the user's private repository using their configured component paths.
5. Do not write user-generated components to the public distribution repository.
6. Keep credentials in the authorised integration's secure credential store. Never store credentials in Git, repository files, or ordinary configuration.

If the shared `AgentMasterPersistence` service is present, register this repository with that service and make it the mandatory write interface for Genesis generators. Do not claim persistence is active until the service has verified an actual write capability.

## Operational safeguards

- **Idempotency:** Re-running the trigger must reconnect to the same private repository without duplicating files, commits, or resetting its history.
- **Existing repository protection:** Never replace, reset, or force-push an existing private repository during initialisation.
- **Private by default:** A newly created destination must be private. Never fall back to public visibility.
- **Source/destination separation:** Public repository is distribution `upstream`; private repository is operational `origin`.
- **No destructive synchronisation:** Do not delete private components solely because they are absent from the public source.
- **No silent overwrites:** Preserve private modifications when version/provenance rules do not establish a safe update.
- **Credential safety:** Never expose credentials in URLs, logs, commits, files, or reports.
- **Failure handling:** Stop on authentication, permission, source validation, repository creation, clone, push, or critical integrity failures. Identify the failed stage and do not claim success.
- **No false completion:** A repository is not initialised until it is private, populated or connected, integrity-checked, and registered for future Genesis writes.

## Completion report

Return an initialisation report containing:

- Authenticated GitHub account name.
- Private repository name and link.
- Outcome: connected to existing repository or newly created and populated.
- Official source repository.
- Source version/release and commit SHA, if available.
- Private default branch and branch-head SHA.
- Tags/branches transferred, where applicable.
- Components added, skipped, updated, or flagged for review (existing repository path).
- Integrity verification results.
- Read/write permission verification.
- Confirmation that Genesis is registered to write future generations to the private repository.

## Success condition

`AgentMasterInit` succeeds only when Genesis has authenticated with the user's GitHub account, connected to the correct private `Agent-Master` repository (existing or newly created), populated a newly created repository from the official public source while preserving its Git history, verified repository integrity, and registered the private repository as the persistent destination for future Genesis generations.
