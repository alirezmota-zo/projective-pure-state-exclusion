# Projective measurements attain optimal pure-state exclusion

**Ali Reza Motavalli** · Independent researcher · [ORCID](https://orcid.org/0009-0002-7640-125X)

[Read the paper](Projective-Pure-State-Exclusion.pdf) · [LaTeX source](Projective-Pure-State-Exclusion.tex) · [Source and checks](PureStateExclusion-source-and-checks.zip) · [Verification scope](VERIFICATION.md)

For any ensemble of pure states whose number does not exceed the Hilbert-space dimension, a projective measurement achieves the same minimum average exclusion error as an unrestricted POVM, including perfect exclusion and arbitrary priors. The restriction on the number of labels is sharp: for every dimension at least two, an explicit ensemble of one more state than the dimension admits perfect exclusion by a POVM but not by a projective measurement. The theorem also yields square zero-diagonal Gram compression for the factor-width cone and an attained Bures-distance and fidelity characterization of minimum exclusion error.

**Key proof ideas.** Transform measurement optimization into an optimization over unitary coordinates. Use the second variation and the inertia of a Hermitian certificate to force a globally optimal projective measurement. Resolve exceptional low-dimensional obstructions by spectral commutator identities and constructive Gram factorizations. The same geometric reduction turns the operational optimum into a distance to a matrix cone.

This is an unrefereed preprint. The attached Lean development formalizes the actual universal optimality theorem, sharpness, and matrix consequences. The full local source closure was freshly compiled and replayed with the native checker.

The author contributed to problem selection, critical interrogation of intermediate arguments, and the direction of solution strategies. OpenAI ChatGPT assisted with mathematical development, formalization, computation and drafting; Google Gemini assisted with focused mathematical critique.

Original scholarly and supplementary material: [CC BY 4.0](LICENSE). External dependencies retain their respective licenses.
