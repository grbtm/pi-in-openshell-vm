# ADR 0003: Read-only network access for packages, code, docs and web search

- **Status:** Accepted. [ADR 0004](0004-git-host.md) lets Git in the VM fetch from and push to one repo on GitHub.

## Context

Besides its model provider, a sandbox needs packages (npm, PyPI), code and docs from the web, and web search for real work.

Every allowed host is a way out for data, even read-only ([Security](../security.md#what-this-does-not-protect-against)). Whether that matters depends on the host: data is at risk where an attacker can read the requests, or where the host fetches a URL it is given. Content also comes in: anyone can publish on GitHub, npm and PyPI, and change it at any time, so pages and packages can carry instructions for Pi.

Pi has no search tool, and its docs recommend none. Its maintainers add search with small skills: a script plus a `SKILL.md` that Pi reads when needed, such as `brave-search` in [pi-skills](https://github.com/badlogic/pi-skills). Built-in search through the model provider was declined ([pi#709](https://github.com/earendil-works/pi/issues/709)). Every reliable search API needs an account with payment details.

OpenShell restricts each rule to programs, and with `protocol: rest` to HTTP methods and paths (not request bodies). A rule also applies to every process a listed program starts. Pi runs commands through bash, and `node` and Python run any code, so in practice a rule for them is a rule for any code in the VM.

## Decision

1. **Read-only for every host, with three exceptions:** the model provider, one search path (decision 4), and Git fetches and pushes to the sandbox's own repo ([ADR 0004](0004-git-host.md)). Read-only means `protocol: rest`, `access: read-only` (`GET`, `HEAD`, `OPTIONS`), `enforcement: enforce`.
2. **The hosts are listed in `policy.yaml`,** with the programs that may reach them. A host is added there, without changing this ADR, if it passes this test: nobody else can publish there and see the requests, and the host doesn't fetch URLs it is given.
3. **Other hosts per sandbox, by hand:** `docs/security.md` shows one `openshell policy update` command that adds a read-only rule for one host to one sandbox. OpenShell's drafts are not used: it drafts a rule for every blocked connection, without method restrictions. Manual approval is OpenShell's default, but a sandbox can set its own `auto`, which approves drafted rules for any public host; only the gateway-wide setting overrides that, so the one-time setup sets it to manual, and `pi-sandbox run` checks it.
4. **Web search is optional:** the provider `kagi` and its client, a skill in this repo (`pi-agent/skills/kagi-search`). The skill is in every image, in Pi's skills folder (`/var/lib/pi-agent/skills/kagi-search`), and works once the provider is added. It is an optional integration ([ADR 0006](0006-personal-pi-config.md), "Context").
   - Search: a short Node script sends `POST https://kagi.com/api/v1/search` with a JSON body of only `query` and `limit` ([Kagi Search API](https://kagi.com/api/docs/openapi)), and prints title, URL and snippet per result.
   - The key is an OpenShell provider, `kagi`, like Scaleway's: the VM sees a placeholder in `KAGI_API_KEY`, and OpenShell's supervisor puts the real key into `Authorization: Bearer …` only for that path. The provider's only rule is `POST /api/v1/search` on `kagi.com`, for `node`. Kagi's other endpoints, which fetch any URL server-side (`/api/v1/extract`, `/api/v0/summarize`), stay blocked. The search request's own `extract` field, which OpenShell can't see in the body, is refused by Kagi for a key limited to the Search product (`docs/providers.md`).
   - Reading pages: a second script fetches a page from the VM and converts it to Markdown, adapted from `brave-search`'s `content.js` (MIT). It reaches only the hosts allowed above.
5. **Pi is told the rules:** the image installs `pi-agent/sandbox-context.md` as Pi's global context file. It says: no `git clone` of other repos (use `codeload.github.com` tarballs), Python packages into a virtual environment, and a blocked host means asking the user, not working around it. It leaves out the search skill, which works only with the optional `kagi` provider; Pi finds skills by their description.

## Consequences

- **No `git clone` or `git push` in the VM,** except for the sandbox's own repo (ADR 0004). Git over HTTPS sends a `POST` even for cloning. Other repos come in as tarballs from `codeload.github.com` (`pi-agent/sandbox-context.md`) and from the registries; packages that depend on Git URLs don't install.
- **What still leaves** through the allowed hosts and the search path, and what to check in a lockfile that comes back: [`docs/security.md`](../security.md#what-this-does-not-protect-against).

## Options not chosen

- **`brave-search` from pi-skills with the Brave Search API:** the same shape, but it needs a separate Brave account with a credit card on file.
- **Kagi's hosted MCP server** (`mcp.kagi.com/mcp`, which Pi's built-in MCP client could use): it also offers `kagi_extract`, which fetches any URL. OpenShell's `protocol: mcp` can limit calls by tool name, but Pi's MCP client also sends a `GET` and a `DELETE` that the rules would have to admit, and this needs an `mcp.json` and more testing than one REST path.
- **Kagi's local MCP server (`kagimcp`):** a Python and `uv` stack in the VM, and it also offers `kagi_extract`.
- **Scraping a search results page** (DuckDuckGo, or Brave as `brave-search` once did): no key, but it can break without notice. `brave-search` moved to the API after rate limits (HTTP 429).
- **Self-hosted SearXNG on the Mac:** no key, but a new service on the Mac that the VM can reach, and it scrapes search engines underneath.
- **[pi-web-access](https://github.com/nicobailon/pi-web-access):** large and fast-changing. Its keyless default, Exa's hosted MCP server, uses `POST`, and it clones GitHub repos.
- **Search through the model provider** (OpenAI's or Anthropic's server-side search): needs one of those providers (see [ADR 0005](0005-anthropic-provider.md)), and Pi doesn't support it.
- **Reading any page** (also as an opt-in for some sandboxes): read-only access to every host, or a hosted fetcher of any URL (Jina Reader, Exa crawling, Kagi's `/api/v1/extract`), which fails the test in decision 2. Either lets code in the VM send data to any server: in the URL of a request, and with every host open, in its headers too. The hosts in `policy.yaml` plus those added by hand (decision 3) cover the work. To revisit when the hosts that real work needs keep failing that test, or are too many to add by hand.
- **Allowing `POST` to GitHub's `…/git-upload-pack` for `git clone` of any repo:** another exception for a convenience that tarballs cover. ADR 0004 allows it for the sandbox's own repo only.
- **A `pi-sandbox allow` command:** safe input checks and conflict handling for something used rarely; a command in `docs/security.md` does the same.
