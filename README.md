# Fixed-Depth Lucas Primality Testing with Near-MR Soundness

This repository contains the mathematical and theoretical artifacts for our paper. It provides comprehensive SageMath scripts and Jupyter notebooks designed to empirically verify the theoretical bounds, parameter-search distributions, integer programming optimizations, and comparative soundness analyses underlying our proposed tests.

> **Note:** The C-language implementations, OpenSSL benchmarks, and side-channel leakage assessments (dudect) are hosted in a separate repository. This repository is dedicated strictly to theoretical and empirical verification.

## 1. Environment & Prerequisites

To execute the verification scripts successfully, please ensure your environment meets the following requirements:
* **SageMath Version:** 10.0+ (Tested on SageMath 10.7)
* **Required Tools:** Jupyter Notebook (bundled with SageMath) or the SageMath Interactive Shell.

## 2. Artifact Contents

### A. Notebook: `PrimalityTest-Vtest.ipynb`

* **Theorem Verification (Soundness Bounds):** 
  Verifies the exact cardinality formulas for the false-witness sets ($|SL(D,n)|$, $|TSL(D,n)|$) and the total parameter space ($|\mathcal{Z}(D,n)|$). It validates that theoretical predictions match empirical counts obtained by exhaustive search over composite candidates.
* **Empirical Distribution of Parameter $D$ Search Depth:** 
  Evaluates the efficiency and geometric decay of the fixed-iteration search for parameter $D$ (where $(\frac{-D}{n}) = -1$) across massive datasets of prime candidates.
* **Optimal Parameter Selection via Integer Programming:** 
  Implements the Bivariate Integer Linear Programming (ILP) solver (**Algorithm OptParam**) to compute the optimal mix of stronger rounds ($I_{SL}$ or $I_{SS}$) and trace rounds ($I_{TSL}$) under target security levels (e.g., $\kappa = 128, 192, 256$).

### B. Script: `compare_miller_lucas.sage` (Soundness Error Comparison)

* **Objective:** Reproduces the empirical experiments reported in **Section 4.2 (Tables 3 and 4)**.
* **Method:** Uses segmented factorization (`segmentedFactorOdd`) across odd nonsquare composites $3 < n < 10^9$ with $p_{\min}(n) > 101$ to conduct pairwise soundness error comparisons between the Miller–Rabin test and our proposed tests (**FDLucas** and **FDTrLucas**).
* **Reference:** For the complete comparison between the Miller–Rabin test and our implementations, please refer to this file.

## 3. Execution Instructions

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/primalitytest1-hash/natively-branchless-primality.git](https://github.com/primalitytest1-hash/natively-branchless-primality.git)
   cd natively-branchless-primality