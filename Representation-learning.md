## Representation learning

### Intro

Representation learning is the process of learning a new representation of the features that contributes the most information; usually this new representation is easier to digest for the 'main' model, for example when encoding periodic time features like day of week in a forecasting model. While it is related to feature extraction and feature reduction the aim is to automatically learn a suitable representation; this is why AutoEncoders show up in the literature about representation learning quite often.

There are numerous articles discussing feature dimension reduction in the context of time series forecasting like [Real-time Inflation Forecasting Using Non-linear Dimension Reduction Techniques](https://arxiv.org/pdf/2012.08155) that compares the forecasting results after applying techniques such as the linear space PCA, ISOMAP and autoencoders for the non-linear case.

[Convolutional Variational Autoencoders for Spectrogram Compression in Automatic Speech Recognition](https://arxiv.org/abs/2410.02560) focuses on feature compression in the frequency domain

<img height=50% width=50% src="https://github.com/user-attachments/assets/c7328a07-f2ff-46ac-b67f-6cd000296778" />


### Representation learning and mutual information

Representation learning arises from manual feature selection as proposed in this article, [https://doi.org/10.3390/app14051960](Time Series Feature Selection Method Based on Mutual Information).

<img height=50% width=50% src="https://github.com/user-attachments/assets/0e5c0742-e65c-4596-98b7-97459d59adda" />


While mutual information is by far not the only feature selection criterion, it ties in quite neatly with VAE since information preserving loss functions prevent the 'uninformative latent space' problem when the VAE decoder models the desired output distribution well quite independenty of the latent space (good ELBO, but useless).


### Mutual Information in VAEs

<img height=70% width=70% src="https://github.com/user-attachments/assets/1840e649-c6ea-454a-ab48-38ad9222cc94" />


### Maximizing Mutual Information with VAEs

Adding MMD loss between input features and latent space as third term to the VAE's objective helps to avoid the uninformative latent space problem. A straightforward implementation is shown in the following paper 

[https://arxiv.org/abs/2005.13953v1 ](VMI-VAE: Variational Mutual Information Maximization Framework for VAE With Discrete and Continuous Priors)



<img height=50% width=50% src="https://github.com/user-attachments/assets/4e23ba54-6cfa-4970-99ee-998121f15a15" />



#### InfoVAE: Information Maximizing Variational Autoencoders

provides a similar approach.

(https://arxiv.org/abs/1706.02262)[InfoVAE: Information Maximizing Variational Autoencoders]
Starting point for modifying the vanilla VAE loss function to make sure information between input and latent space is preserved.

For easier reading just visit https://ermongroup.github.io/blog/a-tutorial-on-mmd-variational-autoencoders/

Major difference between VMI-VAE (the stuff I've been using) and InfoVAE is that the latter makes use of kernelized 1st moment matching (based on the idea that matching all moments equates a match of the entire distribution). This replaces both terms, the KL divergence to the prior *and* the mutual information loss, so the overall loss functions is recon loss + MMD loss as below.
```
def compute_mmd(x, y):
    x_kernel = compute_kernel(x, x)  # Gaussian kernel
    y_kernel = compute_kernel(y, y)
    xy_kernel = compute_kernel(x, y)
    mmd = x_kernel.mean() + y_kernel.mean() - 2*xy_kernel.mean()
    return mmd
```
See also https://github.com/zacheberhart/Maximum-Mean-Discrepancy-Variational-Autoencoder for the full implementation


While VMI-VAE solve the first issue with vanilla VAE, uninformative latent code, I still observe the 2nd one, Variance overestimation in feature space. A high mutual information (MI) target causes the VMI-VAE to **massively overfit** and it's hard to tell a priori what a reasonable MI target should be. *Note*: I haven't tried InfoVAE yet.

The steps I've taken with mutual information maximization can be found [here](https://github.com/sedgewickmm18/notebooks-attic/blob/main/Mutual-information-representation-learning.ipynb). The original notebook had been published in kaggle under the Apache 2.0 license.


#### To be read

[https://arxiv.org/pdf/2303.16535](Nonlinear Independent Component Analysis for Principled Disentanglement in Unsupervised Deep Learning)

Code: https://www.cs.helsinki.fi/u/ahyvarin/software.shtml



### Feature compression and anomaly scoring

As mentioned on the main page feature compression bears some relationship to anomaly scoring.
<br>

The authors of this paper, [A flexible framework for anomaly Detection via dimensionality reduction](https://link.springer.com/article/10.1007/s00521-021-05839-5) propose an anomaly scoring process that makes use of feature dimension reduction. The idea is to run a clustering algorithm on the latent space to find prototypical elements (particular shapes of time series data or image classes like the MNist digits) as dimension reduction tends to reduce outliers. These prototypes then serve as cluster centroids in the *original space* and the anomaly score is computed by the minimal distance to these cluster centroids. (Think of KMeans clustering in the latent space)

<img height=50% width=50% src="https://github.com/user-attachments/assets/b64245ef-bb79-4f02-99cc-d59575b952b8" />


For code view [Drama](https://github.com/vafaei-ar/drama); good luck with Tensorflow v1.

### VAEs and Independent component analysis (ICA) 

The following article, [TSI: A Multi-View Representation Learning Approach for Time Series Forecasting](https://arxiv.org/abs/2409.19871) proposes a seemingly other approach to representation learning to improve forecasting accuracy

<img height=50% width=50% src="https://github.com/user-attachments/assets/5a7df26c-0dd3-4600-8490-52fa374cfc6b" />

The idea here is to combine good ol' Trend-Seasonality decomposition with independent component analysis, i.e. finding a statistically independent decomposition of the input features.

This decomposition along with trend and seasonality is implemented as 3 NNs as follows

<img height=50% width=50% src="https://github.com/user-attachments/assets/9e68ed8f-4e4e-4484-8a55-204a5170faa0" />

### References

[Time Series Feature Selection Method Based on Mutual Information](https://doi.org/10.3390/app14051960)
* dimensionaly of the first principal component in the paper is 1; this is likely wrong in our forecasting choice. Probabilistic PCA helps out here.
** the paper proposed to drop features with MI >= 0.95

[Mutual Information Variational Autoencoders and Its Application to Feature Extraction of Multivariate Time Series](DOI://10.1142/S0218001422550059)

[AutoMixer for Improved Multivariate Time-Series Forecasting on Business and IT Observability Data](https://arxiv.org/pdf/2310.20280) 
- the paper doesn’t state how to choose a suitable latent space dimension,
-  maybe we can replace the TTM decoder in a similar way as proposed for PatchTSMixer here

https://arxiv.org/pdf/1711.00464 “Fixing a Broken ELBO”
Code example adapted from https://www.kaggle.com/code/runway/mutual-information-representation-learning/notebook

#### Digression

Wasserstein based representation learning

https://arxiv.org/pdf/1903.11780 Wasserstein Dependency Measure for Representation Learning