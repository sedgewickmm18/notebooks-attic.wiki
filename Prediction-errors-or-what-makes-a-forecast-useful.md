### Introduction

The following example from the DILATE paper, [Shape and Time Distortion Loss for Training Deep Time Series Forecasting Models](https://arxiv.org/pdf/1909.09020) clearly shows that there are cases when MSE, a typical loss function, in regression and forecasting is not sufficiently informative.

<br>
 
<img height=70% width=70% src="https://github.com/user-attachments/assets/f38dfb6d-8b59-4eab-b1e5-256b952a0b1a" />


<br>

### DILATE

The loss function proposed in this paper consists of two terms derived from dynamic time warping and the Time Distortion Index to align forecasted shape and penalize temporal distortions. Both concepts are borrowed from the field of time series similarity and classification.


<br>

<img height=50% width=50% src="https://github.com/user-attachments/assets/cf902d9c-871c-4eae-9c4c-dd39a2792d24" />

<br>


For more on dynamic time warping, what it is and why it is done and how to come up with a differentiable variant, please visit [Prof. Tavenard's blog](https://rtavenar.github.io/ml4ts_ensai/contents/align/dtw.html). He also provides notebooks with insightful plots like this one visualizing how dynamic time warping allows to measure how similar two time series instances are

<img height=20% width=20% src="https://rtavenar.github.io/ml4ts_ensai/_images/0afb80b9d8ab1292483f4ffbb32553c26809c63eff9278f9df60b6e0e6904f0e.svg" />



### Tilde-Q 

The authors of [Tilde-Q](https://arxiv.org/pdf/2210.15050) departed from DILATE and developed a similar, but simpler to compute loss function to achieve the same end.

They started with a table of 6 ways to distort a time series instance

<img height=60% width=60%  src="https://github.com/user-attachments/assets/b30ffd36-8bc2-4810-965a-a9f42173b807" />


and derive a loss function with 3 separate terms to focus on these 6 distortions.

<kbd>
  <img height=70% width=70% src="https://github.com/user-attachments/assets/a445e8ff-a935-4003-ab6b-ec6d4216a85c" />
</kbd>

### Trend loss

An even more recent paper proposes yet another loss function that is faster to compute and focuses on how good a forecast follows the local trend. They departed from time series decomposition into trend, seasonalities and residuals (+ error terms). A good forecaster should capture these components, but since a forecaster's context doesn't necessarily contain a full season, it should at least render the current trend. So the loss function should penalize missing the trend. The paper can be found [here](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=4960118).

<kbd>
  <img height=70% width=70% src="https://github.com/user-attachments/assets/01d7fe1e-fbe8-4c04-99e0-d11b06e970bc" />
</kbd>


While the following examples of slightly 'tweaked' sine curves show roughly similar MSEs w.r.t. the original curve,

<img height=30% width=30% src="https://github.com/user-attachments/assets/f0e030a9-67ee-476a-ba49-c5e1cedda3c1" />

Trend-loss marks the last one, 'warped', as a complete outlier.

<img height=20% width=20% src="https://github.com/user-attachments/assets/079a6769-3c72-470c-aa23-33c59f41f40f" />



While we cannot train foundation models with DILATE, Tilde-Q or Trend loss as loss functions, we can certainly assess the accuracy of a forecast with it.





