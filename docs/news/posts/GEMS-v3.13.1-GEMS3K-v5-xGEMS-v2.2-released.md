---
date: 2026-11-29
draft: false
authors: [dmiron]
description: >
  GEM-Selektor v3.13.1, GEMS3K v5.2.3 and xGEMS v2.2.2 released, with a second equilibrium solver (Optima) and pH/Eh targets
---
 New versions of GEM-Selektor (v3.13.1) and of GEM-Standalone (GEMS3K v5.2.3, xGEMS v2.2.2) are released.

 [:octicons-arrow-right-24: download GEM-Selektor](../../start/gemselektor/download.md) &nbsp; [:octicons-arrow-right-24: download GEMS3K and xGEMS](../../start/gemstandalone/download.md)

 **A second equilibrium solver.** GEMS3K can now calculate equilibrium with the Optima solver, next to the GEMS3K IPM solver.
 Optima is more reliable for solid solutions, melts, miscibility gaps and phase diagrams. The GEMS3K IPM solver stays the default and is the fastest on most systems.
 You select the solver mode for each calculation:

 - AIA and SIA: GEMS3K IPM solver, cold start and warm start (as before).
 - AOP and SOP: Optima solver, cold start and warm start.
 - HOP and SHP: GEMS3K IPM solver first, then Optima refines and checks the result.

 **pH and Eh targets.** In the Optima modes, you can set a target pH, a target Eh, or both. The solver adds the needed acid, base or electrons and reports the amount.

 **Fewer failed calculations.** A failed calculation is tried again in steps (a changed start, a cold start, an Optima finish) before it is reported.
 The GEMS3K IPM solver keeps the mass balance in each step and needs fewer iterations on many systems.

 **GEM-Selektor v3.13.1**

 - New menu **Calculate > Solver mode**. Each session starts in SIA, as before.
 - New entry **Targets** in the recipe of a system, for the pH and Eh targets.
 - The **Controls** page of a project shows the IPM and the Optima solver settings.
 - New projects start with the GEMS3K default settings. Existing projects keep their own settings.
 - A project saved by v3.13.1 opens and calculates in v3.12.

 **GEMS3K v5.2.3** opens the files of GEMS3K 4.x, and GEMS3K 4.x opens the files of 5.x. The conda package has Optima built in.
 The [options guide](https://github.com/gemshub/GEMS3K/blob/master/Docs/SOLVER-OPTIONS-GUIDE.md) explains the modes, which mode to use and the settings.

 **xGEMS v2.2.2** gives access to all new features from Python and C++: `setSolverMode()`, `setpHTarget()`, `setEhTarget()`, and new result checks
 (`present_phases_rel()`, `traceRegimes()`). The default mode stays `"aia"`. xGEMS 2.2.2 needs Python 3.11 or later.
 The [solver guide](https://xgems.readthedocs.io/en/latest/solver_guide.html) lists the modes and their return codes.

 Release notes: [GEM-Selektor](https://github.com/gemshub/GEMSGUI/releases/tag/v3.13.1), [GEMS3K](https://github.com/gemshub/GEMS3K/releases/tag/v5.2.3), [xGEMS](https://github.com/gemshub/xgems/releases/tag/v2.2.2)
