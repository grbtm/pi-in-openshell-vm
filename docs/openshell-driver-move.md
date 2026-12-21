# The microVM driver's move

OpenShell is moving its local compute drivers (Docker, Podman and the microVM driver this setup uses) out of its core repository. Core keeps the gateway, the CLI and the Kubernetes driver.

## What it means for this setup

- **v0.1.12 is the last core release with the microVM driver** and with the `.deb` and `.rpm` packages. Its assets stay available, so the installer in [step 1](../README.md#1-install-openshell), with v0.1.12 in both places, keeps working.
- **Don't upgrade OpenShell past v0.1.12.** From v0.1.13 on, the macOS Homebrew formula has no driver and the gateway exits at startup, and the installer can't install on Linux ([v0.1.13 release notes](https://github.com/ai-openshell/openshell/releases/tag/v0.1.13), [#6463](https://github.com/ai-openshell/openshell/pull/6463), "Known breakage").
- **v0.1.12 gets no more fixes:** OpenShell supports only the newest patch of each release line ([SECURITY.md](https://github.com/ai-openshell/OpenShell/blob/main/SECURITY.md#supported-versions)). Until the hold ends, watch its [security advisories](https://github.com/ai-openshell/OpenShell/security/advisories) and stop using the setup if one affects the gateway, the supervisor or the microVM driver.
- **Two critical advisories affect v0.1.12, with no backport** ([GHSA-g344-x5pr-jph6](https://github.com/ai-openshell/openshell/security/advisories/GHSA-g344-x5pr-jph6), [GHSA-3wpq-8cfx-pc7f](https://github.com/ai-openshell/openshell/security/advisories/GHSA-3wpq-8cfx-pc7f)): a sandbox can get past MCP, JSON-RPC and GraphQL rules. They don't affect this setup, whose rules are all `protocol: rest`. Until the hold ends, don't add rules for those protocols to `policy.yaml` or a provider profile.

## Where the driver goes

- The driver code now lives in [ai-openshell/desktop](https://github.com/ai-openshell/desktop), with its own maintainers and CI. Its own macOS build has the Docker and Podman drivers only ([desktop#16](https://github.com/ai-openshell/desktop/pull/16)).
- Installable packages are to come from [ai-openshell/packages](https://github.com/ai-openshell/packages), as one bundle of a core release and a matching `desktop` release ([#6042](https://github.com/ai-openshell/openshell/issues/6042)). For macOS, `packages` is to build a Homebrew install that includes the microVM driver ([packages#35](https://github.com/ai-openshell/packages/issues/35)). That work isn't merged yet.
- Neither repository has published a release yet. `packages` has published only Linux pre-releases.

## When the hold ends

When `packages` publishes a release with the macOS install from [packages#35](https://github.com/ai-openshell/packages/issues/35), or `desktop` publishes a release with the microVM driver for macOS. Then this repo is upgraded with a test round on the Mac, as in [Upgrading](troubleshooting.md#upgrading), and this page and the README's warning go.

To check: the [releases of `desktop`](https://github.com/ai-openshell/desktop/releases) and [of `packages`](https://github.com/ai-openshell/packages/releases), and the plan in [#5200](https://github.com/ai-openshell/openshell/issues/5200).

## Sources

- [#5200](https://github.com/ai-openshell/openshell/issues/5200): the five-step plan for the move.
- [#6463](https://github.com/ai-openshell/openshell/pull/6463): removes the drivers and packages from core, with a list of what breaks until the new repositories publish.
- [v0.1.13 release notes](https://github.com/ai-openshell/openshell/releases/tag/v0.1.13): the first core release without the drivers and packages.
- [RFC 0019, #4426](https://github.com/ai-openshell/openshell/pull/4426): the split of OpenShell into a smaller core and separate repositories, merged as an RFC.
- [v0.1.12 release notes](https://github.com/ai-openshell/openshell/releases/tag/v0.1.12): the driver code is frozen in core "while they move to `ai-openshell/desktop`".
