### Introduction

There is a generic page for determining the accuracy of a forecast; it can be found [here](https://github.com/sedgewickmm18/notebooks-attic/wiki/Prediction-errors-or-what-makes-a-forecast-useful) in this wiki.

On this page I want to show how applying these concepts to concrete forecasts provided by Zero-shot [Tiny Time Mixers](https://arxiv.org/abs/2401.03955), IBM's time series foundation model. I'm using the 512,96 version of the pretrained model from huggingface.

The notebook to generate figures for the first section can be in this repo at this [URL](https://github.com/sedgewickmm18/notebooks-attic/blob/main/Evaluating%20Zero-shot%20Tiny%20Time%20Mixers.ipynb)

### Synthetic data

with varying trends and seasonality

![image](https://github.com/user-attachments/assets/ef806fc9-d3dd-4d3d-be82-fb886161241e)

Here is a single curve to get an impression

<img height=30% width=30% src="https://github.com/user-attachments/assets/78283663-1f2c-4bb8-8bb8-1c7f9dce6519" />

Throwing TTM at it yields mixed results, light and shadow.

Again a single example to highlight typical symptoms (of a mediocre forecast)

<img height=30% width=30% src="https://github.com/user-attachments/assets/9bcd51a1-8615-4afa-abcf-785deeb598d7" />

Obviously the forecast ignore higher frequencies, it tries to find an average and follow the trend, but fails. It even reverses the ground truth's trend.

Using trend loss, tildeq loss and MSE to assess the accuracies, we get a better picture.
<img height=30% width=30% src="https://github.com/user-attachments/assets/dc2e8eec-4f00-4a02-9f47-6d3af2ab3320" />

Apparently the worst forecasts are caused by a strong upward trend in the actual data, while a ground truth with almost no trend yield the best forecast - according to all loss functions.

<img height=30% width=30% src="https://github.com/user-attachments/assets/38293b09-548d-4524-af51-0f675e238bd8" />

So a first conclusion is that TTM doesn't do well with non-stationary time series data.

<img height=30% width=30% src="https://github.com/user-attachments/assets/6a3c1529-4f28-433e-94bb-766843dd7ad5" />

#### Dealing with trends

Well, differencing helps to some degree, alternatively one could employ STL and decompose the data. Both should work with our synthetic data with a linear trend.

STL decomposition of the 'bad' example with the exact periodicity of 21 yields the following

<img height=30% width=30% src="https://github.com/user-attachments/assets/706631f7-6f9c-42bf-93cb-f20a5f29352e" />

Throwing TTM at the 3 components, trend, seasonal and residual, yields a decent, if not optimal forecast for season and residual

<img height=30% width=30% src="https://github.com/user-attachments/assets/a5bc3e27-a0d9-4be0-8ede-76e74c408bee" />

Since we could simple extrapolate the trend it would do the trick. However, this won't work for typical real life data.


#### Differencing 

highlights the second weakness of time series foundation models: they do not work well with high frequency, high amplitude data

<img height=30% width=30% src="https://github.com/user-attachments/assets/2e94f2d5-a525-4445-a9e6-a785006649ec" />


Plotting the loss functions results for the family of generated curves

<img height=30% width=30% src="https://github.com/user-attachments/assets/a65eb8e9-ef77-4a04-ad2a-2eca13e2763e" />

shows that tilde-q and trend loss generally agree on higher frequencies lead to worse forecasts.


#### Conclusion

TTM 512,96 generally works well for mostly stationary time series data with a cap on frequency. The following article, [Beyond data scarcity: A frequency-driven framework for zero-shot forecasting](https://arxiv.org/pdf/2411.15743v1) suggests that this behavior is exhibited by most time series foundation models. (**Read**: TTM is not better or worse than others in that regard). The article comes up with the concepts of  **frequency confusion** and **frequency generalization**, the former is to be avoided while the latter is desired.

The article proposes a framework to ensure that "the train set should span the predominant frequencies of the target domain". This framework allows to generate synthetic data sharing its dominant frequencies with those of the target domain for fine-tuning. (To be honest I'm not even sure whether the authors 'just' did fine-tuning or a full training run on synthetic data - it doesn't matter too much in our context).

I tried simple upsampling to deal with dominant high frequency signals and it worked to some degree. However, this essentially comes at the price of a reduced forecasting horizon, so I'm not too convinced of it.


### Results with real-life data

#### Solar panel data

<kbd>
  <img height=80% width=80%  style="border: 2px solid grey;" src="https://github.com/user-attachments/assets/c4689792-e924-4b16-a115-90d006897433" />
</kbd>

For this subsection you'll find the notebook to generate figures [here](https://github.com/sedgewickmm18/notebooks-attic/blob/main/Apply%20TTMs%20to%20Solar.ipynb)


I'm attempting to forecast Solar panel data with TTM to assess the forecasting accuracy for this real-life use case.

A plot of a few days subset clearly shows the day-night rhythm

<img height=50% width=50% src="https://github.com/user-attachments/assets/d753dd03-26b0-4fb6-a9d3-fd884d5d5b1a" />


To put a cap on frequencies I pass this data to a low-pass filter to compare forecasting with original data vs. "filtered" data.

<img height=50% width=50% src="https://github.com/user-attachments/assets/f4fc388f-6aee-44ab-8cc6-f229c0474ac0" />


Focusing on a single feature, 'Power_kw', we get the following plot (standard scaled, original data above, filtered data below).

<img height=50% width=50% src="https://github.com/user-attachments/assets/29c01b94-4e2b-4b6d-84e7-27d5e89d9256" />


Comparing Zero-Shot vs Fine-tuned forecasting of the original data (with Shift, AMP and Phase as components of TildeQ loss)

```
Zeroshot Loss: MSE 0.8725482821464539, Shift 0.3846181035041809, AMP 0.304521769285202, Phase 1.8432905673980713
Finetune Loss: MSE 0.10197827219963074, Shift 0.16537857055664062, AMP 0.05737758427858353, Phase 0.8228316307067871
```

Fine-tuning improves things significantly and according to tildeq loss the bulk of improvement relates to better phase alignment.


Plotting a few examples shows improved phase alignment

<img height=50% width=50% src="https://github.com/user-attachments/assets/17653647-3c60-40bb-b1ee-96d28cbf9be7" />


A cursory glance at the filtered data shows even better forecasting accuracy, for zero-shot and fine tuned.
Unfortunately I have used a different feature for this plot after reusing the notebook for different purposes, but I remember similar effects for all features.

<img height=50% width=50% src="https://github.com/user-attachments/assets/c62fe08a-55e2-4dce-82d6-8e9235d2e329" />

To highlight improved accuracy I compare the histograms for zero-shot and few-shot losses for the entire dataset

<img height=50% width=50% src="https://github.com/user-attachments/assets/d16fd7a3-fe1c-4c24-8d41-92e4f2a1981c" />

Passing data through a low pass filter significantly improves forecasting accuracy over using original data as the histogram with the zero-shot and few-shot losses for the full dataset shows

<img height=50% width=50% src="https://github.com/user-attachments/assets/70442ca3-e109-4cec-aaa9-9fbf9d0d3759" />


#### Conclusion

Zero shot forecasting accuracy is mediocre for the original Solar panel data. Passing data to a low pass filter doesn't improve accuracy significantly, only a bit. Zero-shot TTM doesn't pick up the day-night rhythm.

Fine tuning TTM improves accuracy by a large degree, it's even better for the data passed through a low pass filter.



#### Flue gas heat pump

<img height=40% width=40% src="https://github.com/user-attachments/assets/02aa9e33-f3b4-40e4-b0d6-55f1a8b7a13b" />


<!-- <img height=30% width=30% src="https://www.babcock.com/assets/Images-on-Page/Wet-FGD-Drawing-1000x1000-Babcock-Wilcox.gif"
alt="Flue gas desulfurization pump" /> -->

[Here](https://github.com/sedgewickmm18/notebooks-attic/blob/main/Apply%20TTMs%20to%20BV.ipynb) you find the relevant notebook for this section.

Data generated by the flue gas handling process looked as follows

<img height=50% width=50% src="https://github.com/user-attachments/assets/2dd0e71f-b6e6-4356-84a5-6810a9f0385d" />

<sub><sup> Note that it's only 12% of the full data for plotting purposes and that the pressure rise has been clipped at -100. </sup></sub>

Passing through a standard scaler and low pass filter yields the following

<img height=50% width=50% src="https://github.com/user-attachments/assets/1b79c73a-e307-43a9-a896-2f7002ea5a0c" />


Focusing on univariate data first, we look at the flue gas inlet temperature, `Fan A: Flue gas inlet temp`,

<img height=50% width=50% src="https://github.com/user-attachments/assets/bc74077b-341e-40d5-924b-e69626229a95" />

Some sample forecasts show mixed results with fine-tuned forecasts typically exhibiting higher accuracy.

<img height=50% width=50% src="https://github.com/user-attachments/assets/1cde456c-5a79-4082-8274-ed6d61485af8" />


The elements of surprise, i.e. sudden changes to the mode of operations such as switching off the pump, disrupt the forecasting process here. These particular period account for the worst forecasting losses observed.
 
#### Next steps

TTM (and other time series foundation models) support fine tuning with exogenous data. For example, irradiance in the case of solar panel data or switch positions of flue gas heat pumps, taking this exogenous data into account should significantly improve forecasting accuracy.

TTM's decoder block, the components trained in the fine-tuning step, hosts a TinyTimeMixerBlock as 'exogenous mixer'
See `./notebooks/tutorial/ttm_with_exog_tutorial.ipynb` in github.com/ibm-granite/granite-tsfm as reference.

