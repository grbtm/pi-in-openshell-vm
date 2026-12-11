# The microVM driver's move

OpenShell is moving its local compute drivers (Docker, Podman and the microVM driver this setup uses) out of its core repository. Core keeps the gateway, the CLI and the Kubernetes driver.

## What it means for this setup

- **v0.1.12 is the last core release with the microVM driver** and with the `.deb` and `.rpm` packages. Its assets stay available, so the installer in [step 1](../README.md#1-install-openshell), with v0.1.12 in both places, keeps working.
- **Don't upgrade OpenShell past v0.1.12.** After a later core release, the macOS Homebrew formula has no driver and the gateway exits at startup, and Linux package installs fail ([#6463](https://github.com/ai-openshell/openshell/pull/6463), "Known breakage").
- **v0.1.12 stops getting fixes** once v0.1.13 is out: OpenShell supports only the newest patch of each release line ([SECURITY.md](https://github.com/ai-openshell/OpenShell/blob/main/SECURITY.md#supported-versions)). Until the hold ends, watch its [security advisories](https://github.com/ai-openshell/OpenShell/security/advisories) and stop using the setup if one affects the gateway, the supervisor or the microVM driver.

## Where the driver goes

- The driver code now lives in [ai-openshell/desktop](https://github.com/ai-openshell/desktop), with its own maintainers and CI.
- Installable packages are to come from [ai-openshell/packages](https://github.com/ai-openshell/packages), as one bundle of a core release and a matching `desktop` release ([#6042](https://github.com/ai-openshell/openshell/issues/6042)).
- Neither repository has published a release yet.

## When the hold ends

When `desktop` or `packages` publishes a release with the microVM driver for macOS. Then this repo is upgraded with a test round on the Mac, as in [Upgrading](troubleshooting.md#upgrading), and this page and the README's warning go.

To check: the [releases of `desktop`](https://github.com/ai-openshell/desktop/releases) and [of `packages`](https://github.com/ai-openshell/packages/releases), and the plan in [#5200](https://github.com/ai-openshell/openshell/issues/5200).

## Sources

- [#5200](https://github.com/ai-openshell/openshell/issues/5200): the five-step plan for the move.
- [#6463](https://github.com/ai-openshell/openshell/pull/6463): removes the drivers and packages from core, with a list of what breaks until the new repositories publish.
- [RFC 0019, #4426](https://github.com/ai-openshell/openshell/pull/4426): the proposal to split OpenShell into a smaller core and separate repositories. It is still open.
- [v0.1.12 release notes](https://github.com/ai-openshell/openshell/releases/tag/v0.1.12): the driver code is frozen in core "while they move to `ai-openshell/desktop`".
