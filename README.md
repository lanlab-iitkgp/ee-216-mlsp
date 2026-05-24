# EE 216 — Machine Learning for Signal Processing

Combined repo for the EE 216 MLSP course at IIT Indore. Consolidates the
Spring 2026 set (canonical) with the Spring 2025 external problem PDFs.

**Source folders (Drive):**
- `EE 216 2026` *(Spring 2026 — mostly PI; canonical version of overlapping files)*
- `EE 216 Machine Learning for Signal Processing` *(Spring 2025 — shared; PI's portion was NN + SVM, plus the external problem PDFs added separately)*

## Folder layout

```
ee-216-mlsp/
├── lectures/
│   ├── math_preliminaries.pdf
│   ├── svm_1_annotated.pdf                — identical in 2025 and 2026
│   ├── svm_dual_kernel.pdf                — identical in 2025 and 2026
│   ├── Neural Networks.pdf                — 2026 canonical (supersedes 2025 neuralNets_backprop.pdf)
│   ├── EM_slides.pdf
│   └── transformer_slides.pdf
├── problemsets/
│   ├── EM_problems.pdf
│   ├── bishop_ch12_solutions.pdf          — class-discussion solutions (policy clause 3)
│   └── external/                          — third-party in-class handouts
│       ├── Stanford_CS229_PS2_solution.pdf
│       ├── CMU_10701_F16_HW2.pdf
│       ├── Harvard_CS181_S17_HW3_SVM.pdf
│       └── Hildesheim_ML19W_tutorial07.pdf
└── quizzes/
    ├── Quiz1_MLSP.pdf
    └── Sol_Quiz1_MLSP.pdf
```

## Files skipped

### From Spring 2025 (co-prof's)
- ~~`Introduction, Linear and Logistic Regression.pdf`~~
- ~~`ML for Signal Processing_Part 2_Final.pdf`~~
- ~~`ML for Signal Processing_VK.pdf`~~ *(VK = co-prof initials)*

### From Spring 2026 (per PI directive)
- ~~`Differentiating Quadratic Form (Matrix Calculus).pdf`~~
- ~~`MLSP_2026.pdf, MLSP_Linear Regression and Logistic Regression.pdf`~~
- ~~`Bishop_DL.pdf`~~ — textbook (Bishop, Deep Learning) (policy)

### Student work (both years)
- ~~`Project_PPTs/` (2025, 24 groups)~~ and ~~`Project Presentations/` (2026, 22 groups, 11.7 GB)~~

## Notes — housekeeping 2026-05-24

1. **2025 + 2026 merged into one repo.** Same course, same instructor for the PI portion.
2. **Spring 2026 used as canonical** for every overlapping file (it's the more comprehensive set; PI's 2025 portion was smaller).
3. **2025 `svm_1_annotated.pdf` and `svm_dual_kernel.pdf` were byte-identical to 2026 versions** — no duplicate kept.
4. **2025 `neuralNets_backprop.pdf`** is a different (older?) version than 2026's `Neural Networks.pdf`; dropped in favour of the 2026 version. If you want both for archival, copy `neuralNets_backprop.pdf` from Drive back into this folder.
5. The 4 PDFs in `problemsets/external/` were added per PI's class-discussion list (Stanford CS229, CMU 10701, Harvard CS181, Hildesheim).
