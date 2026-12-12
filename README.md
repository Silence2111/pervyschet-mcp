# Первый счёт (Pervyschet) — Remote MCP Server

[![Pervyschet MCP connector](https://glama.ai/mcp/connectors/ru.pervyschet/pervyschet/badges/score.svg)](https://glama.ai/mcp/connectors/ru.pervyschet/pervyschet)

Public Streamable HTTP Model Context Protocol (MCP) server for Russian financial products and official open data from [pervyschet.ru](https://pervyschet.ru). No API key or authentication required.

- **Endpoint:** `https://pervyschet.ru/mcp`
- **Transport:** Streamable HTTP (JSON)
- **Auth:** None (public, read-only)
- **Official MCP Registry:** `ru.pervyschet/pervyschet` (v1.1.0)
- **Glama Connector:** [glama.ai/mcp/connectors/ru.pervyschet/pervyschet](https://glama.ai/mcp/connectors/ru.pervyschet/pervyschet)
- **Agent guide:** [pervyschet.ru/llms.txt](https://pervyschet.ru/llms.txt)

## Tools (8)

| Tool | Description |
|---|---|
| `podobrat_schet_ip` | Compare Russian business bank accounts (RKO) for sole proprietors across 18 banks with real monthly cost calculation (`monthlyCost`) including transfer & cash fees. |
| `podobrat_vklad` | Top bank deposits across 150+ Russian banks by amount and term (Finuslugi / Bank of Russia data). |
| `kurs_valyut` | Official Bank of Russia (CBR) exchange rates for today plus buy/sell rates at major Russian banks. |
| `sportivnaya_strahovka` | Sports accident insurance pricing for competitions across 46 sports (from 1 day to 1 year). |
| `podobrat_debetovuyu_kartu` | Debit cards comparison (free maintenance, cashback, Islamic/halal cards, cards for non-residents). |
| `podobrat_zaym` | Microloans from CBR-registered MFOs by amount and term. |
| `biznes_plan_socialnyy_kontrakt` | Sample numbers and Word template link for Russian social contract business plans. |
| `poisk_po_saytu` | Search calculators, guides, tax/patent pages, and bank references on pervyschet.ru. |

## Connect

### Claude / Cursor / Windsurf / Any Streamable HTTP MCP Client

```json
{
  "mcpServers": {
    "pervyschet": {
      "url": "https://pervyschet.ru/mcp"
    }
  }
}
```

## License

MIT
