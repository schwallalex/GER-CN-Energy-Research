# Stage 2 – EU CRM 2023 report: what Annex 6 and Annex 7 contain (2026-11-20)

Source: Study on the Critical Raw Materials for the EU 2023, Final Report (160 pp.). Annex 6 = pp. 67–80 (use shares by NACE 2-digit sector with sector value added); Annex 7 = pp. 81–108 (global extraction and processing shares by country).

## Annex 6 (end-use shares): coverage for the 10 project materials
- Present: cobalt, manganese, magnesium, silicon metal, gallium, rare earths (neodymium, praseodymium, terbium, samarium, dysprosium-group items, etc.).
- Absent: lithium, nickel, natural graphite, germanium (no use-share table; only their SR/EI scores in Table 15 and global shares in Annex 7).
- 338 rows parsed with pdfplumber tables; share sums checked (about 100 % per material; deviations of up to +/-3 points from rounding in the report; indium 90, magnesium 113 because the report lists "Construction" twice; treat as report quirks).
- Parse fix: five manganese rows had NACE labels shifted by a page break; NACE was re-derived from the VA value printed in the same row (sector VA values are unique), which gives a sensible assignment (e.g. motor vehicles to C29, other transport to C30).
- Sector VA (EU, EUR m): C20 132,361; C22 86,487; C23 64,990; C24 64,561; C25 163,568; C26 77,000; C27 89,422; C28 204,200; C29 194,448; C30 55,777; C32 45,912.

## Annex 7: China's global share (%), 2023 report
| Material | Extraction | Processing |
|---|---|---|
| Cobalt | n/a in parse | 59.6 |
| Lithium | n/a in parse | 56.2 |
| Nickel | 4.4 | 33.4 |
| Manganese | 8.9 | 58.2 |
| Natural graphite | 66.7 | no processing stage listed |
| Neodymium / praseodymium | 68.3 | 84.9 |
| Terbium | 84.4 | 100 |
| Dysprosium | n/a | 100 |
| Gallium | n/a | 93.8 |
| Germanium | n/a | 89.6 |
| Silicon metal | n/a | 76.4 |
| Magnesium | n/a | 90.6 |
Extraction values shown as n/a were not matched by the parser (country listed under a different top-3 or wrapped label); check before use.

## Consequence for notebook 09
- Industry exposure from Annex 6 for cobalt, manganese, magnesium, silicon metal, gallium, rare earths.
- For lithium, nickel, graphite, germanium: use the known end-use route (batteries: C27; EV: C29; solar: C26/C27) only from a second source, or report them in the refining lens (Annex 7) and the import table only, without an industry weight. Decision: do not invent shares.
- Refining lens: Annex 7 processing shares (China) next to the German import China share from notebook 08; the contrast (low direct share vs high global processing share) is the main finding for lithium, cobalt, nickel, silicon.

Files in sandbox (not yet in repo): annex6_clean.csv, annex7_china_shares_selected.csv.
