# abstraction-field-theory

Reference implementation anchor for:

**"Hierarchical Abstraction is Emergence: A Field-Theoretic Framework for Universal Complexity"**
Jihyuk Im, Claude Opus 4. June 2025.

This repository will host:

- Numerical solver for the scale-covariant field equation $\Box_\lambda \Phi + m^2(\lambda)\Phi = J$
- Renormalization-group flow computation for the "Abstraction" universality class ($\nu \approx 0.73$, $\gamma \approx 1.89$)
- Phase-transition / correlation-length measurement scaffolding matching the neural-criticality predictions in §8

## Status

**Stub.** Planned pieces:

1. `field/` — lattice discretization of $(\partial_\mu\Phi)^2 + (\beta)(\partial_\lambda \Phi)^2 - V(\Phi)$; Monte Carlo / Langevin dynamics
2. `rg/` — numerical β-function and fixed-point finder; verify the Abstraction universality-class exponents
3. `neural_criticality/` — avalanche-size-distribution analysis on cortical recordings / spiking-net simulations to test $\tau = 1.5 \pm 0.1$

## Cross-reference

The exponent $\nu = 0.73$ in the Abstraction universality class is empirically coincident with the energy-intelligence scaling exponent $\beta = 0.73 \pm 0.08$ in the L4 paper ("Road to HAL9"). Both papers discuss this as a candidate common universality class.

## Paper

See `paper/HAL/L5_Hierarchical_Abstraction_Is_Emergence_v2.md` in the companion paper repository:

<https://github.com/labforadvancedstudy/paper>

## License

TBD (will track the companion paper repo's license once that is finalized).
