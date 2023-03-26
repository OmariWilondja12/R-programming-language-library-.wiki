
****Probability is a branch of mathematics****
We will learn the subject quite informally
If you are interested in majoring in a quantitative field, I recommend taking a semester-long course in probability at some point in the future (if you haven’t already)
Our overview of probability will focus on understanding uncertainty in statistical models.
A statistical model will be a means to connect data with uncertainty to build a framework for inference.
Basic Principles of Probability
A probability space is a mathematical formalism that specifies how to attach probabilities to a collection of possible outcomes and events

**The basic rules are:**

the probability of any possible event is greater than or equal to zero
the probability that some outcome from the collection of all possible outcomes occurs is one
the probability of the union of mutually exclusive events is the sum of the individual probabilities
There are a number of rules that follow from these basic principles

**Statistical Models**
We are primarily interested in probability as a tool in statistical modeling.
A statistical model is a probabilistic framework to describe a random process which can generate observable data.
In the context of a statistical model, we consider not only data which is observed, but data that might have been observed if the random outcomes had been different.
Every statistical model includes model assumptions which underly any probability calculations we might make
These calculations might be made for several purposes:
statistical estimation, to estimate unknown aspects of a process, including some measures of the uncertainty in the estimate
hypothesis testing, to provide a basis for making decisions about questions about a process
prediction, to make statements about the chances of various unknown future outcomes
We will explore statistical models in a number of contexts during the rest of the semester.
A key feature of these statistical models is the notion of random variables.
A random variable is a mapping from outcomes in a probability space to a set of numerical values.
Before we explore statistical models in many examples, we will spend some time developing our understanding of random variables.
****Random Variables****
A random variable is a function that attaches a numerical value to some random outcome.

The weather in Madison will result in an observed maximum temperature on a given date
On December 31, 2030, Lake Mendota will either be closed (at least 50% of the surface covered by ice) or not – an indicator random variable takes the value 1 if it is closed and 0 if it is not.
For all US passengers arriving at O’Hare International airport today on flights that arrive between 5 and 6 pm, the average waiting time to go through customs will have a numerical value.
In the next football game played by the Wisconsin Badgers, they will score some number of points as will their opponents.
The collection of all possible values that a random variable might take and the description of the probabilities of these values is called the distribution of the random variable.

In practice, most distributions of random variables may be categorized as either:

continuous (possible values along a continuum, but in practice, rounded to some degree of precision during measurement); or
discrete (we can list the possible values, which are potentially infinite)
There are exceptions which are a mix

the total amount of precipitation in a day could be zero (discrete) or some positive amount (continuous).
A distribution describes where the total amount of probability is distributed among the possible values.

****Continuous Distributions****
For continuous random variables, we typically describe the distribution with a probability density function (pdf), a non-negative function over the real line with a total area under the curve equal to one

Probability is associated with areas over intervals under density curves to describe the probability that the random variables take a value in the interval
There do exist continuous random variables not often seen in statistical models for which density functions do not exist
Graduate courses in probability theory which require a lot more mathematics than we have are needed to study such distributions