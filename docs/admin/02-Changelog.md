# Changelog
One entry per work session or iteration. What changed, why, what I'd do differently.

| Date | Stage | Change | Reason | Impact on conclusions |
|------|-------|--------|--------|-----------------------|
| 2026-11-09 | 0 | Created vault structure, thesis v0 | Project start | – |
| 2026-11-20 | 1 | Loaded first real file (DS-059322, 2023, PV modules), ran Stage 1 notebook | First data check | Partner = dispatch country for intra-EU trade (74.5 % via EU countries), so origin-based data is needed; CN = 99 % of extra-EU imports |
| 2026-11-20 | Comtrade origin check done: China 85.8 % vs Eurostat 25.2 % (Rotterdam effect confirmed) |
| 2026-11-20 | Multi-year Comtrade run done. PV-only (2022–25): China 85–88 %, HHI ~7,300–7,700. Series A (2018–25) distorted by LEDs, appendix only | 
- 2026-11-20: Volume check from Eurostat. Value -56 %, volume +12 % (2022→2025), price per kg -61 %. Comtrade weight unusable (coverage 6–14 %).
- 2026-11-20: Batteries (850760) run done. China share 31 % (2018) → 65 % (2025), HHI 1,915 → 4,539. Rising, unlike modules (flat at 86–88 %).
- 2026-11-20: Batteries dispatch vs origin (2023): China 33.2 % vs 50.0 %, gap ~17 points (modules: ~61). Eurostat total 16 % below Comtrade, open.
- 2026-11-20  Stage 2 frozen: question, 10 materials, industries (approved).
- 2026-11-20  Notebooks 08a, 08 run: HS codes chosen; cobalt uses 810520 + 810530 for all years (810510 has no data).
- 2026-11-20  Notebook 08b, 08c run: mirror check. Gaps found for magnesium, cobalt, gallium group, manganese metal; lithium 2023 contradicts. Rule: headline = German-reported share, range where the gap exceeds about 10 points.
- 2026-11-20  EU CRM report 2023 added (Annex 6, Annex 7); annex tables saved to data/raw/.
- 2026-11-20 | 09-Stage2-Industry-Exposure | Created and run. Inputs: data/raw/annex6_clean.csv, annex7_china_shares_selected.csv, data/clean/stage2_material_view.csv. Outputs: data/clean/stage2_material_view.csv, data/clean/stage2_industry_exposure.csv, figures/fig_stage2_direct_vs_refining.png, figures/fig_stage2_industry_exposure.png. C25 labelled "mostly magnets: intermediate use".
- 2026-11-20 | 10-Stage2-FIGARO-Input-Output | Created and run (S017). Fixed column names (rowIi/colIi, found by prefix). Outputs: data/clean/figaro_de_intermediate_2019.csv and _2024.csv (cache), data/clean/stage2_figaro_china_inputs.csv, figures/fig_stage2_figaro_china_input_share.png. Result: China share of German industry inputs 0.87 % (2019), 0.81 % (2024); Spearman against notebook 09 0.00 / -0.23 / 0.13.
- 2026-11-20 | .gitignore | Added data/raw/flatfile_eu-ic-io_*.csv (files above GitHub's 100 MB limit).
- 2026-11-21: Notebook 11 added (Stage 3, German imports of battery inputs from China, S018). Copper foil code corrected from 741021 to 741011. Weight check added (cells, parts, graphite, foil, fluorides, sulphates). Result: cells confirmed by value and weight; Co/Mn sulphates unusable (mixed code); Naumann cross-check matches weight.
- 2026-11-21: Cells-only figure added to notebook 11 (fig_stage3_cells_value_vs_weight.png), for use in the brief. Three-panel value-vs-weight figure kept.
- 2026-11-21: Stage 1 closed. 2018–2021 solar series dropped (code 854140 mixes LEDs). Battery gap (Eurostat vs Comtrade 2023, 16 %) located by partner in notebook 07: concentrated in China and transit hubs, cause unexplained; lower bound for the dispatch-vs-origin gap about 9 points.
- 2026-11-21: Notebooks 03 and 04 annotated: series A (8541.4x incl. LEDs) is exploration only; Comtrade weight index in notebook 04 marked unusable.
- 2026-11-21: GitHub repo created (private, github.com/schwallalex/DE-China-Energy). First commit: notebooks 01–11, stage notes, figures, data caches. Secrets, FIGARO flat files and the CRM PDF are git-ignored. Project moved out of iCloud to ~/Projects.