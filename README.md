# Effective classification of simultaneous Galois images and elliptic torsion in prescribed degree

[**Ziqian Wang**](https://orcid.org/0009-0008-0082-2502) · Xiamen University

**Research preprint · 20 December 2026 · 20 pages**

[Read the paper (PDF)](Mazur-Program-B.pdf) · [Download the standalone LaTeX source](Mazur-Program-B.tex)

Submitted to Hexagon on 20 December 2026 as **hexagon:2612.04852**. The paper and its LaTeX source are distributed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

Fix a number field $k$, a positive integer $d$, and a finite set of primes $S$.
Which simultaneous $S$-adic images arise from non-CM elliptic curves over fields $F$ of degree exactly $d$ over $k$?
The manuscript studies this finite-set version of Mazur’s Program B together with the classification of full rational torsion groups.

## Results and scope

| Result | Output | Proof |
| --- | --- | --- |
| Theorem 1.1 | Joint images up to conjugacy, the least common level and the maximal realized index for non-CM curves | [Section 6](Mazur-Program-B.pdf#page=16) |
| Theorem 1.2 | Exact finite-level images for all curves, including the exceptional invariants 0 and 1728, and effective eventual periodicity in the degree | [Sections 4–5](Mazur-Program-B.pdf#page=11) |
| Theorem 1.3 | Full torsion groups in prescribed degree and the subset realized by infinitely many geometric isomorphism classes | [Section 7](Mazur-Program-B.pdf#page=17) |

The key step is a decision procedure for closed points on a curve that admit no lift over their residue fields to any of a finite list of covers. It distinguishes containment in a subgroup from equality with that subgroup. The same procedure gives an application to isolated closed points in [Corollary 3.4](Mazur-Program-B.pdf#page=10).

## Arithmetic inputs and verification status

The arguments use two external preprint results in the precise forms **(S)** and **(V)** on [page 2](Mazur-Program-B.pdf#page=2).

- [Finiteness of Tate–Shafarevich groups of abelian varieties over number fields, Theorem 1.1](https://github.com/openai/math/blob/25d68c071b4859f800ddbe07a3d51f37830104d2/preprints/Finiteness-of-Tate-Shafarevich-groups-of-abelian-varieties-over-number-fields-December-19-2026/build/main.tex#L176-L179)
- [Vojta’s conjecture and strong Bombieri–Lang, Theorem A](https://github.com/openai/math/blob/25d68c071b4859f800ddbe07a3d51f37830104d2/preprints/Vojtas-conjecture-and-strong-Bombieri-Lang-December-11-2026/build/main.tex#L254-L284)

The classifications are algorithms in the sense of computability. The manuscript does not supply a software implementation, practical running-time bounds or numerical tables for arbitrary degrees. The simultaneous classification concerns a finite set of primes.

The mathematical arguments and exposition were developed primarily using OpenAI Codex. The contributor reports having checked and understood parts of the work. The manuscript is a preprint. Its new arguments have not been independently peer-reviewed or formalized in Lean. Successful typesetting checks the document build only.

## Build

Run pdfLaTeX three times from this directory to resolve the table of contents and cross-references.

```sh
pdflatex -interaction=nonstopmode -halt-on-error Mazur-Program-B.tex
pdflatex -interaction=nonstopmode -halt-on-error Mazur-Program-B.tex
pdflatex -interaction=nonstopmode -halt-on-error Mazur-Program-B.tex
```

The bibliography is included in the source. The Tate–Shafarevich symbol uses the Washington Cyrillic font `wncyr10`.
