
# Neon-Sparks

### Independent Research & Software Development

Exploring computational mathematics, high-performance computing,
artificial intelligence and creative software.

My interests include discovering mathematical patterns, developing
efficient algorithms, testing unconventional ideas and pushing
the limits of consumer hardware.

---

## Research Highlights

| Achievement | Result |
|---|---|
| Largest proven spiral prime | 60,448 digits |
| Largest proven twin primes | 10,000 digits each |
| 10,000-digit twin-prime hunt | Three pairs in 8.3 hours |
| Highest quadratic twin constant | C2 = 27.07605 |
| Quadratic twin multiplier dataset | 1–75 digits |
| Single quadratic research | Up to 183-digit constants |

All results were obtained using one desktop PC.

## Mathematical Research

### [Spiral Prime Research](https://github.com/Neon-Sparks/prime-rich-polynomials)

Large prime generation using Gaussian integers and
elliptic-curve primality proofs.

- Formula: N(z) = |z^L − i|²
- Largest proven prime: 60,448 digits.
- GPU-accelerated searching and sieving.
- Independently checkable primality certificates.
- Research papers, experimental records and source code.

### [Prime-Rich Quadratics](https://github.com/Neon-Sparks/prime-rich-quadratics)

[![DOI](https://img.shields.io/badge/DOI-10.6084%2Fm9.figshare.35251894-blue)](https://doi.org/10.6084/m9.figshare.35251894)


Optimising the prime-generating polynomial n² + n + A
using the Hardy–Littlewood constant.

- Systematic GPU searches by decimal digit length.
- Comparisons with previously published results.
- Class-number calculations and conditional bounds.
- Reproducible datasets and research papers.

### [Twin-Prime-Rich Quadratics](https://github.com/Neon-Sparks/Twin-Prime-Rich-Quadratics)

[![DOI](https://img.shields.io/badge/DOI-10.6084%2Fm9.figshare.35259961-blue)](https://doi.org/10.6084/m9.figshare.35259961)


Optimising simultaneous primality in the polynomial pair:

- n² + n + A
- n² + n + A + 2

Includes results for every size of A from 1 to 75 digits,
theoretical density calculations and experimental verification.

### [Twin Prime Constants — kn² ± 1](https://github.com/Neon-Sparks/Twin-Prime-Constants-kn2)

[![DOI](https://img.shields.io/badge/DOI-10.6084%2Fm9.figshare.35260108-blue)](https://doi.org/10.6084/m9.figshare.35260108)


Research into squarefree multipliers that maximise
the Bateman–Horn twin-prime constant.

- Best-found multipliers from 1 to 75 digits.
- Highest reported C2: 27.07605.
- All 75 winning multipliers proven squarefree.
- Conditional mathematical verification.
- Investigation of the relationship between prime density
  and computational search performance.

---

## High-Performance Computing

### [KT — Twin Prime Search](https://github.com/Neon-Sparks/kt-twin-prime-search)

A high-performance Rust engine for finding and proving
large twin primes of the form K·2^m ± 1.

Features:

- Adaptive deep sieving.
- Custom FFT arithmetic.
- SIMD-batched primality testing.
- AVX2 and AVX-512 optimisation.
- Special-form Montgomery reduction.
- Gerbicz error checking.
- Lucas–Lehmer–Riesel and Proth primality proofs.
- Independent certificate verification.
- Checkpointing and resumable searches.

### Measured Results

| Prime size | Proven pairs | Total search time |
|---|---:|---:|
| 5,000 digits | 3 | 71 minutes |
| 10,000 digits | 3 | 8.3 hours |

The project includes direct comparisons with established
software such as PFGW and PRST, documenting both performance
improvements and current limitations.

Development is ongoing.

---

## AI & Creative Software

### [Neons Style Explorer](https://github.com/Neon-Sparks/ComfyUI-NeonsStyleExplorer)

A collection of custom nodes for ComfyUI.

- Image-generation style catalogs.
- Visual style browsing and previews.
- LoRA and checkpoint explorers.
- Automated gallery generation.
- Custom styles and model-specific catalogs.

### [Neon Sparks Draw](https://github.com/Neon-Sparks/NeonDraw.github.io)

A browser-based painting and photo-editing application.

- Layered image editing.
- Digital painting and custom brushes.
- GPU-accelerated effects.
- AI-assisted editing.
- Animation and vector tools.
- Photoshop and other image-format support.
- Local and offline operation.

[Launch Neon Sparks Draw](https://neon-sparks.github.io/NeonDraw.github.io/)

---

## Technologies

Rust · Python · C++ · JavaScript · CUDA · WebGL2
· GMP · FFT · SIMD · AVX2 · AVX-512

## Research Hardware

- Intel Core i5-11400F — 6 cores / 12 threads
- NVIDIA GeForce RTX 4070

## Research Philosophy

- Challenge assumptions through experimentation.
- Record predictions before testing.
- Publish successful and unsuccessful results.
- Distinguish conjectures from mathematical proofs.
- Make results reproducible and independently verifiable.
- Explore what can be achieved on consumer hardware.

Research and software development are AI-assisted.
Mathematical novelty is not assumed, and the research
has not undergone formal academic peer review.

Independent verification, constructive criticism and
collaboration are welcome.

---

[View all repositories](https://github.com/Neon-Sparks?tab=repositories)
