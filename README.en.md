# Leilão Veicular

### Leilão Veicular for Claude, ChatGPT and AI agents

Checks whether a vehicle has been auctioned from the plate or chassis, with auctioneer, consignor, date, lot, classification, and risk analysis. Platform-hosted, no credentials, pay per query with prepaid credit.

- 📊 **1 tool**
- 🔒 **Read-only**
- 💬 **Works with any MCP client**: Claude Desktop, Cursor, VS Code, Cline, Continue
- 🔑 **Magic-link login (no password)**

[Versão em português](README.md) · [Full docs (PT-BR)](docs/) · [Agent skill](skills/)

---

## One-click install

### Claude (Web and Desktop)

Anthropic unified MCP installation at `claude.ai/customize/connectors`. **The same link works for Claude Web and Claude Desktop** (just be logged in):

[➕ Open in Claude and connect](https://claude.ai/new?modal=add-custom-connector#settings/customize-connectors)

**Manual** (if the deeplink does not open): [claude.ai/customize/connectors](https://claude.ai/customize/connectors?surface=cowork) → **+** → **Add custom connector** → paste **Name** `Leilão Veicular` and **URL** `https://api.mcp.ai/p_veiculo_leilao`.

### Cursor

[➕ Install Leilão Veicular in Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=veiculo_leilao&config=eyJ1cmwiOiJodHRwczovL2FwaS5tY3AuYWkvcF92ZWljdWxvX2xlaWxhbyJ9)

### VS Code (Copilot Chat)

[➕ Install Leilão Veicular in VS Code](vscode:mcp/install?name=veiculo_leilao&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.mcp.ai%2Fp_veiculo_leilao%22%7D)

### ChatGPT, Manus, OpenClaw and 40+ other clients

Works with any MCP client that speaks **MCP over HTTP**. The server URL is always:

```
https://api.mcp.ai/p_veiculo_leilao
```

Per-client details: [INSTALL.md](INSTALL.md).

---

## Example prompts

```
Has the vehicle with plate ABC1D23 been auctioned?
Auction history for plate ABC1D23
```

---

## 1 tool available

| Tool | Description |
|---|---|
| `veiculo_leilao_consultar` | Verifica se um veículo já passou por leilão a partir da placa ou do chassi, com leiloeiro, comitente, data, lote, classificação e análise de risco. |

Details for each tool: [docs/ferramentas.md](docs/ferramentas.md) (PT-BR)

---

## Pricing

Prepaid credit wallet, pay per use. See [docs/precos.md](docs/precos.md) (PT-BR).

---

## Privacy & data protection

- **Read-only**, no tool changes data at the source.
- **Sub-processors**: the LLM host you choose (Claude, ChatGPT, Cursor, your own agent). Full list in [docs/privacidade-lgpd.md](docs/privacidade-lgpd.md).
- Data returned by the tools is sent to **the LLM host you choose**, a sub-processor outside our control. We recommend plans with training opt-out.

---

## FAQ

**Is the server open source?**
The server is proprietary (hosted). This repository is the public wrapper with manifests, docs and skills, all MIT.

**Can I use it with my own agent (not Claude/Cursor)?**
Yes, any client that speaks MCP over HTTP. URL: `https://api.mcp.ai/p_veiculo_leilao`.


---

## Support

- 📧 [veiculo_leilao@mcp.ai](mailto:veiculo_leilao@mcp.ai)
- 🐛 [GitHub Issues](https://github.com/mcp-dir/veiculo_leilao-mcp/issues)
- 📄 [docs/](docs/)

---

## License

MIT — see [LICENSE](LICENSE). The MCP server at `api.mcp.ai/p_veiculo_leilao` is proprietary (hosted); this repo (manifests, docs, skills) is MIT.
