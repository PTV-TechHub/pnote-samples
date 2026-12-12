# Changelog

## 2026-12-12 — `swrp10/` (Pythaverse2026#674)
- 58 notebooks, one per Python activity of SWRP 10 M1–M3 and M6–M7, from PGit `ptvswrp/SWRP10_All@f3a300e`, plus the lesson data (7 files in M2, `crop_prices.csv` in M3).
  Code verbatim except: `pip install` lines commented out (a Lite-only `piplite` cell installs openpyxl/ipywidgets/panel), and M3L4 `freq='M'` → `pd.offsets.MonthEnd()` (pandas 3).
  Not included: M3 L1–L3 (TensorFlow/yfinance: PNote Server only), M3L4 Activity 2.1 (its data file is missing from the source).
- `tools/check_samples.py`: `swrp10` is an allowed top-level folder. **PNote Server publishes it only after infra's own allowlist (`gitops/pnote/samples/`) adds it.**

## 2026-10-23 — first set (Pythaverse2026#652)
- `leanbot-basic/`: color dataset "Indoor with Normal Lighting 1–3" (3 × 100 samples), `dtree.py`, 3 Arduino sketches from
  PGit `quang.dinh/Leanbot_Programming_Guide@c2ed6ed4`; starter notebook `bat-dau-voi-du-lieu-mau.ipynb`.
- `digital-twin/`: 2 PNote demos (`Demo.py`, `msNumberGrid.py` without `speedUp`, which PNote's pyLeanbot does not take), 12 Virtual Leanbot demos (originals), 9 Blockly files, 2 CSV tables from
  `PTV-TechHub/digitaltwins-service@ba552ed9` (`digital_twins_pythaverse_v1.1-prod`); robot serial numbers in the
  `leanbot-3-units.csv` header replaced by robot1–3.
- `synapse-city/`: `ptvairoc/Synapsecity_Primary@dab7213c`, `_Secondary@c0722a17`, `_HighSchool@2f639804` (Wi-Fi
  placeholders), extensions added to extension-less files.
- `sao-chep-vao-thu-muc-cua-toi.ipynb` (copy into `~/work/mau-cua-toi`, never overwrites), `tools/check_samples.py`, CI.
