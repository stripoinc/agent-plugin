# Stripo Agent Plugin

Create and edit native, editable Stripo emails with Claude Code, Codex or another MCP-capable
agent. The plugin is text only: two skills that teach the craft of email design, while every
read and write goes through your authenticated Stripo MCP connection. It does not send emails or
schedule campaigns.

## Skills

| Skill | Capabilities |
| --- | --- |
| `email-from-reference` | Create an email from a brief, website, template, HTML, screenshot or supplied images; rebuild an explicitly selected email or template; check saved desktop/mobile screenshots. |
| `email-model-editor` | Edit native copy, links, images, layout, styles, document title and preheader in existing emails and templates. |

The skills hold the craft: reading references, carrying a layout over, matching colors, working
with images and checking the result on screenshots. The rules of the email model, its schema and
the order of work come from the Stripo MCP server itself (`get_document_state_rules`), so the
skills do not depend on the editor version.

## Install

Requirements: an agent with MCP tools and image inspection. Screenshots come as images in the
tool's answer; a client that does not show them needs a way to open web links, and so does reading
exported HTML, since both also arrive as temporary links. Hosting an image file the user supplied
also needs an HTTP PUT of that file (for example `curl` in a shell); without it the agent asks
for a public link to the image instead. Node.js and the bundled scripts of 0.14 are no longer
needed.

Claude Code:

```text
/plugin marketplace add stripoinc/agent-plugin
/plugin install stripo@stripo
```

`/reload-plugins` reloads changed skills.

Codex:

```sh
codex plugin marketplace add stripoinc/agent-plugin
codex plugin add stripo@stripo
```

Start a new session to load the installed skills.

The skills require an authenticated `stripo-mcp` connection configured separately in your agent;
see [How to connect your AI assistant to Stripo](https://support.stripo.email/en/articles/15921958-how-to-connect-your-ai-assistant-to-stripo).
Stripo uses `https://mcp.stripo.email/mcp` with scopes `mcp:tools` and `offline_access`.
The plugin contains no tokens, client secrets or fixed MCP server entry. Browser sign-in belongs
to you and your agent's OAuth flow; never paste tokens into chat or plugin files.

Other clients with an authenticated Stripo MCP connection can load `skills/` from this repository.

## Examples

- "Create a Stripo email from this brief and check its saved desktop and mobile previews."
- "Change the CTA and image in this email, keeping the rest of its layout."

## Data and external services

The agent calls the authorized Stripo MCP server: it reads the email's structure and element
settings, changes the email with explicit operations, and receives screenshots as PNG
images in the tool's answer, with temporary links for hosts that do not show them. The plugin ships no scripts or file
helpers.

Stripo image generation/editing consumes the project's image quota. Image jobs receive the
requested prompts and authorized reference assets. Uploading or generating an image returns a
hosted URL; inserting it into an email is a separate write. A supplied image is not permission to
generate a substitute. The plugin carries no separate image-provider credentials.

Website references use the agent's authorized browser session. The destination receives normal
browser requests. This plugin has no hosted browser service, publisher proxy or background hook.
Host and external-provider data handling follows their own terms and settings.

See [Stripo privacy](https://stripo.email/privacy-policy/),
[terms of use](https://stripo.email/terms-of-use/) and [support](https://support.stripo.email).

## Limits and maintenance

Access depends on the selected project's permissions, available MCP tools and quotas. The plugin
cannot change external name/project/folder metadata or rank emails by sending performance.
Missing capabilities and incomplete visual checks are reported explicitly.

The skills need a Stripo MCP server that serves the operations tools (`get_document_state_rules`,
`get_document_structure`, `get_document_element_state`, `patch_document_state`); servers without
them keep working with plugin 0.14.

The repository root is the installable plugin; `skills/` contains the Stripo-owned instructions.
They are built from `release/hosts/stripo/v2` in `convo-email-agent` with
`npm run build:stripo-v2` and synchronized whole:

```bash
rsync -a --delete <convo-email-agent>/dist/convo-email-agent/stripo-v2/skills/ skills/
```

For a plugin release, update the version in `plugin.json`, `.codex-plugin/plugin.json` and
`.claude-plugin/plugin.json` together.

The development-only `evals/` suite checks routing and scope. Marketplace installs copy the whole
repository root, including `evals/`.

This package is distributed under the [Stripo Agent Plugin License, Version 1.0](LICENSE).
The plugin identifier remains `stripo`.
