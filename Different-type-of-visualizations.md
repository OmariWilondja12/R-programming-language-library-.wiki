__Scatterplots__
To create scatter plot graph in R programming, we use geom_point
Require two categorical continuous variables 
Usually we add a geom_smooth to visualize the trendline

Create scatter plot with geom_point and geom_smooth
ggplot(dataframe, aes(x = x, y = y)) +
  geom_point() +
  geom_smooth(method = "lm", se = FALSE)

__geom_histogram __

The primary use of geom_histogram in R is to create a histogram. This graph is suitable for visualizing the distribution of a continuous variable.

ggplot(data, aes(x = something)) + 
  geom_histogram(bins = 20)




__geom_boxplot __
The primary use of geom_boxplot in R is to create a box plot. This graph is suitable for visualizing the distribution of a continuous variable by showing the median, quartiles, and outliers.

ggplot(df, aes(x = y, y = x)) + 
  geom_boxplot() +
  labs(x = "", y = "Value") +
  ggtitle("Box Plot Example")

### What is the primary use of geom_abline in R, and what type of data is typically used with this graph?### 
- The primary use of geom_abline in R is to add a straight line to a plot. This graph is suitable for visualizing the relationship between two variables by highlighting a particular slope or intercept

ggplot(df, aes(x = x, y = y)) + 
  geom_point() + 
  labs(x = "X", y = "Y") +
  ggtitle("Scatter Plot Example") +
  
  # Add diagonal line with abline
  geom_abline(intercept = 2, slope = 1, color = "red", size = 1)









