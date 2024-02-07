
## Statistical Inference: The Backbone of Data Science

***
UA DATALAB WORKSHOP SERIES

📓 These notes: https://github.com/ua-datalab/Workshops/wiki/Statistical-Inference/

💻 Codebase with examples: [Statistical_Inference.ipynb](https://github.com/ua-datalab/Workshops/blob/main/Statistical_Inference/Statistical_Inference.ipynb)

*** 

<img src="https://miro.medium.com/v2/resize:fit:720/format:webp/1*oyX3i6zDjjvdy2IVRa-oAw.png" width=640>

(Image credit: Florian Geiser, Towards AI Medium)

***

## Exploratory Data Analysis

[Exploratory Data Analysis (EDA)](https://en.wikipedia.org/wiki/Exploratory_data_analysis) is an important first step in data analysis. 

Here are some key points:

1. **Data Exploration**: EDA involves [summarizing the main characteristics of a dataset](https://en.wikipedia.org/wiki/Summary_statistics), such as data distribution and central tendencies (mean, median) and spread (variance, standard deviation). 

***
> [John Tukey](https://en.wikipedia.org/wiki/John_Tukey) promoted the five-number summary is a set of [descriptive statistics](https://en.wikipedia.org/wiki/Descriptive_statistics) that provides information about a dataset. 
> <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/f/fa/Michelsonmorley-boxplot.svg/432px-Michelsonmorley-boxplot.svg.png" width=300>
>
> (Figure: [Boxplot example](https://en.wikipedia.org/wiki/Box_plot))
>
> It consists of the five most important sample [percentiles](https://en.wikipedia.org/wiki/Percentile):
>
> * the [sample minimum](https://en.wikipedia.org/wiki/Sample_minimum) (smallest observation)
> * the [lower quartile](https://en.wikipedia.org/wiki/Quartile) or first quartile
> * the [median](https://en.wikipedia.org/wiki/Median) (the middle value)
> * the [upper quartile](https://en.wikipedia.org/wiki/Quartile) or third quartile
> * the [sample maximum](https://en.wikipedia.org/wiki/Sample_maximum) (largest observation)
***

2. [**Data Visualization**](https://en.wikipedia.org/wiki/Data_and_information_visualization): Visualizations like [histograms](https://en.wikipedia.org/wiki/Histogram), [box plots](https://en.wikipedia.org/wiki/Box_plot), [scatter plots](https://en.wikipedia.org/wiki/Scatter_plot), and [correlation matrices](https://en.wikipedia.org/wiki/Correlation#Correlation_matrices) are used to represent data patterns and relationships. Visualization aids in identifying [outliers](https://en.wikipedia.org/wiki/Outlier), [trends](https://en.wikipedia.org/wiki/Trend_analysis), and potential insights 

3. [**Data Cleaning**](https://en.wikipedia.org/wiki/Data_cleansing): EDA often includes handling [missing values](https://en.wikipedia.org/wiki/Missing_data), [outliers](https://en.wikipedia.org/wiki/Outlier), and inconsistencies to ensure reliable data.

4. [**Univariate Analysis**](https://en.wikipedia.org/wiki/Univariate_(statistics)): This step focuses on analyzing individual variables, including [summary statistics](https://en.wikipedia.org/wiki/Summary_statistics) and visualizations.

5. [**Bivariate Analysis**](https://en.wikipedia.org/wiki/Bivariate_analysis): EDA examines relationships between pairs of variables to uncover associations.

6. [**Identifying Patterns**](https://en.wikipedia.org/wiki/Pattern_recognition): EDA aims to find [patterns](https://en.wikipedia.org/wiki/Pattern), [trends](https://en.wikipedia.org/wiki/Trend_analysis), or [anomalies](https://en.wikipedia.org/wiki/Anomaly_detection) in the data.

7. [**Hypothesis Generation**](https://en.wikipedia.org/wiki/Statistical_hypothesis_testing): EDA can generate initial hypotheses or research questions.

8. **Communication**: EDA results are presented visually and effectively communicated to stakeholders.

Overall, EDA helps understand the structure and content of a dataset, guiding subsequent analysis techniques.

***
>
>
> <img src="https://seaborn.pydata.org/_images/logo-wide-lightbg.svg" width=400>
>
> ## Seaborn
>
> [Seaborn](https://seaborn.pydata.org/) is a Python library for statistical data visualization. It is designed to work seamlessly with [pandas DataFrames](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.html) and is built on top of [Matplotlib](https://matplotlib.org/), making it a powerful tool for creating attractive and informative statistical graphics.
>
>Here are key points about Seaborn:
>
> - [Statistical Visualization](https://seaborn.pydata.org/examples/index.html): Seaborn specializes in creating statistical visualizations. It provides a high-level interface for drawing informative and attractive statistical graphics.
>
> - [Integration with Pandas](https://pandas.pydata.org/docs/user_guide/index.html#user-guide): Seaborn works well with pandas DataFrames, allowing you to easily visualize data stored in pandas structures.
> 
> - [Built on Matplotlib](https://matplotlib.org/stable/gallery/index.html): Seaborn utilizes Matplotlib underneath for plotting, which means you can customize and fine-tune your plots using Matplotlib functions if needed.
> 
> - [Default Styles](https://python-graph-gallery.com/104-seaborn-themes/) and [Palettes](https://seaborn.pydata.org/tutorial/color_palettes.html): Seaborn comes with beautiful default styles and color palettes, making it effortless to create visually appealing plots.
> 
> - Widely Used in Data Science: It is commonly used in data science and machine learning tasks for visualizing data distributions, relationships, and patterns.
>
***

### Low-code Exploratory Data Tools

For reading and [cleaning data](https://en.wikipedia.org/wiki/Data_cleansing), as well as for doing [data analysis](https://en.wikipedia.org/wiki/Data_analysis), the [Pandas Python Library](https://pandas.pydata.org/) is the preferred choice for every day data science tasks. Pandas also includes a set of [essential visualization functions](https://pandas.pydata.org/docs/reference/plotting.html) to explore the dataset properties.

We will present a small collection of open source software Python tools that will facilitate us carrying out an [Exploratory Data Analysis](https://en.wikipedia.org/wiki/Exploratory_data_analysis) of a dataset with a small amount of coding necessary.

### Examples of Exploratory Data Analysis

* [Exploratory Data Analysis with Pandas](https://github.com/clizarraga-UAD7/Notebooks/blob/main/ExploratoryDataAnalysisExample.ipynb)
* [Introduction to Low Code Exploratory Tools](https://github.com/clizarraga-UAD7/Notebooks/blob/main/IntroLowCodeEDA.ipynb)

### References

* [Exploratory Data Analysis](https://github.com/clizarraga-UAD7/Workshops/wiki/Exploratory-Data-Analysis)
* [Low-code Data Exploration Tools](https://github.com/clizarraga-UAD7/Workshops/wiki/Low-code-Data-Exploration-Tools)

***

## Statistical Inference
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

## Doing Statistics with Python

When working with statistics within Python, several essential packages are commonly used for data analysis and statistical modeling:

* [Scipy.stats](https://docs.scipy.org/doc/scipy/reference/stats.html). This module contains a large number of probability distributions, summary and frequency statistics, correlation functions and statistical tests, masked statistics, kernel density estimation, quasi-Monte Carlo functionality, and more.
* [Pandas](https://pandas.pydata.org/): tabular data, time series functionality, interfaces to other statistical languages.
* [Pingouin](https://pingouin-stats.org/build/html/index.html): open-source statistical based mostly on Pandas and NumPy.
* [statsmodels](https://www.statsmodels.org/stable/index.html): regression, linear models, time series analysis, extensions to topics also covered by scipy.stats.
* [PyMC](https://docs.pymc.io/): Bayesian statistical modeling, probabilistic machine learning.
* [Seaborn](https://seaborn.pydata.org/): statistical data visualization.

***
>
>
> <img src="https://www.statsmodels.org/stable/_images/statsmodels-logo-v2-horizontal.svg" width=300>
> 
> ## Statsmodels
>
> [Statsmodels](https://www.statsmodels.org/stable/index.html) is a Python package that plays a crucial role in statistical modeling and analysis. It offers a wide range of functionalities for estimating various statistical models and conducting statistical analysis. 
>
> Here's a concise overview of Statsmodels:
>
> * [Statistical Modeling](https://en.wikipedia.org/wiki/Statistical_model): Statsmodels provides classes and functions for estimating diverse [statistical models](https://en.wikipedia.org/wiki/Statistical_model#). These models encompass [linear](https://en.wikipedia.org/wiki/Linear_regression) and [non-linear regression](https://en.wikipedia.org/wiki/Nonlinear_regression), [generalized linear models](https://en.wikipedia.org/wiki/Generalized_linear_model), [time-series analysis](https://en.wikipedia.org/wiki/Time_series), and more.
>
> * [Statistical Testing](https://en.wikipedia.org/wiki/Statistical_hypothesis_testing): It includes advanced functions for statistical testing. This is essential for hypothesis testing, assessing model fit, and making statistical inferences from data.
> 
> * [Data Exploration](https://en.wikipedia.org/wiki/Data_exploration): Statsmodels facilitates statistical data exploration. You can use it to explore the relationships between variables, visualize data, and gain insights into the underlying statistical properties.
> 
> * Complement to [SciPy](https://scipy.org/): While [SciPy](https://en.wikipedia.org/wiki/SciPy) offers a foundation for scientific computing, Statsmodels complements it by focusing on statistical computations. It's particularly useful for researchers, data scientists, and statisticians.
>
> Statsmodels is a valuable tool for anyone working with data analysis and statistical modeling in Python. You can find detailed documentation and examples on the [official Statsmodels website](https://www.statsmodels.org/stable/distributions.html).
>
***

## [Probability distributions](https://en.wikipedia.org/wiki/Probability_distribution)

In [probability theory](https://en.wikipedia.org/wiki/Probability_theory) and [statistics](https://en.wikipedia.org/wiki/Statistics), a [probability distribution](https://en.wikipedia.org/wiki/Probability_distribution) is the mathematical function that gives the probabilities of occurrence of different possible outcomes for an experiment. It is a mathematical description of a [random phenomenon](https://en.wikipedia.org/wiki/Random_variable) in terms of its [sample space](https://en.wikipedia.org/wiki/Sample_space) and the [probabilities of events](https://en.wikipedia.org/wiki/Outcome_(probability)).

You can find a [long list of probability distributions here](https://en.wikipedia.org/wiki/List_of_probability_distributions). Some of these distribution functions are important in several applications, so they have their own names. 

Here, we will address only a small set of them.

### Continuous probability distribution functions

#### [Normal distribution](https://en.wikipedia.org/wiki/Normal_distribution)

<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/8/8c/Standard_deviation_diagram.svg/640px-Standard_deviation_diagram.svg.png" width=480>

The general form of its probability density function is

$$
f(x | \mu, \sigma^2) = \frac{1}{\sqrt{2\pi\sigma^2}} e^{-\frac{(x-\mu)^2}{2\sigma^2}}
$$

The parameter 
$\mu$  is the mean or expectation of the distribution (and also its median and mode), while the parameter $\sigma$ is its standard deviation.

The [Central Limit Theorem](https://en.wikipedia.org/wiki/Central_limit_theorem) tells us that the sum of many independent and identically distributed variables approximates a normal distribution. These distributions are characterized by a mean and standard deviation, and everything from human height, IQ scores, and even the velocities of gas molecules follow a normal distribution ([See more examples](https://www.statology.org/example-of-normal-distribution/))

#### [Log-normal distribution](https://en.wikipedia.org/wiki/Log-normal_distribution)

<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/8/89/Log-normal-pdfs.png/503px-Log-normal-pdfs.png" width=480>

In [probability theory](https://en.wikipedia.org/wiki/Probability_theory), a log-normal (or lognormal) distribution is a continuous [probability distribution](https://en.wikipedia.org/wiki/Probability_distribution) of a [random variable](https://en.wikipedia.org/wiki/Random_variable) whose [logarithm](https://en.wikipedia.org/wiki/Logarithm) is [normally distributed](https://en.wikipedia.org/wiki/Normal_distribution). Thus, if the random variable X is log-normally distributed, then Y = ln(X) has a normal distribution.

The probability distribution function for the log-normal distribution is

$$
f(x | \mu, \sigma^2) = \frac{1}{x\sigma\sqrt{2\pi}} e^{-\frac{(\ln(x) - \mu)^2}{2\sigma^2}}
$$


The distribution of financial assets, or particle sizes generated by grinding, blood pressure and metabolic rates in various organisms usually follow a log-normal distribution.

The log-normal distribution often arises from multiplicative growth processes, in which it is repeatedly multiplied by some random factor.

#### [Exponential distribution](https://en.wikipedia.org/wiki/Exponential_distribution)

<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/f/f5/Exponential_distribution_pdf_-_public_domain.svg/450px-Exponential_distribution_pdf_-_public_domain.svg.png" width=480>

The Exponential distribution is often used to model the time between events in a Poisson process. The probability density function (PDF) for the Exponential distribution is given by:

$$
f(x;\lambda) = \lambda e^{-\lambda x} \quad \text{for } x \geq 0, \lambda > 0
$$

The exponential distribution is a continuous probability distribution that often concerns the amount of time until some specific event happens. It is a process in which events happen continuously and independently at a constant average rate. 

Example of this type of process is the radioactive decay of certain chemical elements, or the time (starting now) until an earthquake occurs, or the time until a device fails ([See more examples](https://www.statology.org/exponential-distribution-real-life-examples/))

### [Discrete probability distributions](https://en.wikipedia.org/wiki/Probability_distribution#Discrete_probability_distribution)

#### [Uniform distribution](https://en.wikipedia.org/wiki/Discrete_uniform_distribution)

The discrete uniform distribution is a symmetric probability distribution where a finite number of equally likely outcomes are observed, with each outcome having a probability of 1/n.

The probability distribution function is

$$
P(X = x) = \frac{1}{n}
$$

<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/1/1f/Uniform_discrete_pmf_svg.svg/640px-Uniform_discrete_pmf_svg.svg.png" width=480>

All outcomes have the same probability. In the continuous case, the probability density function is flat between the minimum and maximum values. Rolling a fair die or choosing a card from a well-shuffled deck follows uniform distributions ([See more examples](https://www.statology.org/uniform-distribution-real-life-examples/)).

#### [Poisson distribution](https://en.wikipedia.org/wiki/Poisson_distribution)

<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/1/16/Poisson_pmf.svg/621px-Poisson_pmf.svg.png" width=480>

In [probability theory](https://en.wikipedia.org/wiki/Probability_theory) and [statistics](https://en.wikipedia.org/wiki/Statistics), the Poisson distribution is a [discrete probability distribution](https://en.wikipedia.org/wiki/Discrete_probability_distribution) that expresses the probability of a given number of events occurring in a fixed interval of time or space if these events occur with a known constant mean rate and [independently](https://en.wikipedia.org/wiki/Statistical_independence) of the time since the last event.

$$
P(X=k) = \frac{{\lambda^k \cdot e^{-\lambda}}}{{k!}}
$$

$k$ is the number of occurrences ($k = 0,1,2,3, \ldots)$ and $\lambda$ is the mean.

The Poisson distribution models the number of times a radioactive atom decays in a given period, or the number of cars that pass a given point in a given time.
If an average of 10 cars pass per minute at an intersection, the Poisson distribution can estimate the probability that 15 cars pass in the next minute. Similarly, in sports such as hockey or soccer, where goals are infrequent, the distribution can be used to model the number of goals scored by each team ([See more examples](https://www.statology.org/poisson-distribution-real-life-examples/)).

#### [Binomial distribution](https://en.wikipedia.org/wiki/Binomial_distribution)

<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/7/75/Binomial_distribution_pmf.svg/434px-Binomial_distribution_pmf.svg.png" width=480>

Binomial distribution is a probability distribution that summarizes the likelihood that a variable will take one of two independent values under a given set of parameters. The distribution is obtained by performing a number of Bernoulli trials.

A Bernoulli trial is assumed to meet each of these criteria :

* There must be only 2 possible outcomes.

* Each outcome has a fixed probability of occurring. A success has the probability of $p$, and a failure has the probability of $1 – p$.

* Each trial is completely independent of all others.

The probability mass function (PMF) for a Binomial distribution is given by:

$$
P(X=k) = \binom{n}{k} \times p^k \times (1-p)^{(n-k)}
$$

for $k = 0, 1, 2, ..., n$, and where 

$$
\binom{n}{k} = \frac{n!}{k! (n-k)!}
$$

The binomial random variable represents the number of successes(r) in n successive independent trials of a Bernoulli experiment ([See more examples](https://www.statology.org/binomial-distribution-real-life-examples/)).

***

:notebook: [**See Jupyter Notebook Example**](https://github.com/ua-datalab/Workshops/blob/main/Statistical_Inference/Statistical_Inference.ipynb)


***

## Probability Distribution Functions Summary

Every probability distribution can be described in an alternate way using a [Moment-generating function](https://en.wikipedia.org/wiki/Moment-generating_function). This function is an infinite series,  each term of this is called a [moment](https://en.wikipedia.org/wiki/Moment_(mathematics)). 

The first moment is the [expected moment](https://en.wikipedia.org/wiki/Expected_value) (a.k.a. [arithmetic mean](https://en.wikipedia.org/wiki/Arithmetic_mean)), the [second central moment](https://en.wikipedia.org/wiki/Central_moment) is the [variance](https://en.wikipedia.org/wiki/Variance), the [third standardized moment](https://en.wikipedia.org/wiki/Standardized_moment) is the [skewness](https://en.wikipedia.org/wiki/Skewness), the fourth moment is the [kurtosis](https://en.wikipedia.org/wiki/Kurtosis#), and so on...  

```

import numpy as np
import scipy.stats as ss

### Specify Data
n  = 10000
m1 = 0
m2 = 1
# m3 = 
# m4 = 

### Generate synthetic data (Normal distribution) 

x = np.random.normal(m1, m2, n)

# Compute the first four moments

M1 = np.mean(x)
M2 = np.var(x)
M3 = ss.skew(x)
M4 = ss.kurtosis(x)

```

The next table summarizes the relationships between the distribution function parameters and their first four moments.

| Distribution | [mean](https://en.wikipedia.org/wiki/Arithmetic_mean): M1 | [variance](https://en.wikipedia.org/wiki/Variance): M2 | [skewness](https://en.wikipedia.org/wiki/Skewness): M3 | [Excess kurtosis](https://en.wikipedia.org/wiki/Kurtosis#Excess_kurtosis): M4 |
| :--:  | :--: |   :--: |  :--: |  :--: | 
| Normal | $\mu$ | $\sigma^2$ | 0 | 0 |
| Exponential | $1/\lambda$ | $1/\lambda^2$ | 2 | 6 |
| Uniform | $(a + b)/2$ | $(n^2 - 1)/12$ | 0 | $- 6(n^2 + 1)/5(n^2 - 1)$ | 
| Poisson | $\lambda$ | $\lambda$ | $1/\sqrt{\lambda}$ | $1/\lambda$ |
| Binomial | $np$ | $npq$ | $(q-p)/\sqrt{npq}$ | $(1 - 6 pq)/npq$ | 

***

## More references

* [Probability & Statistics resources](https://github.com/ua-data7/LearningResources/wiki/Probability-&-Statistics), C. Lizárraga, UArizona Data Lab.
* [Probability & Statistics Cheat Sheet](https://stanford.edu/~shervine/teaching/cme-106/cheatsheet-statistics). Afshine Amidi & Shervine Amidi. 
* [Understanding Probability Distributions using Python](https://towardsdatascience.com/understanding-probability-distributions-using-python-9eca9c1d9d38) | [Jupyter Notebook](https://github.com/reza-bagheri/probability_distributions/blob/main/probability_distributions.ipynb). Reza Bagheri.
* [Machine Learning Foundations](https://github.com/jonkrohn/ML-foundations/tree/master?tab=readme-ov-file) | [Probability & Information](https://github.com/jonkrohn/ML-foundations/blob/master/notebooks/5-probability.ipynb) | [Statistics](https://github.com/jonkrohn/ML-foundations/blob/master/notebooks/6-statistics.ipynb). Jon Krohn.

***

Created: 10-04-2023 (C. Lizárraga); Updated: 02-06-2024 (C. Lizárraga)

<img src="https://mirrors.creativecommons.org/presskit/buttons/88x31/png/by-nc-sa.png" width="128">  [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

[UArizona DataLab](https://www.datascience.arizona.edu/education/uarizona-data-lab), Data Science Institute,
University of Arizona, 2024.

[<img src="https://datascience.arizona.edu/sites/default/files/Data%20Science%20Institute_Webheader%20%281%29.svg" width="256">](https://datascience.arizona.edu)