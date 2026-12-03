# VenloCAD 3D v4.0 — Parametric Greenhouse Structural, Thermal & Hydronic CAD Engine (MIT)

[![License: MIT](https://img.shields.io/badge/License-MIT-10b981.svg)](LICENSE)
[![Version: 4.0.0](https://img.shields.io/badge/Version-v4.0%20Thermal%20%26%20Hydronic-fb923c.svg)](https://inwoovation.com/tools/venlocad-3d.html)
[![Live App](https://img.shields.io/badge/Live%20WebGL%20App-inwoovation.com-38bdf8.svg)](https://inwoovation.com/tools/venlocad-3d.html)
[![CEA Suite](https://img.shields.io/badge/43%20Free%20CEA%20Tools-Inwoovation%20Lab-6366f1.svg)](https://inwoovation.com/tools/)

**Zero-install, client-side 3D WebGL parametric greenhouse CAD, structural, and thermal-hydronic engineering solver** for commercial Venlo glasshouses. Runs 100% in any modern browser as a single self-contained HTML application (`index.html`).

- 🌐 **Hosted Interactive Version:** <https://inwoovation.com/tools/venlocad-3d.html>
- 🧮 **Full 43-Calculator AgTech Suite:** <https://inwoovation.com/tools/>
- 📦 **Companion Biophysics Kernel (`opencea-biophysics`):** <https://github.com/vmffkxhs2362-svg/opencea-biophysics>

---

## Core Engineering Capabilities (v4.0 Thermal & Hydronic Master)

1. **Parametric 3D Venlo Glasshouse Generator (Three.js / WebGL)**
   - Configurable bay width, truss span, number of spans/bays, gutter height, roof pitch, operable continuous roof vents, semi-closed ATU ducts, retractable aluminized thermal screens (1-layer & 2-layer), floor pipe-rail loops (`Rohrschienenheizung` DN51), mid-canopy vegetation heating pipes (`Wachstumsrohr` Ø32), and external insulated vertical stratified buffer tanks (`Pufferspeicher`, `H/D = 3.2`).
2. **NEN 3859 & EN 13031-1 Structural Load Solver**
   - Combines dead load (glazing + steelwork), high-wire crop suspension load (`kg/m²`), uniform snow load (`kN/m²`), multi-span frame share factor (`k_share`), EN 1993-1-1 flexural buckling, and SLS deflection checks.
3. **DIN V 18599 & DIN EN 12831 Thermal Screen & Hydronic Heating Engine (New in v4.0)**
   - Computes dynamic envelope U-value reduction from 1-layer or 2-layer aluminized energy screens (`0–100%` closure, `>= 45%` peak heating load reduction at full closure), design $\Delta T$, peak heat load (`kW`, `W/m²`), DN51 pipe-rail and Ø32 vegetation pipe linear lengths and DIN EN 442 heat emission (`kW`), and stratified `Pufferspeicher` thermal buffer tank sizing (`m³`, `H/D >= 3.0`, Richardson number $Ri > 10$, `MWh` storage).
4. **Wageningen Natural Ventilation & Semi-Closed ATU Physics**
   - Coupled wind + thermal stack ventilation (`ACH`), latitude/season solar heat flux (`Q_solar_Wm2`), and positive-pressure ATU static pressure balance.
5. **Automated Bill of Materials (BOM), CPQ Proposal & 1D Linear Cutting-Stock Optimizer**
   - Live structural + thermal-hydronic BOM (`SCR-01`, `HYD-01`, `HYD-02`, `BUF-01`), multi-currency CPQ PDF proposal (`KRW`/`USD`/`EUR`), and Best-Fit Decreasing 1D bin-packing against 6.0 m / 8.0 m / 10.0 m / 12.0 m stock mill lengths.
6. **In-Browser 2D DXF Vector, 3D GLB & STL Export**
   - Generates downloadable ASCII 2D DXF drawings (`COLUMNS`, `GUTTER_RIDGE`, `ROOF_TRUSS`, `THERMAL_SCREEN`, `HYDRONIC_PIPES`, `DIMENSIONS`, `TITLE_BLOCK`) compatible with AutoCAD, LibreCAD, and QCAD—zero server upload.

---

## Local Quick Start (Zero Build Step)

```bash
python -m http.server 8000
# Open http://localhost:8000/ in your browser
```

No Node bundler, backend server, or external database required.

---

## Citation

If you use VenloCAD 3D in academic research, greenhouse engineering studies, or AgTech software benchmarks, please cite it using [CITATION.cff](CITATION.cff).

## Engineering References & Documentation
- Technical Standards Reference: `NEN 3859`, `EN 13031-1`, `EN 1990`, `EN 1993-1-1`, `DIN V 18599`, `DIN EN 12831`, `DIN EN 442`
- Extended 43 CEA Physics Calculators (VPD, DLI, DIN V 18599 Heating Load, Mollier ATU, Fertigation EC, Pufferspeicher Stratification): <https://inwoovation.com/tools/>

---

## License
Released under the [MIT License](LICENSE). Built by **Inwoovation Lab** (`Inwoo Hwang`).
