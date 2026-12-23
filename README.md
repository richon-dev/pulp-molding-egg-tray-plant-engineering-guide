# Pulp Molding & Recycled-Fiber Egg Tray Plant Engineering Guide

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25524060.svg)](https://doi.org/10.5281/zenodo.25524060)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

An open, non-promotional engineering planning reference for commercial recycled-fiber paper egg tray production lines operating across the **800–9,000 pcs/h** continuous rotary vacuum-forming envelope (3–64 mold faces).

This repository accompanies the archived open-access technical report:

> **Lee, R. (2026).** *Engineering Boundaries for Commercial Recycled-Fiber Egg Tray Production Plants: Capacity Sizing, Drying Thermal Architecture, Utility Loads, and Closed-Loop Process Water* (Version 1.0, Document ID: RCN-TR-2026-01). Zenodo. https://doi.org/10.5281/zenodo.25524060

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| [`checklists/01-pre-quotation-site-inputs.md`](checklists/01-pre-quotation-site-inputs.md) | 6-domain site & feasibility input sheet to prepare before equipment sizing |
| [`checklists/02-fat-and-commissioning-protocol.md`](checklists/02-fat-and-commissioning-protocol.md) | 8-gate pre-shipment factory trial (FAT) and site commissioning checklist |
| [`figures/fig1_plant_mass_energy_water_boundary.svg`](figures/fig1_plant_mass_energy_water_boundary.svg) | Original vector schematic: plant mass, thermal energy & 3-stream closed-loop water control volume |
| [`figures/fig2_capacity_drying_utility_matrix.svg`](figures/fig2_capacity_drying_utility_matrix.svg) | Original vector matrix: capacity-to-drying and plant planning envelope (800–9,000 pcs/h) |
| [`CITATION.cff`](CITATION.cff) | Standard citation metadata linked to the permanent Zenodo DataCite DOI |
| [`LICENSE`](LICENSE) | Creative Commons Attribution 4.0 International (CC BY 4.0) license |

---

## 1. Process Architecture Boundaries

Commercial molded-fiber planning starts by separating two distinct forming and drying routes:

| Parameter | Continuous Rotary Drum Vacuum-Forming Line *(Wet-Formed, Off-Mold Dried / Dry-Press)* | Intermittent Reciprocating Industrial Unit *(Dry-Press Hot-Finish or Wet-Press Thermoforming)* |
| :--- | :--- | :--- |
| **Typical Products** | Shallow-cavity regular arrays from recycled waste paper: standard 30-cell egg trays (typically 65–70 g dry reference), fruit trays, beverage cup carriers. | Deep-cavity protective inserts, sharp-corner cushioning end-caps, and smooth-wall industrial trays replacing expanded polystyrene (EPS) foam. |
| **Forming & Transfer** | Continuous rotary drum (3–64 mold faces; 800–9,000 pcs/h reference tiers) feeding wet trays directly to a dryer conveyor. | Intermittent reciprocating platens (1-to-1 mold pairing) designed for frequent SKU changeover and tight dimensional tolerances. |
| **Drying & Pressing Sequence** | Off-mold drying (natural sun, brick tunnel kiln, or multi-layer metal drying tunnel), followed by *optional post-drying hot pressing* when smoother finish is required. | Secondary post-drying hot press (industrial dry-press) or heated in-mold dewatering and curing (wet-press thermoforming). |

---

## 2. System-Level Control Volume & Three-Stream Water Accounting

In wet-formed, off-mold dried production, the drying tunnel amplifies every inconsistency from stock preparation and vacuum forming. Modern lines recirculate vacuum-extracted white water through a **vacuum separator tank** back to pulping and dilution tanks, yet continuous evaporative vapor leaves the dryer every shift.

![System-Level Mass, Thermal Energy, and Closed-Loop Water Boundary](figures/fig1_plant_mass_energy_water_boundary.svg)

Key wet-end engineering rules:
1. **Separate three water streams:** (A) steady-state evaporative process makeup water, (B) one-time initial tank fill and periodic sediment/fines cleanout turnover, and (C) dedicated clean high-pressure water for stainless-steel forming mold wire mesh rinsing.
2. **Maintain vacuum pump seal-water level:** Water-ring vacuum pumps depend on a constant supply-tank water head; level drift causes immediate vacuum oscillation and tray weight variation across drum faces.
3. **Environmental compliance boundary:** Closed-loop process water significantly lowers fresh-water draw and avoids continuous process wastewater discharge, but periodic tank cleanout sludge, washdown water (routed through sedimentation basins for suspended solids), and burner exhaust must still comply with local environmental codes.

---

## 3. Capacity-to-Drying & Utility Planning Envelope

![Capacity-to-Drying and Plant Planning Decision Envelope (800–9,000 pcs/h)](figures/fig2_capacity_drying_utility_matrix.svg)

Key plant utility and layout rules:
- **Electrical load separation:** Reserve transformer capacity and switchgear against **Installed Electrical Power (nameplate kW sum)** and motor starting inrush, while using an approximate **~70% planning load factor** for preliminary running-cost estimates (verified against final motor list and local voltage/frequency).
- **Site-compliant drying fuels:** Match brick tunnel kilns (practical in 2,000–4,000 pcs/h land-abundant sites with economical local masonry) or multi-layer metal drying lines (3,000–9,000 pcs/h compact multi-shift plants) against locally available natural gas (with low-NOx burners where required), diesel, LPG, biomass, or indirect park steam / thermal oil.
- **Thermal safety & acoustics:** Schedule routine cellulose paper-dust cleanouts around dryer ducts and burners, separate wet pulping/exhaust zones from dry bale and finished-tray storage, cool trays before tight stacking to prevent condensation re-softening, and house water-ring vacuum pumps and air compressors in a dedicated sound-insulated utility room.

---

## 4. Scope Disclaimer

All parameter envelopes in this repository (capacity tiers, 65–70 g reference tray mass, ~70% preliminary electrical planning factor, and model class examples such as REM4-4, REM5-8, REM6-8, and REM8-8) are engineering planning references—not universal site guarantees. Actual waste-paper consumption, electrical draw, fuel consumption, water makeup, labor headcount, and civil footprint depend on final equipment configuration, target tray weight, local waste-paper furnish, ambient climate, and fuel calorific value.

---

## 5. References & Related Technical Publications

1. Didone, M., Saxena, P., Brilhuis-Meijer, E., Tosello, G., Bissacco, G., McAloone, T. C., Pigosso, D. C. A., & Howard, T. J. (2017). Moulded Pulp Manufacturing: Overview and Prospects for the Process Technology. *Packaging Technology and Science*, 30(6), 231–249. https://doi.org/10.1002/pts.2289
2. Didone, M., & Tosello, G. (2019). Moulded pulp products manufacturing with thermoforming. *Packaging Technology and Science*, 32(1), 7–22. https://doi.org/10.1002/pts.2412
3. Lee, R. (2026). *Engineering Boundaries for Commercial Recycled-Fiber Egg Tray Production Plants* (Version 1.0). Zenodo. https://doi.org/10.5281/zenodo.25524060
4. Lee, R. (2026). Matching Reciprocating vs. Rotary Moulded-Fibre Forming Processes to Industrial Packaging Geometry. *Pulp and Paper Technology*. https://www.pulpandpaper-technology.com/articles/matching-reciprocating-vs-rotary-moulded-fibre
5. Lee, R. (2026). Replacing Expanded Polystyrene with Moulded-Fibre Cushioning — Structural Design, Tooling Tolerances, and Whole-Pack Qualification. *Packaging & Labelling*. https://www.packaging-labelling.com/articles/replacing-expanded-polystyrene-with-moulded-fibre-cushioning
6. RICHON GROUP CO., LTD. (2026). *Pulp Molding Process, Drying Systems, Tooling & Utility Engineering Reference Hub*. https://richongroup.com/knowledge-center/

---

## Maintainer & Institutional Background

Maintained by **Rico Lee** and the engineering team at **RICHON GROUP CO., LTD. (Richon)**, Shijiazhuang, Hebei, China. Operating under the official Richon export brand since 2020 and backed by over 30 years of domestic manufacturing experience, the team designs and supplies rotary paper egg tray production lines, drying systems, custom CNC-machined aluminum molds, and reciprocating industrial pulp molding machinery.

- Official Website: https://richongroup.com/
- Engineering Knowledge Center: https://richongroup.com/knowledge-center/
- Contact: `sales@richongroup.com`
