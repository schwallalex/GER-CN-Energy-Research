# Stage 3, notebook 11: German imports of battery inputs from China (run 2026-11-21, re-run with corrected copper foil code)

Source: UN Comtrade API v1, Germany reporter, imports by origin, 2018–2025, USD. Files: `data/clean/stage3_battery_inputs_imports.csv` and `_before_after.csv`; figure `figures/fig_stage3_battery_inputs_china.png` (cells black, notebook 08 products dashed). Check: partner values add up to World (largest gap 0.0 %, 64 code-years). Cache files are `comtrade_DE_import_battery_inputs_v2_{year}.csv`.

## Code list (confirmed against printed HS descriptions)
- Copper foil: first run used 741021 (backed foil, wrong). Replaced by 741011 ("foil, not backed, not exceeding 0.15 mm, of refined copper"). Results below use 741011. The other codes were unchanged and their numbers did not change on the re-run.
- 292090 is all "other esters" (carbonates fall here, but so do many other esters). 282690 and 283329 are mixed groups.

## Results (mean 2019–2021 vs mean 2023–2025; 2018 and 2022 left out)
| Product | China share before → after | China imports, USD m/yr before → after |
|---|---|---|
| Li-ion cells (850760) | 34.7 % → 57.4 % (+22.7 pp) | 2,259 → 15,396 |
| Battery parts (850790) | 17.8 → 22.3 (+4.5) | 124 → 296 (peak 689 in 2022, 138 in 2024) |
| Complex fluorides (282690) | 32.2 → 48.9 (+16.7) | 1.5 → 2.8 (world total only about 5–6) |
| Cobalt/manganese sulphates (283329) | 19.0 → 24.9 (+5.9) | 10.9 → 16.8 |
| Copper foil, unbacked (741011) | 4.7 → 8.5 (+3.8) | 1.7 → 3.2 (world total 30–46) |
| Aluminium foil (7607) | 13.7 → 12.2 (−1.5) | 82 → 93 |
| Cyclic carbonates/esters (292090) | 13.6 → 13.8 (+0.2) | 8.0 → 7.5 |
| Graphite, artificial (from nb 08) | 13.3 → 24.2 (+10.9) | 12.6 → 35.0; 2022 peak 36.3 %, 2025 17.4 % |
| Cobalt (nb 08) | 7.5 → 7.4 | 8.0 → 6.6 |
| Manganese metal (nb 08) | 47.4 → 46.3 | 47 → 53 |
| Lithium carbonate, nickel sulphate (nb 08) | about 0 | about 0 |

Copper foil by year (China share %): 1.2, 2.9, 3.8, 7.3, 3.6, 7.2, 14.3, 3.9 (2018 to 2025). China imports USD m: 0.4, 0.8, 1.3, 3.0, 1.3, 2.4, 5.5, 1.8. Volatile and tiny; no trend.

## Reading (hypotheses, not proven)
- Strongest signal is cells: China's value share of German Li-ion imports rose from about 31 % (2021) to 64.8 % (2025); imports from China from 3.3 bn (2021) to 18.7 bn USD (2025). Cross-check: Comtrade value share 50.0 % in 2023 against 49.7 % by weight in the Naumann Foundation analysis; 64.8 % in 2025 against 66.5 %. Includes storage systems. Arnstadt (8 GWh in operation) is small against this flow.
- Inputs: no clear shift upstream in these codes. Only artificial graphite (but back to 17 % in 2025), complex fluorides (tiny values) and Co/Mn sulphates (modest) rise; copper foil is tiny and volatile; aluminium foil, esters, cobalt, manganese are flat; lithium and nickel sulphate are near zero.
- Battery parts peak in 2022–2023 and fall after. Timing coincides with module assembly in Arnstadt (from Q3 2021); no source links the two. Unexplained.
- Limits: national totals, mixed HS codes, value not weight (prices fell after 2022), cathode active material and separators not covered (no clean code).

## Open
- Add weight (netWgt) for cells, graphite and battery parts.
- Decide whether the figure goes into the brief (add a label for the dashed line: CATL Arnstadt cells from Dec 2022).
- Log notebook 11 and the Comtrade pull (S018) in the source log and changelog.
