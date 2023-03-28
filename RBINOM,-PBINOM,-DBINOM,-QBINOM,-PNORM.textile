**What is rbinom:**

rbinom is a function in R that generates random numbers from a binomial distribution. The binomial distribution is used to model the number of successes in a fixed number of independent Bernoulli trials, where each trial has a constant probability of success. 

The rbinom function takes three arguments: the number of trials (N), the probability of success (p), and the number of random numbers to generate size.

# Generate 10 random numbers from a binomial distribution with n=20 and p=0.5
rbinom(10, 20, 0.5)


**What is pbinom:**

pbinom is a function in R that calculates the cumulative probability distribution function (CDF) for a binomial distribution. The CDF gives the probability that the random variable takes a value less than or equal to a given value. In other words, pbinom calculates the probability of getting k or fewer successes in n independent Bernoulli trials, each with a probability of success p.

The pbinom function takes three arguments: the number of successes k, the total number of trials n, and the probability of success p. It returns the probability that the number of successes in n trials is less than or equal to k. Here's an example usage of pbinom:

# Calculate the probability of getting 5 or fewer heads in 10 coin flips with a fair coin
pbinom(5, 10, 0.5)

**What is DBINOM: **

dbinom is a function in R that calculates the probability mass function (PMF) for a binomial distribution. The PMF gives the probability of getting exactly k successes in n independent Bernoulli trials, each with a probability of success p.

The dbinom function takes three arguments: the number of successes (k), the total number of trials (n), and the probability of success p. It returns the probability of getting exactly k successes in n trials. Here's an example usage of dbinom:

# Calculate the probability of getting exactly 3 heads in 5 coin flips with a fair coin
dbinom(3, 5, 0.5)


**What is QBINOM?**
qbinom is a function in R that calculates the quantile of a binomial distribution. Given the parameters of the binomial distribution (i.e., the number of trials and the probability of success), and a probability value p

**Example of QBINOM: **
n = 10
p = 0.5
prob = 0.8
qbinom(prob, n, p)

**Explain pnorm:**

pnorm is a function in R that calculates the cumulative distribution function (CDF) of a normal distribution. The function takes a value of x and returns the probability of observing a value less than or equal to x under the normal distribution.

The general syntax of the pnorm function is pnorm(x, mean, sd), where x is the value for which you want to calculate the probability, mean is the mean of the normal distribution, and sd is the standard deviation of the normal distribution. If mean and sd are not specified, the default values are 0 and 1, respectively.
















