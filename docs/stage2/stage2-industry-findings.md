# Stage 2 – Notebook 09 results (run by Alex, 2026-11-20)

Exposure score per NACE sector = sum over 6 materials of (share of the material's use in the sector) x (China concentration). Three lenses: direct (German-reported China share 2025), mirror lower bound, China's share of global refining (Annex 7). Sector scores are sums, so they can exceed 100.

| Sector | Direct | Mirror | Refining | Rank (D / M / R) |
|---|---|---|---|---|
| C25 Fabricated metal products | 131.6 | 85.8 | 174.3 | 1 / 1 / 1 |
| C29 Motor vehicles | 40.6 | 21.2 | 50.4 | 2 / 2 / 4 |
| C26 Electronics, optical (incl. solar cells) | 24.6 | 6.4 | 77.6 | 3 / 3 / 2 |
| C24 Basic metals | 17.7 | 5.9 | 50.1 | 4 / 4 / 5 |
| C27 Electrical equipment (incl. batteries) | 13.0 | 5.5 | 30.4 | 5 / 5 / 6 |
| C28 Machinery | 4.0 | 0.0 | 4.7 | 8 / 9 / 8 |
Spearman rank correlation between lenses: 0.72 to 0.88 (ranking broadly stable).

## What drives the scores (direct lens)
- C25: rare-earth magnets (74 of 132). Intermediate use, not an end industry.
- C29: magnesium "Transportation (automotive)" (34.5 of 40.6). Magnesium China share is a range, 42 % (mirror) to 72 % (German-reported).
- C26: gallium "Integrated circuits" (21.9 of 24.6). Gallium code is a mixed group (7 % to 31 %); indicator only.
- C27: gallium lighting (7.8 of 13.0); battery uses are small (cobalt 3 %) because Annex 6 describes EU manufacturing.

## Material view (2025; direct / mirror / China refining share)
lithium 0.3 / 0.1 / 56.2; cobalt 10.6 / 2.0 / 59.6; nickel 0.1 / 0.0 / 33.4; manganese 50.3 / 0.1 / 58.2; graphite (artificial) 17.4 / 12.0 / n/a; rare earths (magnets) 85.4 / 80.1 / 89.9; gallium 31.3 / 7.2 / 93.8; germanium 27.3 / 22.6 / 89.6; silicon metal 0.5 / 0.1 / 76.4; magnesium 71.8 / 42.0 / 90.6.

## Reading for the brief (hypotheses, not proven)
- Direct German trade data show high Chinese dependence only for magnets and magnesium (and manganese metal with a data warning). For lithium, nickel, cobalt, silicon metal, gallium and germanium the direct share is low or mid, but China refines 33 to 94 % of the world supply.
- The NACE route links magnesium to automotive and gallium to electronics. It cannot show battery or EV exposure well; Stage 1 (cells 65 % China by origin) covers batteries directly.
- Limits: EU-level use shares, uses assigned to the direct-using sector (magnets sit in C25), no volumes or cost shares, Annex 7 refining data are older than the 2025 import data.

Outputs: fig_stage2_direct_vs_refining.png, fig_stage2_industry_exposure.png, data/clean/stage2_material_view.csv, stage2_industry_exposure.csv.
