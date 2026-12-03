# Vedha360 AI plugins

Plugins that connect AI assistants to [Vedha360](https://vedha360.com), a reference for Hindu
scripture and practice. They add the read-only Vedha360 MCP connector
(`https://mcp.vedha360.com/mcp`), which looks up scripture verses with their Sanskrit source and
licence, the daily pañcāṅga for any place, the festival calendar, scripture stories, temple towns
of India and Nepal, and yātrā (pilgrimage) routes.

This repository contains:

| Path | What it is |
|---|---|
| `.claude-plugin/marketplace.json` | A Claude Code plugin marketplace named `vedha360` |
| `plugins/vedha360/` | The `vedha360` Claude plugin: the MCP connector plus three skills |
| `gemini-extension.json`, `GEMINI.md` | A Gemini CLI extension with the same connector and its usage rules |

No API key is needed. Anonymous use allows 10 requests a minute and 200 a day per IP address.
For higher limits, request a free key from support@vedha360.com
([details](https://vedha360.com/developers#key)).

## Claude Code

```bash
claude plugin marketplace add vedhaitsolutions/vedha360-ai-plugins
claude plugin install vedha360@vedha360
```

Inside a session you can use `/plugin marketplace add vedhaitsolutions/vedha360-ai-plugins` and then
`/plugin install vedha360@vedha360`.

The plugin adds the `vedha360` MCP server and these skills:

| Skill | Use it for |
|---|---|
| `vedha360:gita-study-companion` | Reading and reflecting on verses of the Bhagavad Gītā and other works, quoted with references |
| `vedha360:panchang-day-planner` | Tithi, nakṣatra, sunrise and festivals for a day or week at a place |
| `vedha360:yatra-planner` | Planning a pilgrimage: temple towns, yātrā routes, best time to visit |

To use only the connector, without the plugin:

```bash
claude mcp add --transport http vedha360 https://mcp.vedha360.com/mcp
```

With an API key: `claude mcp add --transport http vedha360 https://mcp.vedha360.com/mcp --header "X-API-Key: v360_…"`.

## Claude (claude.ai, desktop and mobile)

Open **Settings → Connectors → Add custom connector**, name it `Vedha360`, enter
`https://mcp.vedha360.com/mcp` and leave authentication empty.

## Gemini CLI

```bash
gemini extensions install https://github.com/vedhaitsolutions/vedha360-ai-plugins
```

The extension adds the `vedha360` MCP server (Streamable HTTP, `httpUrl`) and loads `GEMINI.md`,
which tells Gemini how to quote and attribute results. To add the server by hand instead, put this
in `~/.gemini/settings.json`:

```json
{ "mcpServers": { "vedha360": { "httpUrl": "https://mcp.vedha360.com/mcp" } } }
```

## ChatGPT and other MCP clients

Any client that supports remote Streamable HTTP MCP servers can use
`https://mcp.vedha360.com/mcp` with no authentication. Set-up steps for ChatGPT and others are on
[vedha360.com/developers/mcp](https://vedha360.com/developers/mcp).

## What the skills do

Every skill uses only what the tools return. It never writes a verse, a tithi or a festival date
from memory. Verses are cited by reference (for example **BG 2.47**) together with the result's
attribution and source link, as the licences require. The skills stay respectful and neutral
between traditions and schools. A verse beyond a work's free preview comes back without text; the
skills give its reference only and do not reconstruct it.

## Licences and terms

- The files in this repository are licensed under the [MIT License](LICENSE).
- The Vedha360 name and logo are not covered by the MIT License.
- Content served by the Vedha360 connector is not part of this repository. It is governed by the
  [Vedha360 Terms](https://vedha360.com/terms) and by the licence in each result's `attribution`.
  Each Sanskrit text carries the licence its attribution names: for example, public domain for
  texts taken from public-domain printed editions, and CC BY-SA 4.0 (share-alike) for texts from
  Wikisource. Translations, stories and guides are
  © Vedha360 (display with attribution; no bulk copying).
- Privacy: [vedha360.com/privacy#ai-connector](https://vedha360.com/privacy#ai-connector).

## Support

Email support@vedha360.com, or see [vedha360.com/contact](https://vedha360.com/contact#developers).
Never include your API key in an email or issue.
