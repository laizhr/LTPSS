# Linear Trading Position with Sparse Spectrum

This repository contains the supplementary material and code for the following paper:

Zhao-Rong Lai, Haisheng Yang*, "Linear Trading Position with Sparse Spectrum", the 34rd International Joint Conference on Artificial Intelligence (IJCAI, main track), 2025.

`LTPSS_arxiv.pdf` is the entire conference paper including supplementary materials. Please read this file directly to better understand the whole content of this paper.

For the first three principal portfolios in Table 4, the individual mean returns implied by Figure 3 are (0.002028, 0.003055, −0.000944) for MSCI and (−0.000451, 0.000262, 0.001421) for FOF.

Usage: 

1. Load return data from `25_Size_BM_1963.mat` and Fama-French five factors from `ff5daily.mat`.

2. Run `main.m` to get the results.

For any usage of the provided data sets, we strongly suggest citing the corresponding original papers or URLs.

`25_Size_BM_1963.mat` and `ff5daily.mat`: Bryan Kelly, Semyon Malamud, and Lasse Heje Pedersen. Principal portfolios. The Journal of Finance, 78(1):347–387, 2023.

Moreover, these data sets are built upon the Kenneth R. French’s Data Library: http://mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html.
