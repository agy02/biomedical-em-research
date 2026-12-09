# Biomedical EM Research

This repository supports reproducible computational electromagnetic research into wave propagation and scattering in lossy, heterogeneous biological media.

## Project A

How does an embedded metallic object change the electromagnetic response of a multilayer tissue model across frequency? The planned study starts with a tissue-only reference so that reflection at tissue interfaces can be distinguished from the change introduced by the object.

| Status | Scope |
| --- | --- |
| Prior analytical work documented in the Project A note | Complex permittivity, loss tangent, attenuation and phase constants, penetration depth, intrinsic impedance, interface reflection and transmission, and initial multilayer calculations. |
| Repository version 0.1.0 | Directory structure and research instructions. Recovery and reproduction of the earlier calculations are pending. |
| Planned work | Establish analytical benchmarks, compare them with numerical models, then investigate metallic-object scattering and frequency selection. The research gap and hypothesis remain open. |

## First reproducible study

Recover a homogeneous-medium calculation in MATLAB or Python. For fields varying as $e^{j\omega t-\gamma z}$, use $\gamma=\alpha+j\beta$. Report attenuation in Np/m, phase constant in rad/m and field-amplitude penetration depth $1/\alpha$ in metres. Document the material parameters, run command and software version. Check the lossless limit before extending to a planar interface and comparing its reflection coefficient with a COMSOL or HFSS solution at the same reference plane.

## Repository map

| Directory | Contents |
| --- | --- |
| [matlab/](matlab/README.md) | MATLAB analytical models |
| [python/](python/README.md) | Python implementations and analysis |
| [notebooks/](notebooks/README.md) | Executable exploratory studies |
| [simulations/](simulations/README.md) | Numerical model definitions |
| [data/](data/README.md) | Inputs and provenance |
| [results/](results/README.md) | Generated figures and tables |
| [validation/](validation/README.md) | Benchmarks and comparison criteria |
| [docs/](docs/README.md) | Derivations and reproduction instructions |

## Tissue dielectric properties

The Gabriel literature notes identify two complementary sources for Project A. Part II reports measurements over 10 Hz to 20 GHz. Part III describes parametric dielectric spectra and is a candidate source for dispersive material models. Implementation and validation of those models are pending.

- S. Gabriel, R. W. Lau and C. Gabriel (1996). The dielectric properties of biological tissues. Part II, measurements in the frequency range 10 Hz to 20 GHz. *Physics in Medicine and Biology* 41, 2251–2269. [DOI](https://doi.org/10.1088/0031-9155/41/11/002)
- S. Gabriel, R. W. Lau and C. Gabriel (1996). The dielectric properties of biological tissues. Part III, parametric models for the dielectric spectrum of tissues. *Physics in Medicine and Biology* 41, 2271–2293. [DOI](https://doi.org/10.1088/0031-9155/41/11/003)
