# Quiero Licitar for ChatGPT and Claude

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-drnicom-quiero-licitar-conector-2e59e414/badge.svg)](https://www.tensorblock.co/mcp/servers/github-drnicom-quiero-licitar-conector-2e59e414)

Official connector for [Quiero Licitar](https://quierolicitar.com), a search engine for public tenders in Spain. Ask your assistant and it queries the platform live.

> Find software tenders in Andalusia under €100,000 and prepare the solvency requirements.

## Tools

| Tool | What it does |
|---|---|
| `search_tenders` | Search open tenders by text, sector, region, budget and deadline |
| `get_tender` | Read a tender: budget, deadlines, award criteria, lots and documents |
| `get_solvency_requirements` | Get solvency, classification and guarantee requirements for 1 to 10 tenders |
| `get_matching_tenders` | List the tenders that best match your company profile |
| `analyze_tender_documents` | Ask LicIA, Quiero Licitar's AI, to read the tender documents |

Every tender comes with its link and official source. Anything produced by AI is labelled. Content is in Spanish.

## Requirements

A Quiero Licitar account that includes the connector. See [quierolicitar.com/conectar](https://quierolicitar.com/conectar) (Spanish).

## Install

Server URL: `https://quierolicitar.com/mcp`. It uses OAuth: sign in with your account and approve access.

Claude Code:

```
/plugin marketplace add DrNicoM/quiero-licitar-conector
/plugin install quiero-licitar@quiero-licitar
```

Codex:

```
codex mcp add quiero-licitar --url https://quierolicitar.com/mcp
codex mcp login quiero-licitar
```

## Privacy and limits

300 calls every 24 hours, of which 100 can be searches, and up to 40 new document analyses within your quota. The connector never receives your conversation and search text is not saved to your account: it only stays in technical logs for a few days. It cannot submit bids or change your account. [Privacy policy](https://quierolicitar.com/privacidad) and [support](https://quierolicitar.com/contacto).

## License

The files in this repository are [MIT](LICENSE) licensed. The service and its data are governed by [Quiero Licitar's terms](https://quierolicitar.com/condiciones).
