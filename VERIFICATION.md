# Verification scope

The accompanying archive contains 61 Lean source modules, the complete local dependency graph, source checksums, replay script, and strict compilation and native-checker logs. The eight main theorem endpoints are:

- `PureExclusion.universal_square_exclusion`
- `PureExclusion.universal_pure_state_exclusion`
- `PureExclusion.universal_perfect_exclusion`
- `PureExclusion.sc_scope_sharp_normalized`
- `PureExclusion.factor_width_square`
- `PureExclusion.factor_width_support_card_square`
- `PureExclusion.exclusion_bures_min`
- `PureExclusion.exclusion_fidelity_max`

The actual simultaneous POVM comparison, singular inputs, fewer-than-dimension label grouping, sharp normalized cyclic example, conventional support-cardinality formulation, and attained Bures/fidelity formulas are formalized. The fresh source-only compilation and trust-zero native replay passed. The endpoints depend only on propositional extensionality, classical choice, and quotient soundness.

Lean 4.34.1; Mathlib pin d13f23b723b8a846827a245b89c10fc7d3f11612. Obtain a built Mathlib checkout at that pin and make the matching Lean executable available on PATH. Extract the archive and run:

    MATHLIB_ROOT=/path/to/mathlib python3 replay.py

For exact dependency details, consult the archive's README and manifest.
