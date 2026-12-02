# JurisNet plugin for Claude

Research Latin American law from official sources inside Claude Code and Cowork. The plugin connects Claude to JurisNet (legislation, court decisions and regulations from Argentina, Brazil, Chile and Mexico) and adds four research skills that teach Claude how to get reliable answers from it.

| Skill | Use it for | Example request |
|---|---|---|
| `find-norm` | Getting a specific law or decree by its number | "Find Ley 24.240 and show me article 4" |
| `track-amendments` | Which norms amended an Argentine law, including recent ones; the reforms of a Mexican federal law; what amends, repeals or regulates a Brazilian federal norm | "Qué leyes modificaron la Ley de Contrato de Trabajo?" |
| `case-law-research` | Court decisions on a topic, with citations and official links | "STJ case law on damages for flight delays since 2023" |
| `coverage-map` | Which sources, courts and dates the account can search | "What sources do you have for Brazil?" |

Skills load on their own when a request matches; there is nothing to invoke by hand.

## Requirements

- A JurisNet account with at least one country. Plans: https://www.jurisnet.ai/en/mcp
- Claude Code or Cowork with plugin support.

## Install

### Claude Code

```bash
claude plugin install jurisnet --marketplace jurisnet-org/jurisnet-plugin
```

Inside a Claude Code session, the same works as `/plugin install jurisnet --marketplace jurisnet-org/jurisnet-plugin`. To try a local copy without installing, start Claude with `claude --plugin-dir /path/to/jurisnet-plugin`.

On first use, run `/mcp`, select `jurisnet` and sign in with your JurisNet account. Claude opens the sign-in page in your browser; no API key is needed.

### Cowork

Install the plugin from your organization's plugin catalog, or package this folder as a `.plugin` file and open it in Cowork:

```bash
cd /path/to/jurisnet-plugin && zip -r ../jurisnet.plugin . -x ".git/*"
```

Connect the `jurisnet` server when Cowork asks, and sign in with your JurisNet account.

### Already using the JurisNet connector?

If JurisNet is already connected in Claude (for example from the connector directory), you can keep that connection: the skills work with either. Avoid enabling both at once, or Claude sees every tool twice.

## Connect with an API key (for builders)

For agents, scripts and CI, where there is no browser to sign in, connect with an API key instead of signing in. Create a key in your JurisNet dashboard (https://www.jurisnet.ai/dashboard) and keep it out of source control.

Replace the plugin's `.mcp.json` with:

```json
{
  "mcpServers": {
    "jurisnet": {
      "type": "http",
      "url": "https://mcp.jurisnet.ai/public/mcp",
      "headers": {
        "X-API-Key": "${JURISNET_API_KEY}"
      }
    }
  }
}
```

and export the key before starting Claude:

```bash
export JURISNET_API_KEY="your-key"
```

Or add the server directly, without the plugin:

```bash
claude mcp add --transport http jurisnet https://mcp.jurisnet.ai/public/mcp --header "X-API-Key: $JURISNET_API_KEY"
```

The MCP server also accepts `Authorization: Bearer <key>`. A REST API with the same data is described at https://www.jurisnet.ai/en/docs.

## Tools

The server exposes five tools. Four only read. `report_feedback` sends a report to the JurisNet team and is marked as a write tool.

| Tool | What it does |
|---|---|
| `list_sources` | Countries and sources on your account, with document counts and last update |
| `search` | Keyword search with country, source, type and date filters; exact number filter for Argentine national norms |
| `get_document` | A document's text, citation, official link and licence notice |
| `get_relations` | Norms that amend, or are amended by, an Argentine national norm; the reforms of a Mexican federal law, each with its date, the articles it touched and the decree that published it; for a Brazilian federal norm, the norms that amend, repeal or regulate it and the provisions they touch |
| `report_feedback` | Report a wrong or missing result to the JurisNet team |

## Good results, in short

The skills apply these rules; they also help when calling the tools directly:

- Call `list_sources` first and always pass `country`.
- Search with 2 to 4 words in the documents' language: Spanish for Argentina, Chile and Mexico; Portuguese for Brazil.
- Look up a norm by its number with filters, never with the number alone: `tipo_norma` and `numero_norma` for Argentina; `type="legislation"` and the legislation `source` elsewhere.
- Parliamentary bills appear as legislation. A bill is never law.
- Amendment data can miss very recent amendments: check with a dated search.
- Say a norm is in force only when the document's `in_force` is `true`, and always give the official link.
- When a document carries a licence notice (`attribution`), show it.

## Limits

JurisNet returns official documents and their metadata; it does not give legal advice. Check every answer against the official source before relying on it.

## Licence

The plugin files are released under the MIT licence (see `LICENSE`). Documents returned by JurisNet keep their sources' terms, shown in each document's `attribution` when the source requires credit.
