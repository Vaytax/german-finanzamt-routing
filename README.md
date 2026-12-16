# Which German tax office (Finanzamt) handles a foreign company's VAT?

Germany assigns every foreign company to one tax office for VAT, based on the country where the company is established. This dataset lists that office for each country, with the legal basis for every row.

**Examples**

| Company from | Tax office |
|---|---|
| United Kingdom | Finanzamt Hannover-Nord |
| United States | Finanzamt Bonn-Innenstadt |
| China, Hong Kong | Finanzamt Berlin International |
| Switzerland | Finanzamt Konstanz |
| Netherlands | Finanzamt Kleve |
| Poland | One of four offices, by the first letter of the name |
| Any country not listed | Finanzamt Berlin International |

## Files

- `finanzamt-routing.csv`
- `finanzamt-routing.json` (same rows, plus source and check date)

| Column | Meaning |
|---|---|
| `country_code` | ISO 3166-1 code; `*` is the rule for all other countries |
| `country` | Country where the company is established |
| `condition` | Extra condition, used only for Poland |
| `finanzamt` | Tax office in charge |
| `federal_state` | German state the office belongs to |
| `legal_basis` | Paragraph of the regulation |
| `note` | Anything that differs from the plain rule |

## Good to know

- **Poland:** a Polish company that uses a One-Stop-Shop (OSS) procedure goes to Finanzamt Cottbus, whatever its name.
- **Hungary:** the regulation still says "Zentralfinanzamt Nürnberg". The office has been called Finanzamt Nürnberg since 1 January 2026.
- **Overseas and self-governing territories** of a listed state follow that state (§ 1 Abs. 1 Satz 2 UStZustV).
- **Not covered:** companies established in Germany, and VAT refund applications (Vorsteuervergütung), which follow other rules.
- **No bank details here, on purpose.** They change, and copies go out of date. Take them from the letter your tax office sent you.

## Source

§ 1 of the German regulation on VAT jurisdiction ([Umsatzsteuerzuständigkeitsverordnung, UStZustV](https://www.gesetze-im-internet.de/ustzustv/__1.html)), checked on 16 December 2026. Found a mistake? Please open an issue.

## Licence and credit

[CC BY 4.0](LICENSE). Use it freely and credit "Vaytax" with a link to <https://vaytax.com/finanzamt-lookup>, where you can also look up an office by country.

Compiled by [Vaytax](https://vaytax.com), a German VAT compliance service in English, run by a licensed German tax advisor. General information, not tax advice.
