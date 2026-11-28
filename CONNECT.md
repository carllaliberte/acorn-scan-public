# Connect ACORN GLOBAL / Connecter ACORN GLOBAL

Public remote MCP · Streamable HTTP · no API key required for public discovery.

**Endpoint:** `https://acornglobal.ai/_api/mcp`

## VS Code / GitHub Copilot

1. Open Chat: Open Customizations → MCP Servers → Add Server, or run MCP: Add Server from the Command Palette.
2. Choose HTTP, enter the endpoint above, name the server `acorn-global`.
3. Choose your personal configuration destination. Review the server and tool trust prompts before approving.

Official documentation: https://code.visualstudio.com/docs/agent-customization/mcp-servers

FR : ouvrez les personnalisations du chat, ajoutez un serveur MCP HTTP, saisissez l'adresse ci-dessus et le nom `acorn-global`. Choisissez votre configuration personnelle et examinez les permissions. Les menus peuvent varier selon la version.

### Manual configuration / Configuration manuelle

[Download or inspect the example mcp.json](examples/vscode/mcp.json). Merge the `acorn-global` server entry into your existing VS Code MCP configuration; do not overwrite other servers. Review trust prompts. This example contains no credentials and has not been installed in a real VS Code client during this operation.

## Additional clients / Autres clients

- **Cursor:** merge [mcp.json](examples/cursor/mcp.json) into your MCP configuration; review tool approvals. [Official docs](https://cursor.com/docs/mcp).
- **Codex CLI:** `codex mcp add acorn-global --url https://acornglobal.ai/_api/mcp`. Check with `codex mcp list`; alternatively merge the [TOML example](examples/codex/config.toml). [Official docs](https://developers.openai.com/learn/docs-mcp).
- **OpenAI Responses API:** [MCP tool definition](examples/openai/responses-tool.json) limits tools to public catalogue, recommendations and buyer guidance, with approval required. This is a tool definition, not a complete API request. API model calls may incur charges; no calls were initiated. [Official docs](https://developers.openai.com/api/docs/guides/tools-connectors-mcp).

FR : fusionnez uniquement l'entrée ACORN dans la configuration existante, sans écraser les autres serveurs. Les exemples sont documentés, pas installés chez des clients. Aucun secret n'est inclus. Les appels de modèles peuvent être facturés par leur fournisseur.

## Claude Code and Gemini CLI / Claude Code et Gemini CLI

- Claude Code: `claude mcp add --transport http acorn-global https://acornglobal.ai/_api/mcp`. See [configuration example](examples/claude-code/mcp.json) and [official docs](https://code.claude.com/docs/en/mcp).
- Gemini CLI: merge [settings.json example](examples/gemini/settings.json) into existing settings. Uses Streamable HTTP, trust=false and three allowlisted public commercial tools. [Official docs](https://google-gemini.github.io/gemini-cli/docs/tools/mcp-server.html).

FR : ne remplacez pas vos configurations existantes. Examinez les approbations. Aucun appel de modèle facturable ni installation client n'a été effectué pendant cette publication.

## Grok / xAI

- API: merge the [remote MCP tool example](examples/grok/responses-tool.json) into the Responses API tools array. Only three public commerce tools are enabled. xAI does not support require_approval on this interface; no payment or write tools are exposed. Model tokens may incur charges. No API inference was executed.
- Grok web: visit https://grok.com/connectors, select New Connector, then Custom, and enter https://acornglobal.ai/_api/mcp. Review the available public tools before enabling. No account installation has been verified.
- FR : le connecteur ne crée ni commande ni paiement. Aucun secret ACORN requis pour la découverte publique. Le client décide séparément de tout achat.

Official documentation: https://docs.x.ai/developers/tools/remote-mcp and https://docs.x.ai/grok/connectors

## Read-only examples / Exemples en lecture seule

- Find a beginner-friendly AI kit costing at most 5 USD. Explain the actual included materials and language before showing any purchase link.
- Compare available public web services and free scoping routes. Do not create a checkout, payment or order.
- List the public integration options, and clarify their limitations.

The live tools/list endpoint returned 12 tools with readOnlyHint=true and destructiveHint=false during our November 27, 2026 check. These declarations are not an independent security certification. Client installation has not been tested in VS Code in this operation. No credentials or private data should be provided.

## Free browser tools / Outils gratuits

- [ACORN SCAN FR/EN](https://carllaliberte.github.io/acorn-scan-public/)
- [AI FIRST STEP](https://carllaliberte.github.io/acorn-scan-public/ai-first-step.html)
- [WEB RESCUE](https://carllaliberte.github.io/acorn-scan-public/web-rescue.html)
- [Existing public Hugging Face Space](https://huggingface.co/spaces/Carllaliberte/acorn-global-open-intelligence)
- [MCP registry record](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.carllaliberte%2Facorn-global/versions/1.7.0)
- [Glama listing](https://glama.ai/mcp/connectors/io.github.carllaliberte/acorn-global)

## Commercial boundaries / Limites commerciales

The tools expose public information only. Any purchase is the customer's separate decision on the official checkout. A product link is not proof of payment, delivery, or reconciliation. The public Space is not a second CORTEX. No paid inference or private system access is required to browse this guide.
