# German dependence on China in solar and batteries

How far does China's lead in solar and lithium-ion batteries make German industry dependent on it, and is the dependence growing? This repository holds the analysis behind a written brief: Python notebooks, the cleaned data tables, the figures and the research notes.

Author: Alexander Jia Yang Schwall, Ludwigshafen University of Business and Society, November 2026.

The written brief is in `brief/` ([PDF](brief/Brief_28.11.2026.pdf), [Word](brief/Brief_28.11.2026.docx)).

## Main findings

- **Counting matters.** For solar modules in 2023, China supplies 25.2 % of German imports by dispatch country (Eurostat) and 85.8 % by country of origin (UN Comtrade). For lithium-ion batteries the figures are 33.2 % and 42–50 %.
- **Modules are at the ceiling, batteries are still rising.** China's origin share of modules has stayed between 85.6 % and 88.2 % since 2022. For batteries it rose from about 31 % in 2018 to 64.8 % in 2025.
- **Upstream, the trade data look harmless, refining does not.** China supplies under 11 % of German cobalt imports and under 1 % of lithium carbonates, but about 60 % of the world's refined cobalt and about 90 % of its gallium, germanium and magnesium. Rare-earth magnets (85.4 %) are the exception.
- **The dependence is narrow.** In 2024 China supplied 0.75 % of all intermediate inputs of German industry. The most exposed manufacturing sector, electrical equipment, sourced 3.8 % there.
- **Plants in Germany have not reduced it so far.** Of four Chinese cell projects, one is running and three have stopped. China's share of battery imports kept rising after the Arnstadt plant opened. This is a hypothesis, since the data are national totals.

## Folder layout

| Folder | Content |
|---|---|
| `brief/` | The written brief (PDF and Word) |
| `notebooks/` | Analysis notebooks, numbered in run order |
| `data/raw/` | Downloads and cached API responses (not edited) |
| `data/clean/` | Tables produced by the notebooks |
| `figures/` | Figures; `brief_fig_*.png` are the ones used in the brief |
| `docs/admin/` | Scope and thesis, source log, changelog |
| `docs/stage1/`, `docs/stage2/`, `docs/stage3/` | Written findings and method notes per stage |
| `docs/project-map.canvas` | Project overview (Obsidian canvas) |

## Notebooks

| Notebook | What it does |
|---|---|
| `01`–`04` | Stage 1, solar: first data check, origin-based series from Comtrade, cells vs modules. `03` keeps the 8541.4x series (includes LEDs) only to document why the solar series starts in 2022 |
| `05` | Stage 1: module value, volume and price from Eurostat |
| `06`, `07` | Stage 1: lithium-ion batteries (HS 850760) by origin, and dispatch vs origin for 2023 |
| `08`, `08a`–`08c` | Stage 2: HS codes, import origin of critical materials, mirror-data check |
| `09`, `10` | Stage 2: industry exposure (EU critical raw materials study) and FIGARO input-output cross-check |
| `11` | Stage 3: German imports of battery inputs from China, by value and weight |
| `12` | Redraws all figures of the brief in one style and checks them against the headline numbers |

## Running the notebooks

1. Install the packages: `pip install -r requirements.txt`.
2. Save a UN Comtrade API key (free) as `secrets/comtrade_key.txt`. The folder is git-ignored. Notebooks that call the API reuse the files already in `data/raw/`.
3. For notebooks `09` and `10`, download the sources that are not included (see the source log): the FIGARO flat files for 2019 and 2024 (about 390 MB each) and the EU critical raw materials study. The results of both steps are cached in `data/clean/`.
4. Start Jupyter from any folder inside the repository and run the notebooks in numerical order. Each notebook finds the repository root by itself.

## Data sources

UN Comtrade (API v1), Eurostat Easy Comext, European Commission *Study on the Critical Raw Materials for the EU 2023*, Eurostat FIGARO inter-country input-output tables (26th edition), and public policy and company sources for the plant analysis. Every source with retrieval date, reliability and limits is in `docs/admin/01-Source-Log.md`.

## Limits

Trade data show where goods come from, not what is inside them or what a single plant buys. HS codes mix products in several places, Eurostat and Comtrade disagree on the size of the battery market by about 16 % in 2023, and 2025 figures are provisional. The brief lists these limits in full.
