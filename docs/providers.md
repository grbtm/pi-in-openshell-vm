# Providers

How to register the providers a sandbox uses, add models and rotate a key.

A provider is two things under one name, for example `scaleway`:

- In OpenShell: an allow rule for one service's API, with the service's key if it has one. It is made from a profile (`providers/*.yaml`).
- In Pi: the list of a model provider's models. It is an entry in `models.json`, or built into Pi.

A model provider serves the LLM. `kagi`, for web search, is optional: `pi-sandbox run` attaches it to new sandboxes if you added it. `github-git`, for Git, is in the [README, step 4](../README.md#4-add-the-providers). The commands assume zsh, the macOS default shell.

| Provider | For | Key variable |
|---|---|---|
| `scaleway` | Hosted open-weight models. | `SCW_SECRET_KEY` |
| `hetzner` | Hosted open-weight models. | `HETZNER_INFERENCE_TOKEN` |
| `anthropic` | Claude models. | `ANTHROPIC_API_KEY` |
| `mistral` | Models hosted by Mistral. | `MISTRAL_API_KEY` |
| `llama-server` | A local model. | none |
| `kagi` | Web search. Optional. | `KAGI_API_KEY` |

## Registering a provider

Each section below says how to create the provider's key, and has the commands that register the provider. Run them in this repo (`cd ~/pi-in-openshell-vm`). They follow one pattern:

- `read -rs` puts the key into your shell without showing it or saving it in your history.
- `profile import` checks the profile and gives it to the gateway.
- `VAR=$VAR` in front of `provider create` passes the key to that one command. With `--from-existing`, `provider create` makes the provider from the profile and takes the key from the variable. The gateway stores the key, so you don't need it again until you rotate it.

A second `profile import` or `provider create` fails with "already exists". After a profile in `providers/` changes, for example with a `git pull` of this repo, update the gateway's copy with its `resource_version`. `PROFILE` is the `id` in the profile:

```sh
cp providers/PROFILE.yaml /tmp/PROFILE.yaml
openshell profile export PROFILE -o yaml | grep '^resource_version:' >> /tmp/PROFILE.yaml
openshell profile update PROFILE -f /tmp/PROFILE.yaml
```

## Scaleway Generative APIs (`scaleway`)

EU, open-weight models. In the Scaleway console, create an **IAM application** and a policy that gives it only `GenerativeApisModelAccess` on your project. Generate an API key for the application (not for your own user), with an expiry date. If the IAM policy is scoped to a project other than your default one, change two files of this repo before you register: `baseUrl` in `models.json` to `https://api.scaleway.ai/<project-id>/v1`, and `path` in `providers/scaleway.yaml` to `/<project-id>/v1/**`. Commit the change locally, so that `git pull` keeps it.

```sh
read -rs "SCW_SECRET_KEY?Key: "; echo
openshell profile import -f providers/scaleway.yaml
SCW_SECRET_KEY=$SCW_SECRET_KEY openshell provider create --name scaleway --type scaleway --from-existing
unset SCW_SECRET_KEY
```

## Hetzner Inference API (`hetzner`)

Open-weight models. In the Hetzner Console, open a project and create an inference token under **Inference**, with a monthly consumption cap. The provider allows only `POST /v1/chat/completions`.

```sh
read -rs "HETZNER_INFERENCE_TOKEN?Token: "; echo
openshell profile import -f providers/hetzner.yaml
HETZNER_INFERENCE_TOKEN=$HETZNER_INFERENCE_TOKEN openshell provider create --name hetzner --type hetzner --from-existing
unset HETZNER_INFERENCE_TOKEN
```

## Anthropic (`anthropic`)

Claude models. In the Claude Console, create a workspace with a spending limit, and an API key in it. Use an API key, not a Claude subscription. Recommended: as an organization admin, turn off web fetch and web search on the Console's [Capabilities](https://platform.claude.com/settings/capabilities) page. Pi uses neither, and code in the VM could use both to make Anthropic fetch any URL. The setting applies to the whole organization. Pi has the Claude models built in, those of its version in `Dockerfile.pi`; for newer ones, upgrade Pi ([Upgrading](troubleshooting.md#upgrading)). The provider allows only `POST /v1/messages` ([ADR 0005](adr/0005-anthropic-provider.md)). Its profile has the id `anthropic-messages`, not the provider's name:

```sh
read -rs "ANTHROPIC_API_KEY?Key: "; echo
openshell profile import -f providers/anthropic-messages.yaml
ANTHROPIC_API_KEY=$ANTHROPIC_API_KEY openshell provider create --name anthropic --type anthropic-messages --from-existing
unset ANTHROPIC_API_KEY
```

## Mistral (`mistral`)

In Mistral's Admin Panel, create a workspace with a monthly spending limit, and an API key in it, with an expiry date. Share no connectors with that workspace: code in the VM could use them. Pi has the Mistral models built in, those of its version in `Dockerfile.pi`; for newer ones, upgrade Pi ([Upgrading](troubleshooting.md#upgrading)). The provider allows only `POST /v1/chat/completions`.

```sh
read -rs "MISTRAL_API_KEY?Key: "; echo
openshell profile import -f providers/mistral.yaml
MISTRAL_API_KEY=$MISTRAL_API_KEY openshell provider create --name mistral --type mistral --from-existing
unset MISTRAL_API_KEY
```

## Local llama-server (`llama-server`)

No key. Start it in its own terminal and leave it running, with one of the models in `models.json`. On a Mac with 16 GB:

```sh
brew install llama.cpp
llama-server -hf unsloth/Qwen3.5-9B-GGUF:Q4_K_M --no-mmproj --alias qwen3.5-9b \
  -c 32768 --reasoning off \
  --cors-origins http://host.openshell.internal:8080 --host 127.0.0.1 --port 8080
```

On a Mac with 32 GB, one of these two. Qwen3.6-35B-A3B uses only part of its weights for each token and is the faster one:

```sh
llama-server -hf unsloth/Qwen3.6-35B-A3B-MTP-GGUF:UD-IQ4_XS --no-mmproj --alias qwen3.6-35b-a3b-128k \
  -c 131072 -np 1 -ngl all -ctk q8_0 -ctv q8_0 -ctxcp 8 -cms 0 -cram 1024 \
  --spec-type draft-mtp --spec-draft-n-max 2 \
  --cors-origins http://host.openshell.internal:8080 --host 127.0.0.1 --port 8080
```

```sh
llama-server -hf unsloth/Qwen3.8-27B-GGUF:UD-Q4_K_XL --no-mmproj --alias qwen3.8-27b \
  -c 65536 -np 1 -ngl all -ctk q8_0 -ctv q8_0 -ctxcp 8 -cms 0 -cram 1024 \
  --cors-origins http://host.openshell.internal:8080 --host 127.0.0.1 --port 8080
```

- `--reasoning off` (16 GB): thinking needs more context than fits in memory. The 32 GB models think, at the levels that Pi's `/thinking` offers for them. That needs a llama.cpp with the fix for [#20837](https://github.com/ggml-org/llama.cpp/issues/20837), without which the model's tool calls end up inside its thinking and Pi never sees them: `brew upgrade llama.cpp`.
- `--spec-type draft-mtp`: the model drafts the next tokens with its own MTP layers, which makes it faster. It needs `-np 1` and `--no-mmproj`.
- No sampling flags: Pi sends the sampling settings from `models.json` with each request, per thinking level.
- `--cors-origins http://host.openshell.internal:8080`: the VM reaches the server under that name, which llama-server otherwise rejects as a possible DNS rebinding attack. Websites in your browser still can't use the server.
- Keep `--host 127.0.0.1`, so that only your Mac reaches it, and port 8080, which `providers/llama-server.yaml` expects.
- The model `id` and `contextWindow` in `models.json` must match `--alias` and `-c`. If the model doesn't fit in memory, lower both.

Then register it in another terminal, without a key:

```sh
cd ~/pi-in-openshell-vm
openshell profile import -f providers/llama-server.yaml
openshell provider create --name llama-server --type llama-server
```

## Kagi web search (`kagi`, optional)

In Kagi's API portal, create an API key, limit it to the Search product, and set a usage limit. With that limit, Kagi refuses `extract`, which would fetch the result pages. With the provider, Pi searches the web with its `kagi-search` skill (`pi-agent/skills/kagi-search`) and reads the pages it finds on the hosts in `policy.yaml`. The provider allows only Kagi's search endpoint ([ADR 0003](adr/0003-network-access.md)). Without it, `pi-sandbox run` warns that the sandbox has no web search.

```sh
read -rs "KAGI_API_KEY?Key: "; echo
openshell profile import -f providers/kagi.yaml
KAGI_API_KEY=$KAGI_API_KEY openshell provider create --name kagi --type kagi --from-existing
unset KAGI_API_KEY
```

## Other models

`models.json` lists the models of each model provider that Pi doesn't have built in, and `pi-sandbox run` copies it into every new sandbox. To use other models, edit it ([Pi's format](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/models.md)); a new provider also needs a profile in `providers/`. Set `enforcement: enforce` on its endpoint, as the others do: without it, OpenShell only logs requests that break the endpoint's rules. Refer to a key as `${VAR}`, with the variable named under `env_vars` in the provider's profile; in the VM it resolves to the placeholder. Never put a literal key into `models.json`, and never run Pi's `/login` in the VM: both put a real key where code in the VM can read it.

## Models and thinking levels

`/model` switches models inside Pi. In `models.json`, each model's `thinkingLevelMap` maps Pi's thinking levels to the `reasoning_effort` values the model accepts ([Scaleway's](https://www.scaleway.com/en/docs/generative-apis/reference-content/supported-models/) and [Hetzner's](https://docs.hetzner.com/ai/inference-api/models/models-and-licences) values per model); `null` hides a level in `/thinking`.

## Rotating a key

Load the new key into its variable (`VAR` here) with the `read -rs` line of the provider's section (for `github-git`, in the [README](../README.md#4-add-the-providers)), then:

```sh
VAR=$VAR openshell provider update NAME --from-existing --wait
unset VAR
```

In running sandboxes, quit Pi and start it again from a new shell (`pi-sandbox shell`). Git needs no restart: GitHub's placeholder stays the same. Then delete the old key at the service.
