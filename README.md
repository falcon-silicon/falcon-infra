Deterministic AI-EDA orchestration backbone for high-frequency RTL generation, formal invariant verification, and physical PPA timing closure.

## Core Architecture
- **Deterministic IR(`spec.yaml`)**: Enforces combinational logic-depth budgets (`comb_depth`) and explicit pipeline cuts prior to RTL emission.
- **Formal-First Verification**: Automated SystemVerilog Assertion (SVA) generation and `SymbiYosys` bounded model checking / k-induction.
- **Verification & Power Intent**: Transaction-level `cocotb` / UVM testbench harnesses and UPF power-intent validation.
- **Physical Timing Closure**: Automated `Yosys` + `OpenROAD` netlist mapping and slack optimization targeting ASAP7/Sky130.

## License
Licensed under the Apache License, Version 2.0. See [LICENSE](LICENSE) for details.
