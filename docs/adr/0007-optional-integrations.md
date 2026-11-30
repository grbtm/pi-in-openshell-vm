# ADR 0007: Optional integrations, turned on per sandbox

- **Status:** Proposed, nothing built.

## Context

[ADR 0006](0006-personal-pi-config.md) sorts what Pi loads in a sandbox into core, optional integrations and personal config. An optional integration is a provider profile in this repo and its client. The only one today is web search: the provider `kagi` and the skill `kagi-search` ([ADR 0003](0003-network-access.md), decision 4). `pi-sandbox run` attaches `kagi` to a new sandbox when the gateway has it.

The image puts the skill into Pi's config folder (`/var/lib/pi-agent/skills/`). That has three effects:

- **The skill loads in every sandbox,** with or without its provider. Pi puts every skill's name and description into its system prompt, so it may call the search in a sandbox without `kagi`, where the request is blocked.
- **One folder has two owners:** the image's `skills/kagi-search` and the personal config's `skills/`. Docker merges folders file by file, so `.dockerignore` keeps a personal `skills/kagi-search` out by name, and every new integration would need a line of its own.
- **Code in the VM can change the client,** as it can change anything in Pi's config folder.

Pi also loads skills from `~/.agents/skills/` ([Pi's skills docs](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/skills.md)), at startup and without the trust prompt, as it loads its config folder. `HOME` in the VM is `/sandbox`. In a sandbox, Pi finds a skill there through a link to a folder, and a link in `/sandbox` survives `openshell sandbox stop` and `start`.

## Decision

1. **An integration's client lives in `pi-agent/integrations/PROVIDER/`,** a folder named after its provider: `pi-agent/integrations/kagi/kagi-search/` instead of `pi-agent/skills/kagi-search/`. `pi-agent/skills/` goes. Pi's config folder then holds the context file, what `run` uploads, the personal config and Pi's own state, and no skill of the image's.
2. **The image puts the clients into `/usr/local/share/pi-sandbox/integrations/`,** with their npm dependencies from the lockfile. Pi doesn't look for skills there, and `policy.yaml` makes `/usr` read-only, so code in the VM can't change them.
3. **`run` turns on the integrations of the providers it attaches.** For each folder in `pi-agent/integrations/` whose provider the gateway has, it attaches the provider, as it does for `kagi` today, and links the folder into `~/.agents/skills/` in the new sandbox, where Pi finds the skills in it. A sandbox without the provider gets no link, and Pi doesn't know the skill.
   - The provider names come from the folder names, so `pi-sandbox` names no integration.
   - The link is made in the VM, in the same `exec` as the package install (ADR 0006, decision 4), and only for a folder the image has.
4. **`.dockerignore` no longer names a skill:** the personal `skills/` and the clients no longer share a folder. A personal skill with the name of an integration's skill takes its place without touching its files: Pi loads its config folder first, skips the other skill of that name and warns at startup.

The reasons:

- **Optional means absent:** a sandbox loads only the clients it can use.
- **The personal config owns Pi's config folder alone,** so the allowlist in `.dockerignore` is the whole rule for it, with no exception per integration.
- **The client stays as it was reviewed:** it is read-only in the VM.
- **No new way out or in:** the clients reach only what the policy and their provider allow, as today. `~/.agents/skills/` is already a folder that Pi loads without asking and that code in the VM can write to ([Security](../security.md#what-this-does-not-protect-against)).

## Consequences

- **An integration is in every image but loads only where its provider is attached.** A provider added later reaches only sandboxes created after that, as today, because `run` attaches providers when it creates a sandbox.

## Options not chosen

- **Removing only the `.dockerignore` line:** a personal `skills/kagi-search` would be merged with the image's, file by file and without a warning, and the skill would still load in every sandbox.
- **Copying the clients into `/sandbox/.agents/skills/` in the image:** a folder of their own, but loaded in every sandbox, and writable.
- **`run` deleting the skill from Pi's config folder when the provider is missing:** absent where it can't work, but still one folder with two owners.
- **`run` listing the clients under `skills` in `settings.json`:** that file belongs to the personal config (ADR 0006), and Pi writes to it later.
- **One Pi package per integration, installed by `run`:** it would come from npm's registry, published and versioned outside this repo instead of reviewed in it.

## Plan

- Code: `pi-agent/integrations/kagi/`, `Dockerfile.pi`, `.dockerignore`, `pi-sandbox run` (attach and link), and the paths in `SKILL.md`, which Pi runs as written.
- Paths elsewhere: the checks in `AGENTS.md` and `docs/troubleshooting.md`.
- Docs: the README's "What Pi loads in a sandbox", the `skills/kagi-search` bullet in `docs/usage.md`, ADR 0003 decision 4 and ADR 0006 decision 2.
- This ADR's status becomes "Accepted".
