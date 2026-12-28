# Infinity fluxes, eccentric equatorial Kerr

High-order PN expansions for the energy and angular momentum radiated to infinity by eccentric, equatorial-orbit EMRIs in Kerr (2026)

This repository contains the post-Newtonian expansions of the orbit-averaged energy and angular momentum fluxes radiated to infinity by a small body on an eccentric, equatorial orbit about a Kerr black hole, through 10PN relative order. It supplements the paper

> J. C. Castillo, C. Munna, Z. Nasipak, J. D. Brown, and C. R. Evans, *Post-Newtonian expansion of the energy and angular momentum flux radiated to infinity: Eccentric-equatorial orbits about a Kerr black hole* (2026), [arXiv:2611.30437](https://arxiv.org/abs/2611.30437).

## The expansions
- The fluxes are written as

  ```math
  \left\langle \frac{dE}{dt} \right\rangle = \frac{32}{5}\left(\frac{\mu}{M}\right)^{2} (1-e^{2})^{3/2}\, p^{-5}\, \big[\,\dots\big],
  \qquad
  \left\langle \frac{dL_z}{dt} \right\rangle = \frac{32}{5}\,\frac{\mu^{2}}{M}\, (1-e^{2})^{3/2}\, p^{-7/2}\, \big[\,\dots\big],
  ```

  where each bracket is a series in $v = p^{-1/2}$, in powers of the spin $q = a/M$, and in powers of $\log p$.
- $p$ is the semi-latus rectum and $e$ the (Darwin) eccentricity. Retrograde orbits have $q < 0$.
- Almost all coefficient functions are series given to 20th order in eccentricity ($e^{20}$). The exceptions are the Schwarzschild tail functions at 1.5PN ($\varphi$) and 2.5PN ($\psi$) in the energy flux, which have been expanded to $e^{120}$, and some functions that reduce to closed-form expressions.
- Beyond polynomials in $q$, the spin dependence enters through $\kappa = \sqrt{1-q^{2}}$, $\log\kappa$, and the polygamma combinations

  ```math
  \Psi^{(r,\sigma)}(q) = \psi^{(r)}\!\left(1 + \frac{i\sigma q}{\kappa}\right) + \psi^{(r)}\!\left(1 - \frac{i\sigma q}{\kappa}\right),
  \qquad
  i\bar{\Psi}^{(r,\sigma)}(q) = \psi^{(r)}\!\left(1 + \frac{i\sigma q}{\kappa}\right) - \psi^{(r)}\!\left(1 - \frac{i\sigma q}{\kappa}\right),
  ```

  with $\sigma$ a positive integer.
- In the terms with no explicit power of $q$, the data use $\tilde{\Psi}^{(r,\sigma)} = \Psi^{(r,\sigma)} - 2\psi^{(r)}(1)$ (symbol `RePsiT`) and $\kappa - 1$ (symbol `kapM1`). Both vanish at $q = 0$, so **the q-independent terms of the series are exactly the Schwarzschild flux**.

## Files

| File | Contents | sha256 |
|---|---|---|
| `E_Flux_EccEq_PN_10_Inf_v2.txt` | energy flux series, through 10PN | `d0477cbbd4831d56d56a5452d22dc7d6eb5a9f33dd0116b0b3014976d889f1dc` |
| `L_Flux_EccEq_PN_10_Inf_v3.txt` | angular momentum flux series, through 10PN | `09caea9ed70605cc466ae808154a6efb9e7c1a082cd2ed5a2d819c94115e34c7` |
| `kerr-ecc-Teukolsky-fluxes-v3.txt` | numerical fluxes at infinity from Z. Nasipak's frequency-domain Teukolsky code, at q = 0.9 (prograde), p ≈ 10.95 and 52.32, e = 0.1–0.9, used for comparison | `dcf237a720bef56b8c2b2bae4dc7c7c79bae1c559d0b196c77ba2a5d7daf3fbd` |
| `ImportNotebook_v13.nb` | demonstration notebook (Mathematica) | `44d28627bcd77064d6779788f7f89544f68a50a49c900e77a774b97363986901` |
| `superseded/L_Flux_EccEq_PN_10_Inf_v2.txt` | earlier version of the angular momentum flux series | `d5e627d80122a56d11b779ae920cba824c80cb8747b6fb66da7d59a52bc24b1f` |

The notebook's hash applies to the file as downloaded; opening and re-saving it in Mathematica changes it.

## Versions
Version 3 of the angular momentum file replaced version 2 on 28 December 2026. Two terms changed, which are the $q^7$ term at 7.5PN and the $q^{10}$ term at 10PN. In version 2 they were series through $e^{20}$. In version 3 they are the closed forms in Eqs. (B7) and (B10) of the paper. The two versions agree through $e^{20}$, and all other terms are the same. The notebook shows how the closed forms follow from the series. The energy file has not changed and is still version 2. The old angular momentum file is in the folder `superseded`, and the tag `v1.0` marks the repository as it was before the change.

## Using the data
The series can be loaded with Mathematica's `Get[]`, giving the file's full path or first setting the working directory to the folder that holds the files, for example:

```mathematica
SetDirectory["/path/to/EMRIs-Kerr-Eccentric-Equatorial-Infinity-Fluxes"];
Get["E_Flux_EccEq_PN_10_Inf_v2.txt"]
```

`ImportNotebook_v13.nb` loads both series and checks the files' sha256. Keep it in the same folder as the data files: it finds them with `NotebookDirectory[]`. It then provides:
- functions for individual coefficients (`EFluxInfCoeff`, `LFluxInfCoeff`) and complete PN terms (`EFluxInfPNTerm`, `LFluxInfPNTerm`);
- the derivation of two closed forms from their series;
- the Schwarzschild parts and the spin parts;
- numerical evaluation of the total fluxes (`EdotInf`, `LdotInf`);
- a comparison with the Teukolsky-code fluxes.

## Checking the files
To confirm your copies match the table above, run `sha256sum *.txt *.nb superseded/*.txt` in a terminal (Linux; on macOS use `shasum -a 256`), or in Mathematica evaluate `FileHash["E_Flux_EccEq_PN_10_Inf_v2.txt", "SHA256", All, "HexString"]` for each file.

## How to cite
If you use these data, please cite the paper above. GitHub's **Cite this repository** button (in the About panel) gives the reference in BibTeX and APA formats.

## Licence
The contents of this repository are released under the [Creative Commons Attribution 4.0 International licence (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/): you may share and adapt them for any purpose, provided you give appropriate credit. See [`LICENSE`](LICENSE).
