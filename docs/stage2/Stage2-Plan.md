# Stage 2 plan: exposure of German industries to Chinese critical raw materials

Status (2026-11-20): steps 1–5 done (notebooks 08a, 08, 08b, 08c, 09, 10). Export-control timeline dropped by Alex. No fixed deadline any more; the 15 Jan fallback rule is lifted for now. Next: log FIGARO as S017 and the changelog lines, decide the figure set for the brief, then Stage 3.

## Frozen Stage 2 question

Which German industries are most exposed to Chinese supply of critical raw materials used in solar, batteries and EVs, measured by (1) Germany's import concentration on China for each material and (2) how heavily each industry depends on those materials?

## Materials (10)

- Battery materials: lithium, cobalt, nickel, manganese, graphite (natural and synthetic)
- Magnets and motors: rare earths
- Solar and electronics: gallium, germanium, silicon metal
- Other: magnesium

Final HS codes: see `data/clean/stage2_materials_origin_summary.csv` and notebook 08 (23 codes; 282520 lithium hydroxide and 811230 germanium metal dropped, no German data; cobalt uses 810520 + 810530 for all years).

## Industries

Batteries/electrical equipment (C27), automotive (C29), solar/electronics (C26), machinery (C28), plus other NACE sectors that appear in Annex 6. NACE 2-digit cannot separate batteries from other electrical equipment or solar from other electronics.

## Method and status

1. **Import concentration (08a, 08): done.** Comtrade, Germany imports by origin 2018–2025: China share and HHI per product.
2. **Mirror check (08b, 08c): done.** China-reported exports to Germany vs German-reported imports from China. Rule: headline = German-reported share; range where the two differ by more than about 10 points. See `stage2-mirror-findings.md`.
3. **Refining lens: done.** China's share of global processing from EU CRM study 2023, Annex 7 (older data than the imports).
4. **Link to industries (09): done.** EU CRM study 2023, Annex 6, six materials with end-use tables. Three lenses (direct, mirror, refining). See `stage2-industry-findings.md`.
5. **Cross-check (notebook 10, FIGARO): done.** Result: the two methods do not agree (Spearman 0.00 / -0.23 / 0.13 on 9 sectors) because they measure different things: criticality (09) vs size of Chinese inputs by value (10). China supplies 0.81 % of German industry inputs in 2024 (0.87 % in 2019); highest sectors C27 3.8 %, C26 2.9 %; C29 only 1.1 %. See `stage2-figaro-findings.md`.
6. ~~Export-control timeline~~ dropped.

## Decision for the brief (proposed, Alex to confirm)

Present the two lenses side by side as two questions (how critical vs how large) and do not merge them into one ranking. Say plainly that the ranking depends on the lens, with C29 the clearest case.

## Precedent to position against

KfW Research (Baehr et al. 2024, Fokus Volkswirtschaft Nr. 454, and a November 2025 industry paper) on dependence of German gross value added on critical raw materials by industry; vehicle construction, electrical equipment and optical products appear most dependent. IW Köln on dependence of individual industries on China using FIGARO. Stage 2 adds: focus on solar, batteries and EVs, import concentration by origin with the same method as Stage 1, and a mirror and refining check.

## Known limits (state in the brief)

- Material-to-industry shares are EU-level, not German; uses are assigned to the industry that uses the material directly (magnets sit in C25), so automotive and electrical sectors are likely understated.
- Annex 6 describes EU manufacturing; battery uses are small (cobalt 3 %), so batteries are covered by Stage 1, not by the NACE route.
- Gallium uses a mixed HS group (indicator only); manganese metal data conflict (China reports almost no exports to Germany); lithium carbonate 2023 contradicts between sources.
- Origin = last substantial transformation, so Chinese refining behind a non-Chinese seller is invisible in import data; the refining lens is context, not a correction.
- Exposure score is a share-weighted index, not a cost share or volume.
- FIGARO: 64-industry aggregation, current prices, all inputs (not only raw materials), trade and transport rows are margins.
