# Troubleshooting, upgrading and cleanup

## If something fails

| Symptom | Fix |
|---|---|
| `openshell` commands can't reach the gateway | Check `openshell status`; restart with `brew services restart nvidia/openshell/openshell`. |
| A sandbox is stuck in `Completed` or `Error`, e.g. after a gateway restart with `prepare guest overlay disk failed` in `openshell sandbox get <name>` | `openshell sandbox stop <name>`, then `openshell sandbox start <name>`. Don't run `start` alone ([#4505](https://github.com/ai-openshell/OpenShell/issues/4505)). If that fails, push what you can and delete the sandbox. |
| Every name lookup in a sandbox fails (`getaddrinfo EAI_AGAIN` or `ENOTFOUND`, and `policy_dns_upstream_timeout` in `openshell logs <name>`), e.g. after the Mac slept, changed networks or connected a VPN | `brew services restart nvidia/openshell/openshell` for all sandboxes, or `openshell sandbox stop <name>`, then `openshell sandbox start <name>`: OpenShell keeps the Mac's DNS server from when the sandbox started ([#5197](https://github.com/ai-openshell/OpenShell/issues/5197)). |
| Orca's setup on a sandbox says the host is missing system libraries | Its terminals need `/dev/ptmx` and `/dev/pts` in the folder rules of `policy.yaml`, where this repo has them. Restore them and create a new sandbox. |
| Pi has no models, or a model fails with a connection error | Use a model of the provider the sandbox was created with (`pi --model …`). |
| A provider that worked before answers every request with `403`, in a new session too, and `openshell logs <name>` shows no denial for it | Its key may have expired or been revoked, even if the error doesn't say so. Create a new key and load it as in [Rotating a key](providers.md#rotating-a-key). |

## Known issues

- If Pi reads text that looks like an OpenShell key placeholder but isn't a valid one, every later request in that session fails with `403 credential_placeholder_in_request_body`. OpenShell refuses to forward it. Start a new session with `/new`; resuming the old one fails again.

## Upgrading

- **OpenShell:** stay on v0.1.12 for now: later releases ship without the microVM driver ([The microVM driver's move](openshell-driver-move.md)). For a release that has it, read the [release notes](https://github.com/ai-openshell/OpenShell/releases) and compare `policy.yaml` with the new [default policy](https://docs.nvidia.com/openshell/latest/how-it-works/policies/default-policy). Push the work in every sandbox you still need: the installer restarts the gateway, which stops the sandboxes. Then re-run the installer from [step 1](../README.md#1-install-openshell) with the new version in both places (the URL and `OPENSHELL_VERSION`), and create new sandboxes. `brew upgrade` doesn't see new releases: the installer's Homebrew formula is local. With Orca, remove each old sandbox as in [Removing a sandbox](orca.md#removing-a-sandbox) and add the new one's entry as in [Setup](orca.md#setup): an entry from an older release may no longer connect.
- **Pi:** change `PI_VERSION` in `Dockerfile.pi`, run `pi-sandbox setup` again, and create new sandboxes: they boot from the new image.
- **The search skill's packages:** change the versions in `pi-agent/skills/kagi-search/package.json`, update `package-lock.json` with the Node image that `Dockerfile.pi` is built from, and run `pi-sandbox setup` again:
  ```sh
  docker run --rm -v "$PWD/pi-agent/skills/kagi-search:/w" -w /w \
    "$(sed -n 's/^FROM //p' Dockerfile.pi)" \
    npm install --package-lock-only --ignore-scripts
  ```

## Cleanup

Delete each sandbox, each provider you created and its profile, then the image and the gateway's config:

```sh
openshell sandbox delete myrepo
openshell provider delete NAME
openshell profile delete PROFILE
docker rmi pi-agent:local
rm ~/.config/openshell/gateway.toml
```

With Orca, also remove `~/.ssh/pi-sandbox.config` and its `Include` line from `~/.ssh/config`.

Delete the GitHub token and the API keys at their services too.
