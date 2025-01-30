## Anomaly score threshold selection

### Introduction
For a exhaustive discussion on threshold selection please see [pythresh](https://pythresh.readthedocs.io/en/latest/index.html). This package implements a large set of threshold selection strategies along with full references and some benchmarks for comparison.

<img height=50% width=50% src="https://github.com/user-attachments/assets/2b7e0465-66f2-4d9d-af29-0c5c30c5efe6"/>


<br>

[Comparing Threshold Selection Methods for Network Anomaly Detection](https://ieeexplore.ieee.org/document/10659855) discusses most of the anomaly score threshold selection approaches in the context of intrusion detection. There is a strong overlap between methods implemented by pythresh and those discussed here.



<br>
To adopt a different, unfamiliar point of view of anomaly scores and contamination factors, I recommend the following paper, [Estimating the Contamination Factor’s Distribution in Unsupervised Anomaly Detection](https://arxiv.org/pdf/2210.10487). Here the authors depart from the anomaly scores under set of anomaly scorers and employ Dirichlet Process Gaussian Mixture Model (DPGMM) to estimate the contamination factor's distribution.


### Extreme value analysis and anomaly score thresholds

The Generalized Pareto distribution (GPD) is the limiting form of the exceedance probability distribution. This is the base of the peaks-over-threshold (POT) method to determine a suitable threshold as below

<img height=30% width=30% src="https://github.com/user-attachments/assets/7d4a5d35-0787-40f9-b05b-ec1521d5540a"/>


<br>
<sub>
From 

[Time Series Anomaly Detection with Adversarial Reconstruction Networks](https://shenghua-liu.github.io/papers/tkde2022-beatgan.pdf)
</sub>

POT and its streaming alternatives SPOT and DSPOT (with drift) are implemented in the [peak-over-threshold repo](https://github.com/cbhua/peak-over-threshold).

For a detailed description of the anomaly scoring and thresholding process including how to fit the Generalized Pareto distribution efficiently using Grimshaw's trick, please see [Anomaly Detection in Streams with Extreme Value Theory](https://hal.science/hal-01640325/document)
