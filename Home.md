### Time series data analysis

The following figure shows the general approach to time series data analysis
<br>

<img height=80% width=80% src="https://github.com/user-attachments/assets/01411195-04ee-4755-a4ec-8969aac2ef23" />

<br>
<br>

* Transforming to evenly spaced data implies data cleansing and imputation which is a non-trivial task, especially with multivariate data.
There is a range of suitable approaches from simple linear interpolation up to diffusion models.
For a discussion, see [Comparison of Missing Data Imputation Methods in Time Series Forecasting](http://dx.doi.org/10.32604/cmc.2022.019369)
* Feature selection is covered [here](https://github.ibm.com/Asset-Management-AI/maximo-asset-monitor/wiki/Representation-learning) in more detail
* Model choice depends on the particular task at hand; in general, forecasting is a very well-known task for time series data.
* Evaluation amounts to interpreting the results of the model: for example, when training a time series forecasting model, interpreting the forecasting error helps to decide whether to go with a model or ditch it in favor of a better one. For a discussion about forecasting accuracy see the wiki page about [when a forecast is good](https://github.ibm.com/Asset-Management-AI/maximo-asset-monitor/wiki/Prediction-errors-or-what-makes-a-forecast-useful). (In inferencing mode, the interpreting the forecasting error might help to spot anomaly. Read more threshold selection for anomaly scoring [here](https://github.ibm.com/Asset-Management-AI/maximo-asset-monitor/wiki/Anomaly-score-threshold-selection).

