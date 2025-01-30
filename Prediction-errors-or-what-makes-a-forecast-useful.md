### Introduction

The following example from the DILATE paper, [Shape and Time Distortion Loss for Training Deep Time Series Forecasting Models](https://arxiv.org/pdf/1909.09020) clearly shows that there are cases when MSE, a typical loss function, in regression and forecasting is not sufficiently informative.

<br>
 
<img height=70% width=70% src="https://github.com/user-attachments/assets/f38dfb6d-8b59-4eab-b1e5-256b952a0b1a" />


<br>

The loss function proposed in this paper consists of two terms derived from dynamic time warping and the Time Distortion Index to align forecasted shape and penalize temporal distortions. Both concepts are borrowed from the field of time series similarity and classification.

For more on dynamic time warping, what it is and why it is done and how to come up with a differentiable variant, please visit [Prof. Tavenard's blog](https://rtavenar.github.io/ml4ts_ensai/contents/align/dtw.html). He also provides notebooks with insightful plots.



<br>

<img height=50% width=50% src="https://github.com/user-attachments/assets/cf902d9c-871c-4eae-9c4c-dd39a2792d24" />

<br>

The authors of [Tilde-Q](https://arxiv.org/pdf/2210.15050) departed from DILATE and developed a similar, but simpler to compute loss function to achieve the same end.

Again, another team came up recently with yet another solution that is faster to compute and focuses on how good a forecast follows the local trend. The paper can be found [here](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=4960118).

While we cannot train foundation models with DILATE or Tilde-Q as loss functions, we can certainly assess the accuracy of a forecast.





