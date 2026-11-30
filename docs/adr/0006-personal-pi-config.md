# ADR 0006: Personal Pi config

- **Status:** Accepted. Built; the open tests need a Mac.

## Context

Pi users keep their own setup in Pi's config folder (`~/.pi/agent`): settings, skills, extensions and packages, among others. Each sandbox starts with Pi's defaults. A repo's own Pi setup (`.pi/`, `.agents/skills`) already works, behind Pi's trust prompt (`docs/usage.md`), but only for that repo.

What Pi loads in a sandbox is of three kinds:

- **Core:** what every sandbox needs: Pi, the context file and the Git settings.
- **Optional integrations:** the client of a provider that this repo has a profile for. It is in every image and works once its provider is added. Web search is one ([ADR 0003](0003-network-access.md), decision 4).
- **Personal config:** a user's own settings, skills, extensions and packages.

Core and integrations are tracked and reviewed in this repo; personal config is neither. What needs a provider profile or a rule in the policy is an integration, not personal config.

Mounting `~/.pi/agent` is not an option: nothing from the Mac is mounted (README, "Security model"), and the folder holds credentials and sessions. Pi's [containerization guide](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/containerization.md) advises against it too.

## Decision

1. **A folder `pi-agent/personal/`, with the layout of Pi's config folder.** A `.gitignore` inside it (`*`, `!.gitignore`) keeps its content out of Git. "Personal" is the word Pi's docs use for this scope. How to use it: [`docs/usage.md`](../usage.md#personal-pi-config).
2. **The image takes only Pi's own config files from the folder:** what Pi's [configuration docs](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/configuration.md) list for its config folder, except its credentials (`auth.json`) and the files the sandbox brings itself: `models.json`, in which Pi also accepts a literal key, and the context files, of which Pi loads one per folder: an `AGENTS.override.md` would take the place of the sandbox's `AGENTS.md`. `.dockerignore` lists the files that pass; personal instructions go into `APPEND_SYSTEM.md`.
   - **A list of what passes, not of what stays out:** Pi, its extensions and its packages write state, credentials and logs into the folder, under names no list could foresee.
   - **No file of a package's own,** even a definition in Markdown: pi-subagents' `agents/` and `chains/` go into each repo's `.pi/`, where pi-subagents also reads them. Never `web-search.json`, pi-web-access's key store, whose entries can be shell commands.
   - **Not the folder of an integration's skill** (`skills/kagi-search`): so no file comes from both the folder and this repo.
   - **The folder's files are copied last,** after every other step of the build. No build step but a `chmod` runs with them: the image's own `npm ci` reads the `.npmrc` of the folder it installs in, and such a file can make npm run a program even with install scripts off.
3. **The copied files are readable and writable for the VM's user,** without setuid and setgid bits. Owners don't survive the conversion to the VM's disk (comment in `Dockerfile.pi`), so a file that only its owner can read on the Mac would be unreadable in the VM. Pi writes `settings.json` later, and Orca adds its own extensions to `extensions/` ([ADR 0001](0001-orca-via-ssh.md)). `Dockerfile.pi` sets this for the whole folder, the image's own files included. That gives the VM's user nothing new: the folder is writable for all, and the conversion drops its sticky bit, so the VM's user can replace any file in it anyway.
4. **Packages are installed in the VM, by `pi-sandbox run`.** They are listed under `packages` in the folder's `settings.json`. When that file exists, `run` starts Pi once with `PI_OFFLINE` empty in the new sandbox, before it clones the repo (`PI_OFFLINE= pi --no-approve --list-models`). Pi then installs the listed packages that are missing (empty, the variable still keeps Pi's model catalog offline), as the VM's user and under the sandbox's policy, which allows npm's registry read-only. `--no-approve` leaves a repo's own settings out. After that, Pi loads the packages with `PI_OFFLINE=1`.
   - **Not in the Docker build:** it runs on the Mac as root, with open network access and outside the sandbox's policy, and its result is the image every sandbox boots from. What the build installs for Pi and the integrations is tracked here; a user's packages are not.
   - **A failed install warns and doesn't stop `run`.** Without the install, a listed package is missing in the VM without a message, because `PI_OFFLINE=1` stops Pi from installing it at startup. Pi exits with 0 even when a package fails to install, so `run` looks for Pi's warning in its output.
   - **npm packages only.** Git in the VM reaches only the sandbox's own repo ([ADR 0004](0004-git-host.md)), so Pi can't install a package from git. Such a package can be downloaded as a tarball and installed from its path, by hand.
   - **Entries should be pinned** (`npm:NAME@VERSION`). Each sandbox installs when it is created, so a pin is what keeps sandboxes on one version of a package; it doesn't fix the package's dependencies.
   - **Install scripts run,** in the VM. A package that compiles native code needs a compiler, which the image doesn't have.

## Consequences

- **No new way out of a running VM:** extensions, skills and packages run as code in the VM, which the security model already assumes, and reach only the hosts that the policy and the providers allow. A package that needs another host doesn't work until the host is allowed (`docs/security.md`, "Allowing another host"). A proxy in `settings.json` (`httpProxy`) doesn't change that: the VM has no network device, so OpenShell checks every connection, the one to the proxy included.
- **The sandbox's rules don't depend on Pi's instructions:** the policy and the ruleset enforce them ([ADR 0004](0004-git-host.md)), so a personal config that changes the instructions (`docs/security.md`) changes only what the context file asks for.

## Options not chosen

- **Pi's config files plus the Markdown definitions that packages keep in the folder,** such as pi-subagents' `agents/` and `chains/`: each package names its own files, so the list would grow with the user's packages, and only the package knows which of its files hold keys or commands. Pi's own list is short and closed.
- **Installing the packages in the Docker build,** with `pi install` for each entry and npm's install scripts off: see decision 4. In a test build, a package from git still ran its own code as root: npm reads the `.npmrc` of the folder it installs in, and a package from git brings one. For packages from npm's registry no such way was found, but the build would still download and unpack them as root, and a package that needs an install script would fail only when Pi loads it.
- **Packages copied in as folders,** listed by path: their dependencies would have to be built for Linux by hand, and a plain `npm install` adds a second copy of Pi, which Pi's own installer leaves out.
- **Shipping chosen packages in the image:** they would be opinionated for every user, and their updates would need tracking here.
- **Uploading the folder at `run`,** as `models.json` is: it would spare the rebuild after a change, but the list of files in decision 2 would move into `pi-sandbox`, and an upload replaces the image's files at the same paths.
- **A personal Dockerfile built `FROM pi-agent:local`:** `pi-sandbox` would need a setting for the image name, and the layers of such an image come after this repo's, so a personal `AGENTS.md` would replace the sandbox's.
- **Personal files next to the tracked ones in `pi-agent/`:** files of two owners in one folder, where a `git pull` that adds a file at a path in use fails.

## Open tests

- The image has exactly the folder's allowed files, and in the VM they are readable and writable for its user.
- `run` installs a list of several packages through `openshell sandbox exec`, and for a git entry warns and goes on.
