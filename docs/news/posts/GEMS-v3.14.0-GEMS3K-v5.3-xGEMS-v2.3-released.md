---
date: 2026-12-04
draft: false
authors: [dmiron]
description: >
  GEM-Selektor v3.14.0, GEMS3K v5.3.2 and xGEMS v2.3.1 released, with a faster GEMS3K IPM solver, failure reports and ThermoFun 2
---
 New versions of GEM-Selektor (v3.14.0) and of GEM-Standalone (GEMS3K v5.3.2, xGEMS v2.3.1) are released.

 [:octicons-arrow-right-24: download GEM-Selektor](../../start/gemselektor/download.md) &nbsp; [:octicons-arrow-right-24: download GEMS3K and xGEMS](../../start/gemstandalone/download.md)

 **Faster warm calculations.** Near the solution, the GEMS3K IPM solver takes the full step and uses a smaller system of equations.
 A warm calculation (SIA) in a long loop needs about one third of the steps it needed before. The results stay the same.

 **Failure reports.** A failed calculation gets a short report: the status, the reason and what to try.
 The first failed calculation also writes its input files, so that you can run it again.

 **ThermoFun 2.** GEMS3K and xGEMS work with ThermoFun 2.1.1 or a later 2.x version.
 Results of projects with ThermoFun data can differ a little from results with ThermoFun 0.7.

 **GEM-Selektor v3.14.0**

 - Better export to ThermoFun: log K tables of reactions, the water reference, gas symbols and the volumes of reaction-defined solids.
 - Reaction-defined species: G and the volume change with pressure as in ThermoFun. The volume no longer jumps at 25 °C.
 - The HKF g function uses its f term only up to 355 °C, as in SUPCRT92.
 - A new switch in the **Calc** menu shows the warnings about the thermodynamic data (off by default).

 **GEMS3K v5.3.2** has new expert settings for the GEMS3K IPM solver (pa_IpmFullStep, pa_IpmKktCond) and a clearer mass-balance error message.
 The [advanced settings guide](https://github.com/gemshub/GEMS3K/blob/master/Docs/SOLVER-ADVANCED-SETTINGS.md) explains the settings.

 **xGEMS v2.3.1** shows the failure report of a failed calculation as a Python warning. New functions: `engine.lastError()`, `engine.failureReport()` and `xgems.set_failure_report()`.
 The [advanced usage guide](https://xgems.readthedocs.io/en/latest/advanced_usage.html#failure-reports) has a new section about failure reports.

 Release notes: [GEM-Selektor](https://github.com/gemshub/GEMSGUI/releases/tag/v3.14.0), [GEMS3K](https://github.com/gemshub/GEMS3K/releases/tag/v5.3.2), [xGEMS](https://github.com/gemshub/xgems/releases/tag/v2.3.1)
