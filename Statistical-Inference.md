
## Statistical Inference: The Backbone of Data Science

***
UA DATALAB WORKSHOP SERIES, FALL 2023

📓 These notes: https://github.com/ua-datalab/Workshops/wiki/Statistical-Inference/

💻 Codebase with examples: 

[📹 Link to Zoom recording]() - (10-17-2023)

*** 

<img src="https://miro.medium.com/v2/resize:fit:720/format:webp/1*oyX3i6zDjjvdy2IVRa-oAw.png" width=640>

(Image credit: Florian Geiser, Towards AI Medium)

***

[Statistical inference](https://en.wikipedia.org/wiki/Statistical_inference) in data science refers to the process of drawing conclusions or making predictions about a population based on a sample of data. It plays a crucial role in extracting meaningful insights from data. 

Here are key points to understand about statistical inference:

- [Sample to Population](https://en.wikipedia.org/wiki/Sampling_(statistics)): Statistical inference involves extrapolating insights from a sample dataset to make statements about the larger population it represents. It addresses questions like, "What can we infer about the entire population based on this sample?"

- Types of Statistical Inference: There are two main types of statistical inference:

    - [Descriptive Statistics](https://en.wikipedia.org/wiki/Descriptive_statistics): This aspect involves summarizing and describing data using measures like [mean](https://en.wikipedia.org/wiki/Mean), [median](https://en.wikipedia.org/wiki/Median), and [standard deviation](https://en.wikipedia.org/wiki/Standard_deviation), but it doesn't make predictions or inferences about the population.

   - [Inferential Statistics](https://en.wikipedia.org/wiki/Statistical_inference): This includes hypothesis testing, confidence intervals, regression analysis, and more. It aims to make predictions, [test hypotheses](https://en.wikipedia.org/wiki/Statistical_hypothesis_testing), and draw conclusions about the population.

- Procedure: Statistical inference typically involves several steps, including [data collection](https://en.wikipedia.org/wiki/Data_collection), [hypothesis formulation](https://en.wikipedia.org/wiki/Statistical_hypothesis_testing), [statistical analysis](https://en.wikipedia.org/wiki/Data_analysis), and drawing conclusions.

- Importance in [Data Science](https://en.wikipedia.org/wiki/Data_science): Statistical inference is fundamental in data science as it allows data scientists to make data-driven decisions, test hypotheses, and assess the significance of results.

Statistical inference is a cornerstone of data science, enabling professionals to extract meaningful insights and make informed choices from data.

***

<img src="https://www.statsmodels.org/stable/_images/statsmodels-logo-v2-horizontal.svg" width=400>

## Statsmodels

[Statsmodels](https://www.statsmodels.org/stable/index.html) is a Python package that plays a crucial role in statistical modeling and analysis. It offers a wide range of functionalities for estimating various statistical models and conducting statistical analysis. 

Here's a concise overview of Statsmodels:

* [Statistical Modeling](https://en.wikipedia.org/wiki/Statistical_model): Statsmodels provides classes and functions for estimating diverse [statistical models](https://en.wikipedia.org/wiki/Statistical_model#). These models encompass [linear](https://en.wikipedia.org/wiki/Linear_regression) and [non-linear regression](https://en.wikipedia.org/wiki/Nonlinear_regression), [generalized linear models](https://en.wikipedia.org/wiki/Generalized_linear_model), [time-series analysis](https://en.wikipedia.org/wiki/Time_series), and more.

* [Statistical Testing](https://en.wikipedia.org/wiki/Statistical_hypothesis_testing): It includes advanced functions for statistical testing. This is essential for hypothesis testing, assessing model fit, and making statistical inferences from data.

* [Data Exploration](https://en.wikipedia.org/wiki/Data_exploration): Statsmodels facilitates statistical data exploration. You can use it to explore the relationships between variables, visualize data, and gain insights into the underlying statistical properties.

* Complement to SciPy: While SciPy offers a foundation for scientific computing, Statsmodels complements it by focusing on statistical computations. It's particularly useful for researchers, data scientists, and statisticians.


Statsmodels is a valuable tool for anyone working with data analysis and statistical modeling in Python. You can find detailed documentation and examples on the official Statsmodels website
***

<img src="https://seaborn.pydata.org/_images/logo-wide-lightbg.svg" width=400>

[Seaborn](https://seaborn.pydata.org/) is a Python library for statistical data visualization. It is designed to work seamlessly with [pandas DataFrames](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.html) and is built on top of [Matplotlib](https://matplotlib.org/), making it a powerful tool for creating attractive and informative statistical graphics.


Here are key points about Seaborn:

- [Statistical Visualization](https://seaborn.pydata.org/examples/index.html): Seaborn specializes in creating statistical visualizations. It provides a high-level interface for drawing informative and attractive statistical graphics.

- [Integration with Pandas](https://pandas.pydata.org/docs/user_guide/index.html#user-guide): Seaborn works well with pandas DataFrames, allowing you to easily visualize data stored in pandas structures.

- [Built on Matplotlib](https://matplotlib.org/stable/gallery/index.html): Seaborn utilizes Matplotlib underneath for plotting, which means you can customize and fine-tune your plots using Matplotlib functions if needed.

- [Default Styles](https://python-graph-gallery.com/104-seaborn-themes/) and [Palettes](https://seaborn.pydata.org/tutorial/color_palettes.html): Seaborn comes with beautiful default styles and color palettes, making it effortless to create visually appealing plots.

- Widely Used in Data Science: It is commonly used in data science and machine learning tasks for visualizing data distributions, relationships, and patterns.

***

## Probability distributions

In [probability theory](https://en.wikipedia.org/wiki/Probability_theory) and [statistics](https://en.wikipedia.org/wiki/Statistics), a [probability distribution](https://en.wikipedia.org/wiki/Probability_distribution) is the mathematical function that gives the probabilities of occurrence of different possible outcomes for an experiment. It is a mathematical description of a [random phenomenon](https://en.wikipedia.org/wiki/Random_variable) in terms of its [sample space](https://en.wikipedia.org/wiki/Sample_space) and the [probabilities of events](https://en.wikipedia.org/wiki/Outcome_(probability)).

### Continuous probability distribution functions

* [Normal distribution](https://en.wikipedia.org/wiki/Normal_distribution)

<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/8/8c/Standard_deviation_diagram.svg/640px-Standard_deviation_diagram.svg.png" width=480>

The general form of its probability density function is

$$
f(x | \mu, \sigma^2) = \frac{1}{\sqrt{2\pi\sigma^2}} e^{-\frac{(x-\mu)^2}{2\sigma^2}}
$$

The parameter 
$\mu$  is the mean or expectation of the distribution (and also its median and mode), while the parameter $\sigma$ is its standard deviation.

The [Central Limit Theorem](https://en.wikipedia.org/wiki/Central_limit_theorem) tells us that the sum of many independent and identically distributed variables approximates a normal distribution. These distributions are characterized by a mean and standard deviation, and everything from human height, IQ scores, and even the velocities of gas molecules follow a normal distribution.

* [Log-normal distribution](https://en.wikipedia.org/wiki/Log-normal_distribution)

<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/8/89/Log-normal-pdfs.png/503px-Log-normal-pdfs.png" width=480>

In [probability theory](https://en.wikipedia.org/wiki/Probability_theory), a log-normal (or lognormal) distribution is a continuous [probability distribution](https://en.wikipedia.org/wiki/Probability_distribution) of a [random variable](https://en.wikipedia.org/wiki/Random_variable) whose [logarithm](https://en.wikipedia.org/wiki/Logarithm) is [normally distributed](https://en.wikipedia.org/wiki/Normal_distribution). Thus, if the random variable X is log-normally distributed, then Y = ln(X) has a normal distribution.

The probability distribution function for the log-normal distribution is

$$
f(x | \mu, \sigma^2) = \frac{1}{x\sigma\sqrt{2\pi}} e^{-\frac{(\ln(x) - \mu)^2}{2\sigma^2}}
$$
.

The distribution of financial assets, or particle sizes generated by grinding, blood pressure and metabolic rates in various organisms usually follow a log-normal distribution.

The log-normal distribution often arises from multiplicative growth processes, in which it is repeatedly multiplied by some random factor.



***

Created: 10-04-2023; Updated: 10-04-2023

<img src="https://mirrors.creativecommons.org/presskit/buttons/88x31/png/by-nc-sa.png" width="128">  [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

Carlos Lizárraga, [Data Lab](https://github.com/clizarraga-UAD7/DataScienceLab/wiki), Data Science Institute,
University of Arizona, 2023.

[<img src="https://datascience.arizona.edu/sites/default/files/Data%20Science%20Institute_Webheader%20%281%29.svg" width="256">](https://datascience.arizona.edu)