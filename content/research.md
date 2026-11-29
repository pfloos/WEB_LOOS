---
title: "Research"
description: "Green's function methods, accurate excited states, and electron correlation: research, funded projects, open software, and reference data from the Loos group."
draft: false
aliases:
  - /funding/
---

{{< research >}}

We develop electronic-structure methods to understand **electronic excitations and electron correlation in molecules**. Our research combines Green's function theory, coupled-cluster methods, and selected configuration interaction, with an emphasis on reliable predictions, physically transparent approximations, and openly available software and reference data.

Based in the [Laboratoire de Chimie et Physique Quantiques](https://www.lcpq.ups-tlse.fr/) (LCPQ, CNRS), Toulouse, we bring together ideas from quantum chemistry and many-body physics to connect methodological developments with molecular spectroscopy and photochemistry.

<nav class="research-nav" aria-label="On this page">
<a href="#research-themes">Research themes</a>
<a href="#current-projects">Current projects</a>
<a href="#pterosor">ERC PTEROSOR</a>
<a href="#software-and-data">Software &amp; data</a>
<a href="#support">Support</a>
</nav>

## Research themes

### Green's functions and electronic excitations

How does a molecule respond when an electron is added or removed, or when it absorbs light? Green's functions provide a common language for these processes, connecting molecular electronic structure to ionisation energies, electron affinities, optical excitations, and photoemission spectra.

We develop and assess the *GW* approximation and the Bethe–Salpeter equation (BSE), and explore approaches beyond these frameworks through vertex corrections, alternative scattering channels, and parquet and Faddeev methods. A central goal is to understand their connections with coupled-cluster theory and use those connections to construct better approximations. We also work on regularisation and self-consistency to make calculations more robust, and on analytic derivatives to extend these methods from vertical spectra to molecular structures and dynamics.

**Selected reading:** [GW and extended coupled cluster]({{< resource-url "pub/159.pdf" >}}) · [Similarity renormalisation group regularisation]({{< resource-url "pub/124.pdf" >}}) · [Parquet theory for molecules]({{< resource-url "pub/156.pdf" >}}) · [Analytic GW gradients]({{< resource-url "pub/158.pdf" >}})

### Accurate excited states and reference data

Reliable reference calculations are essential for understanding where an approximate method succeeds and where it fails. We combine selected configuration interaction and high-order coupled-cluster theory to approach the full configuration-interaction limit and establish accurate excitation energies and properties.

Our benchmarks cover a broad range of electronic states, including valence, Rydberg, charge-transfer, and double excitations, as well as ionised states and satellite transitions. Beyond energies, we investigate properties such as dipole moments and oscillator strengths. The resulting reference data are distributed through **QUESTDB**, providing a common basis for assessing existing methods and guiding new developments.

**Explore:** [QUESTDB](https://pfloos.github.io/QUESTDB/) · [Reference ionisation and satellite energies]({{< resource-url "pub/140.pdf" >}})

### Electron correlation beyond standard approximations

Strong correlation and electronic resonances challenge the usual picture of independent electrons moving in an effective potential. We investigate how multireference wave functions, quasiparticles, and embedding approaches can be combined to retain both quantitative accuracy and a useful physical interpretation.

Complementary work explores non-Hermitian electronic-structure theory: complex-valued Hamiltonians, exceptional points, and analytic continuation provide tools for understanding the connections between electronic states and the convergence of perturbation theory. Together, these directions address situations in which a single-reference or purely quasiparticle description becomes insufficient.

**Selected reading:** [Exceptional points and perturbation theory]({{< resource-url "pub/99.pdf" >}}) · [Our publications]({{< relref "/publications" >}})

## Current projects

### BSE-NAMD — Green's functions for photochemistry

**NanoX · 2026 call · Coordinator: Pierre-François Loos, LCPQ**

*Bethe–Salpeter Equation for Non-Adiabatic Molecular Dynamics*

BSE-NAMD aims to bring Green's function methods to photochemistry by developing the derivatives needed to follow molecular motion after photoexcitation. Building on our work on analytic energy derivatives, we seek to develop and implement gradients, Hessians, and nonadiabatic couplings within the *GW*/BSE framework.

These quantities open the way to excited-state geometry optimisation, vibrational frequencies, and the description of transitions between electronic states. The longer-term objective is to enable nonadiabatic molecular dynamics with methods that offer an attractive balance between accuracy and computational cost.

**Related work:** [Analytic GW gradients]({{< resource-url "pub/158.pdf" >}})

### GEIST — Understanding photoemission satellites

**NanoX · 2025 call · LPT–LCPQ collaboration**

*Ghost Embedding Improving Satellite Transitions*

Satellite peaks in photoemission spectra reveal electron correlation beyond the simplest quasiparticle picture. GEIST investigates their description using **ghost Gutzwiller embedding**, which represents a correlated system through an auxiliary quasiparticle model in an enlarged space.

The project combines accurate molecular reference spectra with the development of coupled-cluster solvers for the embedding problem. We aim to establish the strengths and limitations of the approach and improve its accuracy and applicability, connecting methods from molecular quantum chemistry with questions in correlated materials.

**Coordinator:** Carlos Mejuto-Zaera (LPT). **LCPQ lead:** Pierre-François Loos.

**Related work:** [Reference energies for valence ionisations and satellite transitions]({{< resource-url "pub/140.pdf" >}})

### CARES — Chemically accurate excited states

**ANR · 2025 call · CEISAM–LCPQ collaboration**

*Chemically-AccuRate Excited States*

CARES aims to provide consistent, chemically accurate reference energies and properties for electronically excited states, and to make them freely accessible. The project combines the development of selected configuration-interaction algorithms with the extension of reference datasets to new molecules, states, and properties.

In Toulouse, our contribution focuses on selected-CI developments and reference calculations, in collaboration with Anthony Scemama and Martial Boggio-Pasqua. Together with the Nantes team, we will use these data to assess a broad range of electronic-structure methods and develop accessible interfaces for exploring and downloading the results.

**Coordinator:** Denis Jacquemin (CEISAM, Nantes). **LCPQ lead:** Pierre-François Loos.

**Explore:** [QUESTDB](https://pfloos.github.io/QUESTDB/) · [Quantum Package](https://quantum-package.github.io/qp2/)

## ERC PTEROSOR {#pterosor}

**Completed · ERC Consolidator Grant No. 863481 · June 2020–November 2025**

*PT-symmetric electronic structure theory*

PTEROSOR explored the use of non-Hermitian Hamiltonians and analytic continuation to understand and connect ground and excited electronic states. Its central idea was to move beyond a strictly real-parameter description and examine how electronic states meet at exceptional points in the complex plane.

This research helped clarify the role of exceptional points in electronic-structure theory and the convergence of perturbation expansions. During the grant, our programme also developed robust Green's function approaches and new connections between many-body perturbation theory and coupled-cluster methods. These directions continue in the group's current work.

**Representative work:**

- [Perturbation theory in the complex plane: exceptional points and where to find them]({{< resource-url "pub/99.pdf" >}})
- [Unphysical discontinuities, intruder states and regularisation in GW methods]({{< resource-url "pub/112.pdf" >}})
- [A similarity renormalisation group approach to Green's function methods]({{< resource-url "pub/124.pdf" >}})

[Official project record](https://cordis.europa.eu/project/id/863481) · [All publications]({{< relref "/publications" >}})

## Software and data

We make our methods and reference calculations available through open software and datasets.

- **[QuAcK](https://pfloos.github.io/QuAcK/)** — a platform for developing and testing electronic-structure methods, including Green's function and excited-state approaches. [Source code](https://github.com/pfloos/QuAcK).
- **[Quantum Package](https://quantum-package.github.io/qp2/)** — an open-source quantum-chemistry package for selected configuration interaction and highly accurate reference calculations. [Source code](https://github.com/QuantumPackage/qp2).
- **[QUESTDB](https://pfloos.github.io/QUESTDB/)** — reference electronic excitation and ionisation data, with tools for exploration, comparison, and download. [Data repository](https://github.com/pfloos/QUESTDB).

## Funding and support {#support}

Our research has received support from the **European Research Council**, **CNRS**, **ANR**, and **NanoX**. The current funded projects are described above.

PTEROSOR received funding from the European Research Council under the European Union's Horizon 2020 research and innovation programme (grant agreement No. **863481**). Our work on multireference quasiparticles received support from the CNRS **80|Prime** programme and from NanoX through grant **ANR-17-EURE-0009**, within the *Programme des Investissements d'Avenir*.

We also acknowledge the institutional and local support of **LCPQ**, **Université Paul Sabatier**, **FERMI**, and **NEXT**, and the computing resources provided by **CALMIP**.

<div class="research-support" aria-label="Funding bodies and institutional support">
<img src="{{< resource-url "img/ERC.jpg" >}}" alt="European Research Council" loading="lazy" width="140">
<img src="{{< resource-url "img/CNRS.png" >}}" alt="CNRS" loading="lazy" width="100">
<img src="{{< resource-url "img/NanoX.jpg" >}}" alt="NanoX" loading="lazy" width="140">
<img src="{{< resource-url "img/LCPQ.png" >}}" alt="LCPQ" loading="lazy" width="150">
<img src="{{< resource-url "img/UPS.png" >}}" alt="Université Paul Sabatier" loading="lazy" width="150">
<img src="{{< resource-url "img/FERMI.png" >}}" alt="FERMI" loading="lazy" width="130">
<img src="{{< resource-url "img/NEXT.jpg" >}}" alt="NEXT" loading="lazy" width="130">
</div>

## Earlier projects and research

### Multireference quasiparticles

Supported by CNRS 80|Prime and NanoX, this project brought together multireference wave functions from quantum chemistry and quasiparticle descriptions from condensed-matter physics to address strong electron correlation. It forms part of the broader effort to connect these complementary descriptions of electronic structure.

### Habilitation and PhD

Earlier work includes exactly and quasi-exactly solvable two-electron models, uniform electron gases and density functionals, many-electron integrals, and QM/MM approaches to excited states in macromolecules.

- **Habilitation**, defended on 25 January 2018: [Functionals, Integrals, Spheres & Cusps]({{< resource-url "pub/HDR.pdf" >}}) · [Defence slides]({{< resource-url "pub/slides-hdr.pdf" >}})
- **PhD**, defended on 13 June 2008: [Multilevel quantum-chemistry methods for electronic states in macromolecular systems]({{< resource-url "pub/thesis.pdf" >}}) · [Defence slides]({{< resource-url "pub/slides-thesis.pdf" >}})

{{< /research >}}
