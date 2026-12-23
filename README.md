# DrugsAPI MCP server

Drug data for AI assistants and agents. The DrugsAPI MCP server lets Claude and other MCP clients look up medicines, read their prescribing information, resolve pack barcodes and check drug-drug interactions, using data from medicine regulators.

It is a hosted, remote MCP server: there is nothing to install. Add one URL to your assistant and sign in with your DrugsAPI account.

```
https://mcp.drugsapi.com/mcp
```

Full documentation: **[drugsapi.com/mcp](https://drugsapi.com/mcp?utm_source=github&utm_medium=repo&utm_campaign=seo2026&utm_content=mcp-server)**

## What you need

A DrugsAPI account with a [plan](https://drugsapi.com/pricing?utm_source=github&utm_medium=repo&utm_campaign=seo2026&utm_content=mcp-server). Tool calls spend MCP credits included in your plan, separate from the requests of the REST API. The current allowances are on the [pricing page](https://drugsapi.com/pricing?utm_source=github&utm_medium=repo&utm_campaign=seo2026&utm_content=mcp-server).

## Connect

### Claude (web, desktop and mobile)

Open **Settings**, then **Connectors**, and add a custom connector with the server URL. Claude opens a DrugsAPI sign-in page; approve the connection and the tools are ready.

### Claude Code

```bash
claude mcp add --transport http drugsapi https://mcp.drugsapi.com/mcp
```

Then run `/mcp` in Claude Code and sign in with your DrugsAPI account.

### Other clients

Any client that supports remote MCP servers over HTTP can connect with the URL alone and sign in. Clients that support custom headers can send your API key instead of signing in:

```json
{
  "mcpServers": {
    "drugsapi": {
      "type": "http",
      "url": "https://mcp.drugsapi.com/mcp",
      "headers": { "X-Api-Key": "YOUR_API_KEY" }
    }
  }
}
```

Your API key is in your [account](https://drugsapi.com/account). Keep it out of shared or committed config files. The same file is in [`examples/api-key.json`](examples/api-key.json).

You can approve or revoke connected assistants at any time from [Connected apps](https://drugsapi.com/account/connected-apps) in your account.

## Tools

All tools are read-only.

| Tool | What it does |
| --- | --- |
| `search_drugs` | Find medicines by brand, ingredient, ATC code or market, with every market authorization of each formula. |
| `search_products` | List market authorizations by brand or holder, country, status or application type. |
| `get_product` | Full detail of one authorization: identifiers, ingredients and strengths, ATC codes, legal status, approvals and packages. |
| `get_product_label` | Prescribing information (US label or European SmPC), section by section. |
| `lookup_barcode` | Resolve an NDC, GTIN, EAN, UPC or national pack code to its package and product. |
| `search_substances` | Find active substances by name, synonym, ATC code, UNII, CAS, RxCUI or ChEMBL id. |
| `check_interactions` | Screen 2 to 25 drugs for drug-drug interactions, most severe first. |
| `get_interaction` | Mechanism, evidence and sources for one interaction found by `check_interactions`. |
| `get_credit_balance` | Your MCP credits for the month: used, remaining and when they reset. Free to call. |

Which kinds of data are available in each market is listed on the [coverage page](https://drugsapi.com/coverage?utm_source=github&utm_medium=repo&utm_campaign=seo2026&utm_content=mcp-server).

## What you can ask

- "Which brands of atorvastatin are authorized in Spain, and who holds them?"
- "I scanned 58151-155-77 on a bottle. What is it?"
- "Check warfarin, amiodarone and aspirin for interactions, and explain the most severe one."
- "What are the contraindications on the US label for Lipitor?"

The assistant chains the tools itself: it finds the medicine, then reads its label or passes its ids to the interaction check. Errors such as used-up credits come back as messages the assistant can explain, with the request id to quote to support.

## Built for decision support

The data comes from medicine regulators and is meant to support clinical and pharmacy software, not to replace a pharmacist or prescriber. Finding no documented interaction does not mean a combination is safe. Read the [data disclaimer](https://drugsapi.com/legal/disclaimer?utm_source=github&utm_medium=repo&utm_campaign=seo2026&utm_content=mcp-server).

## Privacy

We record which tool was called, when, whether it succeeded and the credits it used. We do not store the arguments of your tool calls, such as the medicine names you look up, or your conversation with the assistant. Do not include patient names or other personal health information in your questions. Details in the [privacy policy](https://drugsapi.com/legal/privacy?utm_source=github&utm_medium=repo&utm_campaign=seo2026&utm_content=mcp-server).

## REST API

The same data is available as a REST API. See the [API reference](https://drugsapi.com/reference?utm_source=github&utm_medium=repo&utm_campaign=seo2026&utm_content=mcp-server). For working code in curl, Python and JavaScript, see [drugsapi-examples](https://github.com/drugsapi/drugsapi-examples).

## Support

- Help with the MCP server: support@drugsapi.com
- Security vulnerabilities: security@drugsapi.com

This repository holds the documentation and client configuration for the hosted server. For help with your account or the service, write to support.

## License

The documentation and configuration examples in this repository are released under the [MIT License](LICENSE). The license covers this repository only. Use of the hosted server and its data is governed by the DrugsAPI [Terms of Service](https://drugsapi.com/legal/terms?utm_source=github&utm_medium=repo&utm_campaign=seo2026&utm_content=mcp-server).
