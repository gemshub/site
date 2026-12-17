---
date: 2026-12-17
draft: false
authors: [dmiron]
description: >
  GEM-Selektor v3.15.0, GEMS3K v5.4.1 and xGEMS v2.4.0 released, with faster calculations and more reliable results for brines and dry systems
---
 New versions of GEM-Selektor (v3.15.0) and of GEM-Standalone (GEMS3K v5.4.1, xGEMS v2.4.0) are released.

 [:octicons-arrow-right-24: download GEM-Selektor](../../start/gemselektor/download.md) &nbsp; [:octicons-arrow-right-24: download GEMS3K and xGEMS](../../start/gemstandalone/download.md)

 **Solvers.** Calculations are faster in every solver mode, mostly on large systems. Results are more reliable for concentrated brines and dry systems.
 The water activity of the SIT and Davies models is corrected, so the pH of concentrated solutions can change by a few thousandths with SIT.

 **GEM-Selektor v3.15.0**

 - The system volume after a calculation is now correct.
 - A warning shows when a composition of the recipe is not added because one of its elements is switched off.
 - After a Process that fails or is cancelled, the start System is loaded again.

 Release notes: [GEM-Selektor](https://github.com/gemshub/GEMSGUI/releases/tag/v3.15.0), GEMS3K [v5.4.0](https://github.com/gemshub/GEMS3K/releases/tag/v5.4.0) and [v5.4.1](https://github.com/gemshub/GEMS3K/releases/tag/v5.4.1), [xGEMS](https://github.com/gemshub/xgems/releases/tag/v2.4.0)
