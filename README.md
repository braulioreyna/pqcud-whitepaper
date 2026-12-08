# Post-Quantum Consensus Under Disagreement (PQCUD)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24965427.svg)](https://doi.org/10.5281/zenodo.24965427)

**A Contingency Framework for Bitcoin**

Braulio Reyna · Independent research · Version 1.0

## Overview

Bitcoin's post-quantum transition may achieve broad consensus on cryptographic migration while leaving fundamental disagreement over the treatment of residual quantum-vulnerable coins unresolved.

PQCUD proposes a contingency framework for preserving the greatest achievable extent of coexistence under such disagreement. Rather than prescribing an ownership policy or treating consensus as a binary choice between unity and separation, it identifies intermediate levels of agreement.

The framework serves as architectural insurance: contingency alternatives should be investigated and publicly documented before they become necessary, allowing both the community and market participants time to evaluate potential outcomes and prepare accordingly.

## Levels of consensus

| Level | Consensus alternative | Object of consensus |
| --- | --- | --- |
| C1 | Single vision | Ownership |
| C2 | Multiple monetary assets | Monetary coexistence |
| C3 | Multiple monetary visions | Monetary conservation and infrastructural coexistence |
| C3.5 | Shared mining | Computational coexistence |
| C4 | Coordinated separation | Conditions of separation |

These levels represent progressively narrower scopes of structural coexistence, not a mandatory sequence or a ranking of security, feasibility, or economic desirability.

## Whitepaper

- [Read the whitepaper (PDF)](pqcud_whitepaper.pdf)
- [LaTeX source](main.tex)
- [Bibliography](references.bib)

The paper consists of two parts:

- **Part I — The Contingency Framework:** The residual ownership dilemma, levels of consensus, and the rationale for transparent contingency preparation.
- **Part II — Illustrative Technical Architectures:** Unified Bitcoin, multi-asset and vision-specific UTXO architectures, merged mining, and deterministic blockchain separation.

The illustrative architectures are neither exclusive nor necessarily optimal. They are starting points for research, not deployment-ready protocol specifications.

## Research and development

Proof-of-concept implementations will be developed incrementally to investigate the proposed mechanisms, identify practical limitations, and facilitate reproducible technical evaluation.

PQCUD does not prescribe a particular post-quantum migration mechanism, ownership policy, or technical implementation. Alternative architectures consistent with the framework are welcome.

This is independent research, not an official Bitcoin roadmap or a BIP. Discussion, technical criticism, and alternative proposals are welcome through the repository's Issues section.

## Prior work

[Bitcoin.xp: A Multi-View Architecture for Bitcoin's Post-Quantum Transition](https://github.com/braulioreyna/bitcoin-xp-whitepaper) introduced the multi-asset architecture presented as one possible realization of C2. PQCUD extends the scope of that work into a broader contingency framework.

## Citation

Reyna, B. (2026). *Post-Quantum Consensus Under Disagreement: A Contingency Framework for Bitcoin*. Version 1.0.
https://doi.org/10.5281/zenodo.24965427

Machine-readable citation metadata is available in [CITATION.cff](CITATION.cff).

## Contact

Braulio Reyna — [braulio.reyna.ai@gmail.com](mailto:braulio.reyna.ai@gmail.com)

---

*Bitcoin does not need to assume that consensus will fail. Neither should it assume that consensus will always succeed.*
