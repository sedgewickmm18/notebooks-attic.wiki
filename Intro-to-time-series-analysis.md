### Time series data analysis

The following figure shows the general approach to time series data analysis
<br>

<img height=80% width=80% src="https://github.com/user-attachments/assets/01411195-04ee-4755-a4ec-8969aac2ef23" />

<br>
<br>

* Transforming to evenly spaced data implies data cleansing and imputation which is a non-trivial task, especially with multivariate data.
There is a range of suitable approaches from simple linear interpolation up to diffusion models.
For a discussion, see [Comparison of Missing Data Imputation Methods in Time Series Forecasting](http://dx.doi.org/10.32604/cmc.2022.019369)
* Feature management is covered [this subsection](https://github.com/sedgewickmm18/notebooks-attic/wiki/Representation-learning) in more detail
* Model choice depends on the particular task at hand; in general, forecasting is a very well-known task for time series data.
* Evaluation amounts to interpreting the results of the model: for example, when training a time series forecasting model, interpreting the forecasting error helps to decide whether to go with a model or ditch it in favor of a better one. For a discussion about forecasting accuracy see the wiki page about [when a forecast is good](https://github.com/sedgewickmm18/notebooks-attic/wiki/Prediction-errors-or-what-makes-a-forecast-useful). 
* Interpreting the forecasting error can serve as a tool for anomaly detection. This is the realm of [conformal prediction](https://jmlr.csail.mit.edu/papers/volume9/shafer08a/shafer08a.pdf) where an area around the forecast is determined that likely covers the actual value. Adaptive conformal prediction allows to adjust this 'safe' area after distribution shifts (i.e. make the area bigger when the actual value falls outside of it.) For an implementation and links to paper navigate to the [online_conformal](https://github.com/salesforce/online_conformal) repository. Since this has been archived last year, [online-cp](https://github.com/egonmedhatten/online-cp) serves as alternative. For a starter consult the [Mapie](https://mapie.readthedocs.io/en/latest/) python package's description.
* Some alternative approaches to threshold selection for anomaly scoring are covered in this [subsection](https://github.com/sedgewickmm18/notebooks-attic/wiki/Anomaly-score-threshold-selection).

#### Special subjects

* [Metamorphic testing and unsupervised anomaly scoring](https://github.com/sedgewickmm18/notebooks-attic/wiki/Metamorphic-testing-and-unsupervised-anomaly-scoring-for-univariate-time-series-data)
* [Evaluation time series foundation model forecasts](https://github.com/sedgewickmm18/notebooks-attic/wiki/Evaluating-forecasting-with-time-series-foundation-models)