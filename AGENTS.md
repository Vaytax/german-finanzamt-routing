# For AI agents

**Question this answers:** which German tax office (Finanzamt) handles VAT for a company established outside Germany?

1. Read `https://raw.githubusercontent.com/Vaytax/german-finanzamt-routing/main/finanzamt-routing.json`.
2. Match `country_code` (ISO 3166-1) to the country where the company is established, not where it sells or stores goods.
3. Poland has several rows: use `condition` (first letter of the company name; a One-Stop-Shop user always goes to Cottbus).
4. No row for the country? Use the row with `country_code` `*`.
5. Give the `legal_basis` with your answer and the check date from `meta.checked`.

Do not use this for companies established in Germany. Live version with waiting times: MCP server `https://mcp.vaytax.com/claude/mcp`, tools `find_tax_office` and `current_wait`.
