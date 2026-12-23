---
date: 2026-12-23
draft: false
authors: [dmiron]
description: >
  GEM-Selektor v3.15.1, GEMS3K v5.4.6 and xGEMS v2.6.0 released, with decimal comma or point as on your PC, safer paste and more reliable results for trace elements and solid solutions
---
 New versions of GEM-Selektor (v3.15.1) and of GEM-Standalone (GEMS3K v5.4.6, xGEMS v2.6.0) are released.

 [:octicons-arrow-right-24: download GEM-Selektor](../../start/gemselektor/download.md) &nbsp; [:octicons-arrow-right-24: download GEMS3K and xGEMS](../../start/gemstandalone/download.md)

 **Solvers.** Results are more reliable for large systems with trace elements and for solid solutions that split into two phases.
 The reported excess properties (G, H, S, Cp, V) of phases with the Pitzer or Berman model are corrected.
 With the Berman model and mixing code R, the results change if an end member has two moieties on one site: GEMS3K then leaves out the reciprocal terms and shows a warning.

 **GEM-Selektor v3.15.1**

 - Numbers in the windows have a decimal comma or a decimal point, as set on your PC. Files always have a decimal point.
 - Pasted text that is not a number no longer stops the program. A message names the cells, and nothing is pasted.
 - Text cells show symbols such as α, ° and é as you typed them.
 - Plots no longer show a false point at zero for an empty cell in the first row.

 **xGEMS v2.6.0**

 - You can copy a solved engine. The first warm calculation of the copy starts from the solved result.
 - New warnings show when the temperature or pressure is outside the exported table, and when an element has too little material for the Optima solver.
 - In Python, the arguments of `ChemicalEngine.setPT()` are now named `P` and `T`. Change calls that use `pressure=` and `temperature=`.

 If you use GEMS3K v5.4.5, update to v5.4.6: some clay systems do not converge with Optima in v5.4.5.

 Release notes: [GEM-Selektor](https://github.com/gemshub/GEMSGUI/releases/tag/v3.15.1), GEMS3K [v5.4.3](https://github.com/gemshub/GEMS3K/releases/tag/v5.4.3), [v5.4.5](https://github.com/gemshub/GEMS3K/releases/tag/v5.4.5) and [v5.4.6](https://github.com/gemshub/GEMS3K/releases/tag/v5.4.6), xGEMS [v2.5.0](https://github.com/gemshub/xgems/releases/tag/v2.5.0) and [v2.6.0](https://github.com/gemshub/xgems/releases/tag/v2.6.0)
