Thermochemistry in system codes with GEMS-Modelica
==================================================

![GEMS-Modelica: GEMS equilibrium (phase diagrams, Python) coupled with a Modelica system model of a well circuit](../img/gems_modelica_cover.png){ align=right width="360" }

GEMS-Modelica brings GEMS3K equilibrium chemistry into system-level models written in
[Modelica](https://modelica.org/) and run with the open-source [OpenModelica](https://openmodelica.org/) environment.
System codes describe whole plants (pipes, pumps, valves, heat exchangers and their controllers), but they normally
treat the fluid media as pure compound or as a fixed mixture. Many applications need more than that: geothermal and
solution-mining wells, cooling and heating circuits, and reactor and process loops, where gases come out of solution
and minerals dissolve or deposit while the fluid flows. GEMS-Modelica is a library which integrates GEMS calculations into Modelica. The user builds
the circuit from standard Modelica components, and GEMS computes the chemistry in every cell, at every time step.

Main aspects:

- **Chemistry through the medium:** GEMS enters a model only through its Modelica medium. Standard Modelica.Fluid
  components become reactive by selecting a GEMS medium generated from a GEMS3K
  project.
- **Full equilibrium in every cell:** each state (*p*, *T*, element composition) is one GEMS3K equilibrium of the
  aqueous solution, the gas and the solids. It gives the density and enthalpy for the balances, plus pH, the gas
  volume fraction, and the saturation index of each mineral.
- **Fast enough for dynamics:** a GEMS3K call solves the equilibria. An in-situ adaptive table (ISAT) stores the
  equilibria computed during the run, together with their sensitivities, and answers nearby states from them.
- **Deposits on the walls:** the element composition is transported along the pipes, and solid wall layers can exchange
  elements with the fluid. This provides scaling and dissolution with the mass balance closed.

[![Coupling chain: GEMS3K and the ISAT table (C/C++) answer the GEMS medium and the Modelica.Fluid components (Modelica)](../img/gems_modelica_coupling.png)](../img/gems_modelica_coupling.png)

*Coupling chain: the Modelica.Fluid components ask the GEMS medium for the state (p, T, X); the medium asks the
ISAT table, which calls GEMS3K only for a new record.*

Typical applications:

- **Scaling and corrosion products:** mineral scale in wells, pipes and heat exchangers during operation and transients.
- **Degassing:** CO<sub>2</sub> or other gases leaving the solution, and the effect of the gas on flow and heat transfer.
- **Control and safety studies:** plant transients with controllers acting on a chemically reacting fluid.

## Showcase: brine production from a salt cavern

Solution mining dissolves underground rock salt with fresh water. The water is pumped down an injection string to a
cavern, where it leaches the rock salt (**1**). The saturated brine rises through the production tubing
to the plant. As the brine rises it cools, and halite crystallises on the tubing wall (**2**). The water also
carries dissolved CO<sub>2</sub>, which comes out of solution near the wellhead as the pressure falls (**3**). In
the model, a flow controller sets the pump speed and a pressure controller moves the choke valve at the wellhead.
The pipes and the cavern exchange heat with the surrounding rock. The rock salt is impure: 95 % halite (Na,K)Cl,
3 % anhydrite and 2 % calcite (Ca,Mg)CO<sub>3</sub>.

[![Simplified Modelica scheme of the brine well: tank, pump and flow controller feeding the injection string;
cavern; production tubing with the choke valve, its pressure controller and the plant. Numbers mark the modelled
phenomena: 1 leaching, 2 halite scaling, 3 CO2 degassing](../img/gems_modelica_brinewell_scheme.png){ width="800" }](../img/gems_modelica_brinewell_scheme.png)

*Modelica model of the brine well: 1 leaching of the rock salt in the cavern, 2 halite scaling in the production
tubing, 3 CO<sub>2</sub> degassing near the wellhead.*

The run covers 3 h of operation. Between 1 and 2.5 h, the wellhead pressure set point is lowered from 5 to 1.5 bar
and then raised back. The valve opens and the pump slows down (**a**). While the cavern decompresses it releases
extra brine, and CO<sub>2</sub> gas appears in the upper part of the tubing. When the pressure is raised again, the
gas redissolves and the cavern takes brine back. In steady operation the well produces about 11.5 t/h of NaCl
(**b**). The halite scale grows fastest near the wellhead, where the brine is coldest, and reaches about 0.5 mm there
after 3 h. The halite takes up a little KCl in solid solution, a few nanometres when expressed as a layer thickness
(**c**).

[![Results over 3 h: pump speed and valve opening, NaCl produced by the brine, and the halite scale along the production tubing with its KCl](../img/gems_modelica_brinewell_results.png)](../img/gems_modelica_brinewell_results.png)

*(a) Pump speed and choke-valve opening. (b) NaCl carried out by the brine; the grey band marks the change of the
wellhead pressure set point. (c) Halite scale on the production tubing at 1, 2 and 3 h, and the KCl in it at 3 h
(log axis).*

## Contact

- [Alvaro Ramos Perez](mailto:aramos@ethz.ch) (ETH Zürich)
- [Sergii Nichenko](mailto:snichenko@ethz.ch) (ETH Zürich)
- [Dan Miron](mailto:dan.miron@psi.ch) (PSI)

## Links

[Modelica](https://modelica.org/) · [OpenModelica](https://openmodelica.org/) ·
[GEMS discussions](https://github.com/orgs/gemshub/discussions)
