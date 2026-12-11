# Using a sandbox

How to start a sandbox, run Pi in it and get its work out, after the [setup](../README.md#one-time-setup). The commands run on the Mac, in your repo, unless noted; `myrepo` stands for the sandbox's name.

## Starting a sandbox

Start a sandbox as in the README's [Daily use](../README.md#daily-use). `pi-sandbox run PROVIDER [NAME]` takes the model provider ([Providers](providers.md)) and, optionally, a name for the sandbox. It does this:

1. Checks that the gateway uses the microVM backend and manual approval ([step 3](../README.md#3-switch-the-gateway-to-the-microvm-backend)), and that `origin` is on `github.com` and has your current branch at the same commit as the Mac. If not, it stops. Uncommitted changes and untracked files stay on the Mac; it warns about them.
2. Creates the sandbox from the `pi-agent:local` image and attaches the providers. It sets Pi's environment variables and copies `models.json` and `policy.yaml` into Pi's config folder (`/var/lib/pi-agent` in the VM, which also holds Pi's settings, sessions and skills). Pi reads the allowed hosts from `policy.yaml`.
3. Installs the packages that your [personal Pi config](#personal-pi-config) lists, if you have one.
4. Lets Git in the VM fetch from and push to your repo's `origin`.
5. Clones your repo into `/sandbox/work`, with its whole history and all its branches, on the same branch as on the Mac. Submodules and Git LFS files are not set up (LFS files stay pointers).
6. Opens a shell there.

The sandbox's name is your repo's folder name, turned into lowercase letters, digits and dashes and cut to 19 characters (`openshell sandbox list` shows it). A name you pass as `NAME` must already have that form, or `pi-sandbox` refuses it.

The repo in the VM uses your Git `user.name` and `user.email`, so Pi and the model provider see them, as they see the authors in the repo's history. Commits made by Pi also get a trailer with its provider, model and thinking level, such as `Assisted-by: Pi:scaleway/MODEL (thinking: high)`. The trailer comes from a hook that the VM sets through Git's `core.hooksPath`. Hooks in the repo's `.git/hooks` therefore don't run in the VM, and a repo that sets `core.hooksPath` itself (as husky does on `npm install`) gets no trailer.

## Starting Pi

Start Pi as in [Daily use](../README.md#daily-use). Pi's `/model` also lists the models of other providers, but the sandbox reaches only its own.

Pi loads a context file, a file of instructions, into every session. The image comes with one (`pi-agent/sandbox-context.md`, installed as `AGENTS.md` in Pi's config folder). It tells Pi how to work with branches, to ask for a new host instead of working around a block, and the VM's limits. To allow another host, see [Allowing another host](security.md#allowing-another-host).

When your repo has settings or resources in `.pi/` or `.agents/skills`, Pi asks whether to trust it ([Pi's project trust](https://docs.pi.dev/latest/security)). Trusting lets the repo's extensions run in Pi and its skills steer it; it doesn't change what the VM allows. Answer "Trust" only for repos whose `.pi/` and `.agents/` you review in pull requests. Never answer "Trust parent folder". Pi saves the answer for the folder and every folder below it, and it also covers every branch checked out there later. Context files (`AGENTS.md`, `CLAUDE.md`) load whether you trust the repo or not.

## Personal Pi config

Every sandbox starts with Pi's defaults. To bring your own settings, skills, extensions and packages into every new sandbox, put them into `pi-agent/personal/` in your clone of this repo, laid out as Pi's config folder `~/.pi/agent` ([Pi's configuration](https://docs.pi.dev/latest/configuration)). Git ignores the folder's content. `pi-sandbox setup` builds it into the image: run it again after each change. Only sandboxes created after that get the change.

The image takes only Pi's own config files from the folder, such as `settings.json`, `APPEND_SYSTEM.md`, `extensions/` and `skills/` (`.dockerignore` has the full list). Everything else stays out:

- Pi's credentials and state, such as `auth.json` and `sessions/`, and the packages Pi installed on the Mac.
- `models.json`: the sandbox's comes from this repo.
- `AGENTS.md`: the sandbox has its own context file. Put your own instructions into `APPEND_SYSTEM.md`. A trusted repo's own `.pi/APPEND_SYSTEM.md` (or `.pi/SYSTEM.md`) replaces yours in that repo.
- `skills/kagi-search`: the image has its own.
- `.git`, `.npmrc` and `.env*` files anywhere in the folder, which often hold a token.
- Other files that packages keep in Pi's config folder, such as pi-subagents' `agents/` and `chains/`, or pi-web-access's `web-search.json`, which holds keys. Where a package also reads such files from a repo's `.pi/`, as pi-subagents does, they can go there, in each repo that needs them, if you trust that repo.

Write a `settings.json` for the sandbox instead of copying the one from your Mac. That one names providers, models and paths that the sandbox doesn't have: the sandbox has one model provider, and only the files in this folder. Paths in it are relative to the folder, or absolute paths in the VM (Pi's config folder is `/var/lib/pi-agent`).

What else doesn't carry over from the Mac:
- Symlinks: they are copied as links, so one that points outside the folder leads nowhere. `pi-agent/personal` itself, or a `skills/` in it, that is a link makes `pi-sandbox setup` fail: make it a folder.
- Modules built on macOS, such as native code in an extension's `node_modules`.

### Packages

List [Pi packages](https://docs.pi.dev/latest/packages) under `packages` in `settings.json`, from npm and pinned: `npm:NAME@VERSION`. `pi-sandbox run` installs them in each new sandbox, as the VM's user and under the sandbox's policy, before it clones your repo. If an install fails, it warns and goes on: the sandbox starts without that package. To install the missing packages in a sandbox that already exists, run in its shell:

```sh
PI_OFFLINE= pi --no-approve --list-models
```

- A pin fixes the package, not its dependencies: each sandbox installs them when it is created, so two sandboxes can get different versions of a dependency.
- Install scripts run, in the VM. A package that compiles native code needs a compiler, which the image doesn't have: add one to `Dockerfile.pi` (for example Debian's `build-essential` in the `apt-get install` line).
- A package from git doesn't install: Git in the VM reaches only your repo. Download it as a tarball in the sandbox, and install it from its path, in each sandbox that needs it:

  ```sh
  mkdir -p /var/lib/pi-agent/local && cd /var/lib/pi-agent/local
  curl -L https://codeload.github.com/OWNER/REPO/tar.gz/COMMIT | tar xz
  cd REPO-COMMIT && npm install --omit=dev --legacy-peer-deps
  pi install "$PWD"
  ```

- A repo's own packages, listed in its `.pi/settings.json`, aren't installed in the VM, even when you trust the repo.

### What it can do

The folder's content is yours to review: it runs in every new sandbox from its first start, without a pull request, and can change what Pi does there ([Security](security.md#what-this-does-not-protect-against)). Code in the VM can read its files and send them out, so keep keys out of them, `mcp.json` and `settings.json` included: credentials go into OpenShell's [providers](providers.md).

The folder can also turn off the trust prompt above: with `defaultProjectTrust: "always"` in `settings.json`, or an extension that answers Pi's `project_trust` event, Pi loads the `.pi/` and `.agents/skills` of every repo and branch in the sandbox without asking. A branch's extensions then run in Pi and its skills steer it as soon as Pi starts there. Leave the setting at its default, `"ask"`.

## Getting the results out

The steps are in the README's [Daily use](../README.md#daily-use). To push a branch yourself, open a shell with `pi-sandbox shell` and run `git push origin BRANCH`.

Checking Pi's branch out on the Mac runs nothing, but Pi wrote its scripts and editor settings, so run nothing from it before the review.

Pi can push to the branch again while you review, so merge with the hash of the last commit you reviewed. GitHub's CLI (`brew install gh`, then `gh auth login`) refuses if the branch has moved since:

```sh
gh pr merge NUMBER --match-head-commit HASH
```

## Sandbox lifecycle

The sandbox runs in the background until you stop or delete it. It can be used for one task after another: Pi fetches merged work and your fixes from `origin`. A repo can have several sandboxes. They share the repo on GitHub, so each can change the others' branches.

| To | Run |
|---|---|
| Leave the shell | `exit` in the VM. The sandbox and Pi's sessions stay. |
| Open a shell again | `pi-sandbox shell`. Don't use `openshell sandbox connect`: it attaches to the sandbox's first shell instead of opening a new one. |
| Pause, keeping files | `openshell sandbox stop myrepo`, later `openshell sandbox start myrepo` |
| Remove for good | `openshell sandbox delete myrepo`, after pushing |

Closing the terminal, or losing its connection, stops Pi. Its sessions stay: in a new `pi-sandbox shell`, `pi --continue` resumes the latest one in that folder and `pi --resume` lets you pick one. To keep Pi working with the terminal closed, run `pi-sandbox shell` in [tmux](https://github.com/tmux/tmux/wiki) on the Mac.

Deleting a sandbox, or one that no longer starts ([Troubleshooting](troubleshooting.md)), loses every commit that exists only in the VM, and Pi's sessions: push regularly. With Orca, [unlink it](orca.md#removing-a-sandbox) first. To keep a record of the blocked requests, save the log first: `openshell logs myrepo -n 2000 > myrepo.log`.

The repo (`/sandbox/work`) and Pi's config folder with its sessions survive a stop. `/tmp` is in the VM's memory and is cleared.

To give the sandbox files that aren't in the repo, such as test data, upload them: `openshell sandbox upload --no-git-ignore myrepo PATH /sandbox/data/`. Without the flag, files in a folder that Git ignores are left out. Code in the VM can send what you upload out, like everything else it reads: upload only what may leave the Mac.

After your repo is renamed or moved on GitHub, set `origin` on the Mac to the new address and create a new sandbox: the old sandbox's Git rule still names the old path.
