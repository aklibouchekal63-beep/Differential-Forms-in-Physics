# Differential Forms in Physics

A collection of self-contained expository notes introducing the differential-geometric formulation of core areas of theoretical physics. The goal of this series is to bridge physical intuition and mathematical rigor, showing how classical frameworks—such as vector calculus, electromagnetism, and Hamiltonian mechanics—emerge naturally from exterior calculus and symplectic geometry.

> **Language note:** The lecture notes are currently written in **Spanish** and typeset in LaTeX.

## Contents

| # | Topic | Key Concepts | Document |
| :-: | :--- | :--- | :---: |
| **01** | **A Geometric Approach to Differential Forms** | Smooth manifolds, tangent and cotangent spaces ($T_p M$, $T_p^* M$), 1-forms, wedge product, Grassmann exterior algebra $\Lambda(\mathbb{R}^n)$, and differential form fields. | [PDF (ES)](./pdf/01_formas_diferenciales.pdf) |
| **02** | **Exterior Calculus, Vector Identities, and Electromagnetism** | Exterior derivative ($d^2 = 0$), Hodge star operator ($\star$), unification of gradient, curl, and divergence, covariant Maxwell's equations ($dF = 0$, $d{\star}F = J$), electromagnetic 1-form potential $A$, and an introduction to gauge invariance. | [PDF (ES)](./pdf/02_operadores_y_maxwell.pdf) |
| **03** | **A First Geometric Approach to Hamiltonian Mechanics** | Introductory overview of tangent and cotangent bundles ($TM$, $T^*M$), canonical momenta as 1-forms, Liouville 1-form, Poincaré symplectic 2-form ($\omega = dp_i \wedge dq^i$), canonical transformations via pullbacks, and coordinate-free Hamilton's equations ($i_X \omega = -dH$). | [PDF (ES)](./pdf/03_mecanica_hamiltoniana.pdf) |

> **Going deeper into Hamiltonian Mechanics:** Note **03** is intended strictly as a conceptual **first approach** to the geometric formulation of classical mechanics. For a deeper and more rigorous treatment of symplectic manifolds, Hamiltonian flows, and geometric mechanics, please consult the dedicated [Symplectic Mechanics](https://github.com/aklibouchekal63-beep/symplectic-mechanics) repository.

## Motivation

In theoretical physics, differential forms are often introduced as purely formal integration symbols. These notes focus on their underlying geometric meaning:
- Replacing coordinate-dependent vector identities with diffeomorphism-invariant exterior calculus.
- Highlighting the structural role of differential forms in gauge theories and field-strength tensors.
- Providing an accessible first approach to classical phase space on the cotangent bundle via symplectic geometry.

## Planned Additions

Future notes in this series aim to extend these constructions toward:
- Fiber bundles, connections, and curvature in Yang–Mills gauge theories.
- Cartan's moving-frame formalism (tetrads, spin connection, torsion) in General Relativity and metric-affine gravity.
