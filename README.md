# Used SMT machine import rules by country — quick-reference table

A plain-text, machine-readable summary of the import gates that decide whether a used SMT machine (mounter, reflow oven, printer, AOI, full line) may enter a destination country: age limits, who may import, and the conformity file customs reads.

Maintained by [FindSMT](https://www.findsmt.com) (overseas trading brand of Shenzhen Jiajunda Electronics Co., Ltd., Shenzhen, founded 2014). This is the raw data behind the guide **"Used SMT machine import rules by country: age limits, permits and documents"** — read the full explanations and sources there:

https://www.findsmt.com/guides/cost-decisions/used-smt-machine-import-rules-by-country/

## Data files

| File | What it contains |
|---|---|
| [`data/import-rules-by-country.csv`](data/import-rules-by-country.csv) | 7 rows: destination, age limit (manufacture year), permission / who may import, conformity file, link to the detailed guide |
| [`data/five-document-chain.csv`](data/five-document-chain.csv) | The five documents that must carry the same serial number and manufacture year |

## The rules at a glance

| Destination | Age limit (manufacture year) | Permission / who may import | Conformity file |
|---|---|---|---|
| **Vietnam** | Up to 10 years; up to 20 years for semiconductor-sector equipment at ≥85% remaining efficiency (Circular 30/2025/TT-BKHCN, from 4 January 2026) | Standard importer; landed, tax-inclusive pricing expected | 220V/50Hz match; condition or efficiency evidence for the ≥85% band |
| **India** | No blanket age cap; over 10 years needs prior DGFT permission, obtained before shipment | Consignee holds an IEC; DGFT permission is pre-shipment and cannot be retrofitted | Chartered Engineer Certificate: manufacture year stated, remaining economic life ≥5 years |
| **Indonesia** | Hard cap: 10 years — older machines are banned, not restricted | Trading companies restricted from importing used equipment; producers importing for own use sit in a separate lane | 220V/50Hz; CE marking or an IEC 60204-1 report |
| **European Union** | No age exemption — first entry is treated as a new machine in law | Importer verifies conformity before placing the machine on the market | Machinery Directive 2006/42/EC: technical documentation, signed DoC, CE marking |
| **Thailand, Malaysia, Philippines** | Age proof requested; duty by HS code | Importer of record | Age and condition certificate |
| **Latin America** | Age proof; valuation scrutiny common | Importer of record | Invoice discipline; CIF valuation |
| **Middle East / Africa** | Duty by HS code | Importer of record | Pro-forma invoice; inspection certificate |

Per-country detail pages:

- Vietnam: https://www.findsmt.com/guides/cost-decisions/used-smt-machine-import-vietnam-rules-2026/
- India: https://www.findsmt.com/guides/cost-decisions/used-smt-machine-import-india-dgft-cec/
- Indonesia: https://www.findsmt.com/guides/cost-decisions/used-smt-machine-import-indonesia-ban-rules/
- European Union: https://www.findsmt.com/guides/cost-decisions/used-smt-machine-eu-import-ce-machinery-directive/
- Duty comparison: https://www.findsmt.com/guides/cost-decisions/used-smt-machine-customs-duty-by-country-comparison/

## Three points that change the answer

1. **Age is counted from manufacture, not first use.** All three Asian rules above start the clock at the manufacture year on the nameplate. A machine that sat in a warehouse for three years is older than its operating hours suggest — and the nameplate is the first thing to verify. If the year is unreadable, age becomes unprovable and the shipment stops.
2. **Indonesia has no exception path.** No permit route and no efficiency band: over the line means no entry.
3. **India's permission cannot be retrofitted.** DGFT permission above 10 years is pre-shipment; goods arriving without it face rejection or re-export. Vietnam's 20-year band is sector-specific (semiconductor-sector equipment at ≥85% remaining efficiency); general electronics production reads against the 10-year baseline.

## The five-document chain

Customs holds on used SMT shipments almost always trace to one thing: identity mismatch. Five documents must carry the same serial number and the same manufacture year, character for character.

| # | Document | What must match |
|---|---|---|
| 1 | Nameplate (photographed) | Source of truth — read it physically, photograph it |
| 2 | Commercial invoice | Full serial, model, manufacture year |
| 3 | Packing list | Serial per crate, crate weights |
| 4 | Bill of lading | Container and crate references consistent with the packing list |
| 5 | Condition / age certificates | CEC for India, efficiency evidence for Vietnam's semiconductor scope, IEC 60204-1 for Indonesia, DoC for the EU |

Enter the serial by hand into each document (no copy-paste chains), then print the set and cross-read all five in one sitting before the container is sealed.

## Order of checks before you quote

1. **Year first.** Read the manufacture year from the nameplate photograph before any price discussion — it decides which destinations are open at all.
2. **Match the destination's gate.** An age cap or ban, a permission route, or a conformity regime.
3. **Agree who does the conformity work.**
4. **Quote landed, not FOB.** Freight, duty and VAT, destination services, insurance and conformity work sit on top of the machine price.

## Disclaimer

Rules and rates change. Treat this table as orientation, confirm the current rule with your forwarder or customs broker before quoting a landed price, and follow the detail page for the destination you are shipping to. Nothing here is legal or customs advice.

## Cite this

```
FindSMT. "Used SMT machine import rules by country — quick-reference table" (GitHub).
https://www.findsmt.com/guides/cost-decisions/used-smt-machine-import-rules-by-country/
```

## License

Data and text in this repository: CC BY 4.0 — reuse with attribution to FindSMT (https://www.findsmt.com). See `LICENSE`.
