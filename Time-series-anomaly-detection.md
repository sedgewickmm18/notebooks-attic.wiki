Welcome !

This wiki is all about time series handling with a focus on anomaly scoring. It is, however, more a collection of unordered things (and thoughts). There are lots of overview articles, among them

* (http://vldb.org/pvldb/vol15/p1779-wenig.pdf)[Anomaly Detection in Time Series: A Comprehensive Evaluation]
* [Online model-based anomaly detection in multivariate time series: Taxonomy, survey, research challenges and future directions](https://doi.org/10.1016/j.engappai.2024.109323)

numerous anomaly scoring benchmarks with implementation of various time series anomaly scorers.

* [2023 - TimeSeriesBench: An Industrial-Grade Benchmark for Time Series Anomaly Detection](https://arxiv.org/abs/2402.10802)
* [2024 - Deep Learning for Time Series Anomaly Detection: A Survey](https://dl.acm.org/doi/10.1145/3691338)
* [2024 - The Elephant in the Room: Towards A Reliable Time-Series Anomaly Detection Benchmark](https://openreview.net/pdf?id=R6kJtWsTGy) its [web page](https://thedatumorg.github.io/TSB-AD/)

and a single, still unfinished book, [weird](https://otexts.com/weird).



### Overview

Applying the terminology as below

<img height=50% width=50% src="https://github.com/user-attachments/assets/71c95b6e-3aa6-458c-b71c-9d4ede1ce785"/>


we investigate suitable unsupervised or semi-supervised anomaly scoring methods.

### Trained anomaly scorers

Online anomaly scoring methods using historic data, i.e. with an explicit training phase, can be grouped into 4 main approaches

<img height=8% width=8% src="https://github.com/user-attachments/assets/17e94f62-291e-4a1c-bede-1c1867d390e8" />


Since we attempt to base anomaly scoring on foundational models for time series forecasting, namely TinyTimeMixers and its successors, this preferred approach falls under predictive methods. As a result we have to

* deal with input features from imputation and scaling up to [representation learning](https://github.com/sedgewickmm18/notebooks-asset/wiki/Representation-learning)
* turn the error, forecasted vs. actual, into anomaly scores.

<br>

There is a growing section on representation learning, resp. feature compression inspired by IBM Research's [AutoMixer](https://doi.org/10.1609/aaai.v38i21.30336). 
<br>
For interpreting the forecasting error we can resort to plain statistics based approaches or using EWMA to compute an acceptable error window - see [Telemanom](https://arxiv.org/abs/1802.04431) - up to extreme value analysis. There is extensive literature on [Anomaly score threshold selection](https://github.ibm.com/Asset-Management-AI/maximo-asset-monitor/wiki/Anomaly-score-threshold-selection)

<br>

Conformal prediction, i.e. finding suitable bounded prediction intervals with a small probability for a prediction to exceed the bounds 
$`P \{F(X_{n+1}) \in I_{n, \alpha}(X_{n+1}) \} \geq 1 - \alpha`$
serves as alternative, yet computationally heavy approach.

<br>

Feature compression by itself can act as anomaly scorer based on the reconstruction error. Depending on the approach chosen for feature compression, they count as reconstructive or generative models. Plain AutoEncoders count as reconstructive models, while VAEs fall into the  generative model category. Vanilla AutoEncoders tend to be sensitive to noise, so VAEs are generally preferred for representation learning, see [Recent Advances in Autoencoder-Based Representation Learning](https://arxiv.org/pdf/1812.05069) and [Evaluating the Unsupervised Learning of Disentangled Representations](https://research.google/blog/evaluating-the-unsupervised-learning-of-disentangled-representations/). BTW, recent means >5 years old ;-)  

Full blown VAE based anomaly scorers, however, need to take temporality into account, though, which is not required for feature compression.
For examples of reconstruction based anomaly scorers see:
* **OmniAnomaly**, resp. [Robust Anomaly Detection for Multivariate Time Series through Stochastic Recurrent Neural Network] doi:10.1145/3292500.3330672), 
* **Donut**, resp. [Unsupervised Anomaly Detection via Variational Auto-Encoder for Seasonal KPIs in Web Applications](https://arxiv.org/pdf/1802.03903) where sliding windows over univariate data "adds" temporality and 
* [Anomaly Detection of Time Series With Smoothness-Inducing Sequential Variational Auto-Encoder](https://arxiv.org/abs/2102.01331) where the authors propose to use GRUs for encoder and decoder and to select a suitable smoothness inducing prior.

<br>

<img height=50% width=50% src="https://github.com/user-attachments/assets/be74f5c5-788d-4336-8282-03537616b986" />


<br>
<br>

For a longer discussion about the balance between data compression (as opposed to feature compression) and anomaly scoring in network management, see [Deep Learning-Based Adaptive Compression and Anomaly Detection for Smart B5G Use Cases Operation](https://doi.org/10.3390/s23021043).

In our case it suffices to "keep an eye" on the reconstruction error to avoid feature compression issues from impacting forecasting.
 
### Anomaly scoring in high dimensions

Most of scorers in this section do not fall into the predictive, reconstructive, generative or based on transformers category. Instead they employ specific methods to deal with high-dimensional time series data.

* [Time Series Anomaly Detection by Cumulative Radon Features](https://arxiv.org/abs/2202.04067)

learns a sufficiently significant part of the historic data's multivariate distribution and uses it to compare new data. As such this approach falls a bit between classification and anomaly scoring, code is found in [radon anomaly github](github.com/yedidh/radonomaly).

    • Input is evenly spaced, multivariate time series data sequences of equal length.
    • The features are extended first simply shifting windows of the timeseries data “back and forth” with zero padding and various dilations for each data channel, so that [1,2,3,4] yields [2,3,4,0], [1,2,3,4] and [0,1,2,3]). All these sequences are appended; the example set of timeseries’ of length 30 with 6 features and a window size of 9 yields 162 features (channels)
    • These expanded, multivariate features {..,f_i,..} are treated as samples from a distribution. A set of random projections θ (default 100) is generated (and stored), then the expanded data is projected to this set of lines (Radon) and histogram with a fixed set of equidistant bins (default=20) created. This histograms serve as approximation to the full 1-d distributions.
    • To extract features we again apply these random projection and compute an average CDF (with evenly spaced bins), so you end up with #projections CDF vectors of length #bins, flattened to a single vector
    • Then Zero Phase Component Analysis Sphering is applied to these flatted CDF vectors (one flattened CDF vector for each time series sequence) - see [ZCA sphering](https://jermwatt.github.io/control-notes/posts/zca_sphereing/ZCA_Sphereing.html) for background and here [ZCA whitening in python](https://stackoverflow.com/questions/31528800/how-to-implement-zca-whitening-python) for an implementation based on singular value decomposition of the covariance matrix - actually a nifty version to scale according to the Mahalanobis-distance

_My thoughts_: This method learns the “average” CDF of a particular time series class (after feature extension and Radon projection). Unfortunately “normal” behavior for pumps or servers might result wildly different time series sequences and any attempt to lump them together in a single class might result in an uninformative average CDF.

Implemented in [timeseries-insights](https://github.ibm.com/ai-foundations/timeseries-insights)

* [Anomaly Detection in High Dimensional Data](https://arxiv.org/pdf/1908.04000.pdf)

Search and TRace AnomalY (stray) as improvement of HDOutliers

Recap HDOutliers first which is based on clustering and extreme value theory:

Assign elements to clusters of maximal radius of 
with n the number of elements and p their dimension. Take the first element as cluster representative and for each next element farther away than ẟ for all cluster representatives, create a new cluster with this element as new cluster representative with $` \delta=\frac{1}{10} (log n)^{-\frac{1}{p}} `$ . Otherwise put it in the cluster whose representative is closest.

Compute the nearest-neighbor distances for all representatives and fit an exponential distribution, then compute the 1 - ⍺ cutoff point for the resulting CDF. Clusters that are further away from all neighbors (based on their representative) are marked as outliers.Paper results with hyperparameter ⍺ = 0.05.


**Stray** is also based on extreme value theory.

Min-Max-Normalize the columns first, then instead of using LEADER to reduce the problem to a (much) smaller set of cluster representatives, compute the k-nearest neighbors for each element:
For each element compute the maximal difference (called the 'gap') between the sorted k-distances of all other elements. To find a suitable threshold for these gaps they have to be ordered to apply [Spacing Limit Theorem](https://proofwiki.org/wiki/Spacing_Limit_Theorem), i.e. 
$` N \left( X_{i + 1} - X_i \right) \xrightarrow D \exp \left( {\dfrac 1 {f \left( X_i \right) } } \right) `$ for large N. Since the ordered gaps asymptotically follow a Gumbel distribution, the spacings, i.e. $` D_i = X_{i + 1} - X_i `$ are exponentially distributed with mean proportional to $` i^{-1} `$ - due to the [fact](https://stats.libretexts.org/Bookshelves/Probability_Theory/Probability_Mathematical_Statistics_and_Stochastic_Processes_(Siegrist)/05%3A_Special_Distributions/5.30%3A_The_Extreme_Value_Distribution) that if V follows a Gumbel distribution $` X = \exp^{-V} `$ is exponentially distributed.

Code is [here](https://github.com/pridiltal/stray) and in [sktime](https://github.com/sktime/sktime)

<br>
<br>

### Fully streaming capable anomaly scorers

With the exception of zero-shot foundation models most anomaly scorers require an offline training phase.

* [Halfspace trees](https://www.ijcai.org/Proceedings/11/Papers/254.pdf)

The approach sorts elements (event) into a binary tree so that each node of this tree is associated with a cuboid and it keeps track of how many elements are in such a cuboid (mass). 

<img height=30% width=30% src="https://github.com/user-attachments/assets/78aedd0e-260c-4e2b-8bc4-e2da5864bf47" />


Hence we can estimate the local density (mass).

When adding new elements triggers a leave split the space associated with the (former) leave is split in two half-spaces across a randomly selected dimension. Furthermore when adding elements the mass (count of elements) of all parent nodes is updated

* [Robust Random Cut Forest](https://proceedings.mlr.press/v48/guha16.pdf)

Notable difference to Isolation forest is that probability to select a feature dimension depends on the maximal “spread”. Furthermore, the trees are constructed in a way so that the tree distance reflects distance of the original space.

The anomaly score reflects the displacement, i.e. how many nodes would have to be moved when node ‘p’ is removed (== number of nodes in sibling tree). A higher displacement is indicative of an anomaly.

Python implementation found [here](https://klabum.github.io/rrcf/anomaly-scoring.html)




#### References:
<br>

[Online model-based anomaly detection in multivariate time series: Taxonomy, survey, research challenges and future directions](https://doi.org/10.1016/j.engappai.2024.109323)

