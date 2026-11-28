# Stage 2 cross-check: FIGARO input-output results (notebook 10)

Run 2026-11-20. Source: Eurostat FIGARO inter-country input-output tables, 2026 edition, industry by industry, 64 industries (NACE Rev. 2), flat CSV, million EUR current prices, years 2019 and 2024. Supplier country = country where the supplying industry produced (no Rotterdam effect). Measure: China's share of each German industry's intermediate inputs (all inputs, not only raw materials).

## File checks

- Real column names are `icioiRow, icioiCol, refArea, rowIi, counterpartArea, colIi, obsValue` (capital I, not lowercase L; the first version of the notebook had them wrong and was fixed by prefix matching).
- 51 countries incl. CN and DE; 63 using industries, 50 supplying countries after the filter; non-industry column codes: L, P3_S13, P3_S14, P3_S15, P51G, P5M.
- Total intermediate inputs of German industries: EUR 2,982 bn (2019), 3,871 bn (2024).

## Results

- China's share of all intermediate inputs of German industries: 0.87 % (2019), 0.81 % (2024). It did not rise by this measure.
- Highest China share of inputs, 2024 (2019 in brackets), manufacturing: C27 electrical equipment 3.8 % (3.3), C26 electronics/optical 2.9 % (3.8), C33 repair/installation 2.0 % (1.8), C31_32 furniture/other 1.6 % (1.9), C28 machinery 1.6 % (1.6), C22 rubber/plastics 1.4 % (1.7), C20 chemicals 1.3 % (1.5), C30 other transport 1.3 % (1.2), C29 motor vehicles 1.1 % (1.0), C25 1.0 %, C24 0.9 %, C21 0.9 %, C23 0.8 %.
- Rank of project industries by China share (13 manufacturing sectors): C27 1st, C26 2nd, C28 5th, C29 9th.
- By value of inputs from China (EUR m, 2024): F construction 3,385; C29 3,220; C27 3,185; C28 2,899; C26 1,555; C20 1,367.
- Top Chinese supplying industries (% of the German industry's inputs from China): C27: Chinese C27 61.7, C26 12.8, H49 8.3, G46 6.5, C28 1.9. C29: C29 22.0, C27 16.9, G46 12.9, H49 12.2, C28 9.0. C26: C26 59.8, C27 12.4, G46 11.0, H49 4.2, G47 3.5. C28: C28 28.3, C27 26.3, C26 10.5, G46 8.7, H49 7.5.
- Rank correlation (Spearman, 9 overlapping sectors) of FIGARO China share with notebook 09 score: direct 0.00, mirror -0.23, refining 0.13. No agreement.

## Reading (hypotheses, not proven)

1. The two methods answer different questions. Notebook 09 asks where critical materials with high China concentration are used (criticality). FIGARO asks how large the value of Chinese inputs is relative to all inputs (size). A material can be a small cost share and still be a bottleneck.
2. Biggest disagreement: motor vehicles. Notebook 09 ranks C29 second (magnesium), FIGARO ninth (1.1 % of inputs). Plausible reading: automotive sources little from China by value, but the small part may be hard to replace. Not tested.
3. In FIGARO the Chinese suppliers are mostly manufacturers of components (Chinese C27 into German C27, C26 into C26), plus wholesale (G46) and land transport (H49). Mining, basic metals and chemicals do not appear among the top five for the project industries. So the value channel is processed components, which fits Stage 1 (Chinese battery cells and solar modules), while the raw-material channel is small by value.
4. Even the most China-dependent manufacturing sector (C27) gets under 4 % of its inputs from China. Headline for the brief: dependence is concentrated in a few products, not broad across inputs.
5. Change 2019 to 2024 is small (C27 +0.5 pp, C26 -0.9 pp, others within ±0.3 pp except furniture -0.3 and rubber -0.3).

## Limits to state

- 64-industry aggregation hides products; C27 contains batteries and other electrical equipment, C26 contains solar cells and other electronics.
- Values are current prices and are not adjusted for the price rise between 2019 and 2024.
- Measure covers all inputs including services, energy and trade margins; it is not a raw-material measure.
- 9 overlapping sectors only; the Spearman values are a direction check.
- Trade and transport rows (G46, H49) are margins on goods and cannot be assigned to a product.
- Not shown yet: China's share of imported inputs only (column `china_pct_of_imported` exists in the table but was not printed).

## Files

`data/clean/stage2_figaro_china_inputs.csv`, `data/clean/figaro_de_intermediate_{2019,2024}.csv` (cache), `figures/fig_stage2_figaro_china_input_share.png`. The two FIGARO flat files (about 390 MB each) must be in `.gitignore`.
