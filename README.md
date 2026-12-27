# Projective measurements attain optimal pure-state exclusion

**Revision of 27 December 2026.** [Yi Yu, Theorems 1–2 and Corollary 1](https://doi.org/10.5281/zenodo.24841296) and [Joaquim Reizi Higuchi, Lemma 1, Corollary 3 and §3](https://doi.org/10.5281/zenodo.25407694) prove the equivalence of perfect exclusion by a POVM and by projections for $n\le d$ pure states, together with the square Gram factorization with assigned omissions. Section 1 combines this result with the exclusion dual of [Bandyopadhyay et al., Theorem 1 and Appendix B](https://arxiv.org/pdf/1306.4683#page=3). The positive-error rank argument is a deduction here. The existing Lean files prove the theorem by the separate variational route in Sections 2–6. They do not formalize the short argument in Section 1.

**Revision of 26 December 2026.** Section 5 identifies the factor-width rank antecedent of [Johnston, Moein and Plosker](https://arxiv.org/abs/2405.11556v2). Section 6 links the normalized fidelity formula to geometric multilevel coherence [Regula et al.](https://arxiv.org/abs/1704.04153) and credits the circulant feasibility criterion. The projective attainment theorem, its hypotheses and its proof are unchanged.

**Ali Reza Motavalli** · Independent researcher · [ORCID](https://orcid.org/0009-0002-7640-125X)

*For Zohre*

[Read the paper](Projective-Pure-State-Exclusion.pdf) · [LaTeX source](Projective-Pure-State-Exclusion.tex) · [Source and checks](PureStateExclusion-source-and-checks.zip) · [Verification scope](VERIFICATION.md)

For any ensemble of pure states whose number does not exceed the Hilbert-space dimension, a projective measurement achieves the same minimum average exclusion error as an unrestricted POVM, including perfect exclusion and arbitrary priors. The restriction on the number of labels is sharp: for every dimension at least two, an explicit ensemble of one more state than the dimension admits perfect exclusion by a POVM but not by a projective measurement. In dimension two this example is the qubit trine described by [Higuchi, p. 3](https://doi.org/10.5281/zenodo.25407694). For square inputs with at least two labels the paper relates the attained minimum to Bures distance and to the geometric coherence functional of Regula et al.

**Key proof ideas.** Transform measurement optimization into an optimization over unitary coordinates. Use the second variation and the inertia of a Hermitian certificate to force a globally optimal projective measurement. Resolve exceptional low-dimensional obstructions by spectral commutator identities and constructive Gram factorizations. The same geometric reduction turns the operational optimum into a distance to a matrix cone.

This is an unrefereed preprint. The attached Lean development formalizes the actual universal optimality theorem, sharpness, and matrix consequences. The accompanying compilation and native replay logs describe the original proof sources.

**Use of AI.** The author contributed to problem selection, critical interrogation of intermediate arguments, and the direction of solution strategies. OpenAI ChatGPT assisted with mathematical development, formalization, computation and drafting. Google Gemini provided focused mathematical critique of the original work. OpenAI Codex assisted with the literature review, the short duality argument in Section 1, editing and typesetting.

Original scholarly and supplementary material: [CC BY 4.0](LICENSE). External dependencies retain their respective licenses.

## Revision record

The [26 December revision record](REVISION-2026-12-26.md) documents the earlier edits. The 27 December revision adds the duality argument and attribution above. The original proof receipts refer to the variational route.

---

[Voluntary gifts](https://alirezmota-zo.github.io/donate)
