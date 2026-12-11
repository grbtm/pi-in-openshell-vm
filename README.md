# pi-in-openshell-vm

> [!WARNING]
> **Stay on OpenShell v0.1.12.** Later OpenShell releases ship without the microVM driver that this setup needs, until the driver's new repositories publish one. Don't upgrade OpenShell before then: [The microVM driver's move](docs/openshell-driver-move.md).

Run the [Pi](https://pi.dev) coding agent in a sandbox on a Mac (Apple silicon). [OpenShell](https://github.com/ai-openshell/OpenShell) runs the sandbox as a microVM, limits its network access to an allowlist, and keeps API keys outside it.

This repo adds the `pi-sandbox` script. In a Git repo that has its `origin` on GitHub, `pi-sandbox run` clones the repo from GitHub into a new sandbox and opens a shell there, where Pi is started. Pi pushes its work to GitHub as branches, for review and merging as pull requests. The LLM that Pi works with comes from a model provider: a hosted API, or a server running locally on the Mac ([Providers](docs/providers.md)). The [Orca](https://github.com/stablyai/orca) desktop app can connect to a sandbox over SSH and run Pi there ([Using Orca](docs/orca.md)).

The sandbox narrows what Pi can reach; it doesn't stop data from leaving through the sites and APIs on the allowlist ([Security model](#security-model)).

## How it works

```text
+----------------------------------- Mac ------------------------------------+
|                                                                            |
|  +------------------------------------------+                              |
|  | microVM (the sandbox)                    |     +---------------------+  |
|  | Pi, in a clone of the repo               |     | local LLM server    |  |
|  | placeholder keys only, no Mac folders    |     | (if you run one)    |  |
|  +------------------------------------------+     +---------------------+  |
|                       |                                      ^             |
|                       | all of the VM's traffic              |             |
|                       v                                      |             |
|  +----------------------------------------------------------------------+  |
|  | OpenShell                                                            |  |
|  | checks the traffic against the policy and the providers              |  |
|  | holds the real keys, and swaps the placeholders for them             |  |
|  +----------------------------------------------------------------------+  |
|         |                       |                       |                  |
+---------|-----------------------|-----------------------|------------------+
          v                       v                       v
      hosted LLM API          the repo on GitHub      the hosts in
      web search (optional)   (Git fetch and push)    policy.yaml (read-only)

      everything else: blocked
```

OpenShell runs on the Mac in two parts. The **gateway** is a background service that creates the sandboxes and stores the real keys. A **supervisor**, one per sandbox, is a process that carries all of that VM's traffic. What a sandbox may reach is its allowlist, which comes from two places. The **policy** (`policy.yaml`, plus a rule that `pi-sandbox run` adds for Git on the one repo) lists the hosts it may read from and the folders in the VM it may use. Each **provider** is an allow rule for one service's API, together with that service's key.

## Security model

Pi has the repo's code and reads untrusted content: the repo, web pages, packages and the LLM's output can all carry instructions (prompt injection). An agent with private data, untrusted input and a way to send data out can be tricked into leaking the data ([lethal trifecta](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/), [Rule of Two](https://ai.meta.com/blog/practical-ai-agent-security/)). Every host on the allowlist, a site or an API, is a way out for data, and Pi needs at least one to reach the LLM. So this setup keeps the ways out few, and routes Pi's work through pull requests, where it can be reviewed before it reaches the Mac:

- **Network:** the VM has no network card. Its traffic reaches the outside only through the supervisor, which allows only the API endpoints of the sandbox's providers, Git fetches and pushes for the one repo on GitHub, and read-only requests (`GET`, `HEAD`, `OPTIONS`) to the hosts in `policy.yaml`.
- **Keys:** the real API keys and the GitHub token stay with OpenShell. The VM holds a **placeholder** for each, a fake key that Pi sends instead. The supervisor checks each request against the provider's rule, puts the real key in, and forwards it. A local LLM server gets its requests the same way, without a key.
- **The Mac:** nothing is mounted into the VM, and Pi and its tools are installed and run only there. Code moves in and out only through the repo on GitHub; [Set up your repo](#set-up-your-repo) says how to make GitHub require a pull request.

What this does **not** protect against, in short ([the full list](docs/security.md#what-this-does-not-protect-against)):

- **Data leaving through allowed hosts:** a hosted model provider gets the code and prompts, a search provider the searches, and code in the VM can send data out through every allowed host.
- **Pushes from the VM:** no review happens before a push. Pi can push anything it can read in the VM to the repo. In a public repo, that is public at once. At most the default branch is protected, and only with a ruleset.
- **Prompt injection:** Pi has no approval prompts, and code it leaves in the VM runs again later in that sandbox.
- **Your personal Pi config:** it runs in every new sandbox without a review, and code in the VM can read its files and send them out.
- **Programs that handle VM content:** the terminal (turn off clipboard writes by programs, OSC 52), an editor, viewers that load remote content, and a local LLM server.
- **Spending:** code in the VM can use the keys freely. Set a spending or usage limit at each service.
- **VM escapes:** the gateway and the VMs run as the macOS user who starts them, and OpenShell marks its microVM driver as experimental.

## Prerequisites

- A Mac with Apple silicon and [Homebrew](https://brew.sh). Linux with KVM should work with the Linux equivalents of these steps, but is untested.
- A repo for Pi to work on ("your repo" below), with its `origin` on GitHub.
- Docker, running for `pi-sandbox setup` and `pi-sandbox run`. It builds the image and hands it to OpenShell; no container runs.
- An LLM for Pi: an API key for a hosted model provider, or a Mac with enough memory to run one locally ([Providers](docs/providers.md)).

## One-time setup

### 1. Install OpenShell

```sh
curl -LsSf https://raw.githubusercontent.com/ai-openshell/OpenShell/v0.1.12/install.sh | OPENSHELL_VERSION=v0.1.12 sh
brew install e2fsprogs
```

On macOS, the installer creates a local Homebrew formula and runs the gateway as a Homebrew service. The microVM driver needs `mke2fs`, which `e2fsprogs` provides.

### 2. Get this repo and build the image

```sh
git clone https://github.com/grbtm/pi-in-openshell-vm ~/pi-in-openshell-vm
echo 'export PATH="$PATH:$HOME/pi-in-openshell-vm"' >> ~/.zshrc && source ~/.zshrc
pi-sandbox setup
```

`pi-sandbox setup` builds the `pi-agent:local` image from `Dockerfile.pi` and `pi-agent/` (Pi's skills, the instructions it loads into every session, the Git settings for the VM, and your [personal Pi config](#what-pi-loads-in-a-sandbox), if you have one). Every VM boots from this image. Run `pi-sandbox setup` again after changing either.

### 3. Switch the gateway to the microVM backend

This repo's `gateway.toml` sets the microVM backend, the image from step 2, and the CPUs, memory and disk of each VM. If `~/.config/openshell/gateway.toml` already exists, copy these settings into it instead of the `cp` line.

```sh
mkdir -p ~/.config/openshell
cp -n ~/pi-in-openshell-vm/gateway.toml ~/.config/openshell/
brew services restart nvidia/openshell/openshell
openshell status
openshell settings set --global --key proposal_approval_mode --value manual --yes
```

`openshell status` should say `Connected`; if it doesn't yet, wait and run the last command again. That command is required: it keeps OpenShell from approving the allow rules it drafts for blocked requests, which a sandbox's own setting could otherwise do. Never approve them yourself either; to allow a host, see [Allowing another host](docs/security.md#allowing-another-host). `pi-sandbox run` stops if the gateway lacks the microVM backend or this setting.

Optional: the gateway sends anonymous telemetry. To turn it off, put `OPENSHELL_TELEMETRY_ENABLED=false` into `~/.config/openshell/gateway.env` and restart the gateway.

### 4. Add the providers

Every sandbox needs the `github-git` provider, for Git, and one model provider. Web search is optional.

**GitHub (`github-git`):** on GitHub, create a [fine-grained personal access token](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens#creating-a-fine-grained-personal-access-token) with:

- an expiry date;
- "Only select repositories", with your repo;
- the repository permission "Contents: Read and write", and nothing else. Leave out "Workflows" on purpose: GitHub then refuses pushes from the VM that add or change a workflow.

```sh
cd ~/pi-in-openshell-vm
read -rs "PI_GITHUB_TOKEN?Token: "; echo     # not shown, not saved in the history
openshell profile import -f providers/github-git.yaml
PI_GITHUB_TOKEN=$PI_GITHUB_TOKEN openshell provider create --name github-git --type github-git --from-existing
unset PI_GITHUB_TOKEN
```

**A model provider, and optionally web search:** pick them in [Providers](docs/providers.md). Each provider's section says how to create its key, and has the commands.

## Set up your repo

Do this for each repo Pi works on, before its first `pi-sandbox run`. The examples use `~/code/myrepo`.

**Required:** the token works only for the repos it lists: if [step 4](#4-add-the-providers) didn't list this repo, change its repositories on GitHub.

**Recommended:** the steps below. `pi-sandbox` works without them and doesn't check them. Each one limits what a push from the VM can do, or what the VM can read. Decide for each repo which of them it needs.

- **Limit the token to this repo.** Without the limit, Git in the VM can at least list the branches and tags, with their commits, of every repo the token covers. All sandboxes share the one token, so with the limit they can work on this repo only: sandboxes for several repos at the same time need a token that covers all of them.
- **Protect the default branch.** Add a ruleset for it, with an empty bypass list: "Restrict deletions", "Block force pushes", and "Require a pull request before merging" with 0 required approvals. It applies to you too, and needs a public repo or a paid GitHub plan. Otherwise Pi can push to the default branch directly, and a `git pull` brings unreviewed code to the Mac. After the repo's first `pi-sandbox run`, [check that GitHub refuses such a push](docs/security.md#checking-the-sandbox).
- **Give GitHub Actions no rights Pi could borrow.** In the repo's Actions settings, give workflows read-only permissions and don't allow them to create or approve pull requests. In the general settings, leave auto-merge off. Otherwise a workflow that runs for Pi's branch can change the repo or merge a pull request.
- **Keep secrets away from Pi's branches.** Let workflows that get secrets run only on pushes to the default branch, or behind an environment that needs approval. Pi's branches are in the repo, not in a fork, so otherwise `pull_request` workflows and workflows started by tags run Pi's code with the repo's secrets.
- **Scan the history for secrets.** Run a secret scanner over the repo's whole history, and replace the secrets it finds at their service; deleting them from the history is not enough. Otherwise Pi can read them: the VM has every commit.

## Daily use

On the Mac, in your repo, push the current branch and start a sandbox. `PROVIDER` is the name of a model provider from step 4:

```sh
cd ~/code/myrepo
git push -u origin HEAD
pi-sandbox run PROVIDER
```

This creates a sandbox named after the repo's folder (`myrepo`), clones the repo into it on the current branch, and opens a shell in the clone. In that shell, start Pi. It starts with one of the provider's models; `--model` picks another, or the thinking level:

```sh
pi
pi --list-models PROVIDER            # the provider's models
pi --model PROVIDER/MODEL:high       # PROVIDER/MODEL:LEVEL, the thinking level
```

Pi pushes its work as a branch and tells you its name. Then, on the Mac:

1. Open a pull request for the branch on GitHub.
2. Review it there, **before running anything** from the branch on the Mac, including tests and builds ([what to look at](docs/security.md#reviewing-pis-pull-requests)).
3. Merge it at the commit you reviewed ([how](docs/usage.md#getting-the-results-out)), and `git pull`.

The sandbox keeps running in the background and can serve many tasks. `pi-sandbox shell` opens another shell in it, and `openshell sandbox delete myrepo` removes it, along with every commit that wasn't pushed.

Details, including Pi's trust prompt: [Using a sandbox](docs/usage.md).

## What Pi loads in a sandbox

- **Core:** Pi, the instructions it loads into every session, and the Git settings for the VM.
- **Optional integrations:** clients for the services this repo has a provider profile for, such as web search. They are in every image and work once you add their provider ([Providers](docs/providers.md)).
- **Your personal config:** your own Pi settings, skills, extensions and packages, from `pi-agent/personal/`, which Git ignores. It goes into every new sandbox, without a review ([Personal Pi config](docs/usage.md#personal-pi-config)).

## More

- [Using a sandbox](docs/usage.md): what `pi-sandbox run` checks and sets up, Pi's trust prompt, a personal Pi config, merging only the commit you reviewed, stopping and restarting a sandbox.
- [Providers](docs/providers.md): keys and setup for each model provider and web search, other models, thinking levels, rotating a key.
- [Security](docs/security.md): everything this does not protect against, reviewing Pi's pull requests, allowing another host, checking a sandbox.
- [Using Orca](docs/orca.md): running Pi from the Orca desktop app, over SSH.
- [Troubleshooting](docs/troubleshooting.md): if something fails, known issues, upgrading, cleanup.
- [Design decisions](docs/adr/): the ADRs.

## License

[MIT](LICENSE). `pi-agent/skills/kagi-search/read.mjs` is adapted from [pi-skills](https://github.com/badlogic/pi-skills) and keeps its MIT notice.
