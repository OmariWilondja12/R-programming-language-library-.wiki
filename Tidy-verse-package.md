The tidyverse is a collection of packages for the R programming language that are designed to work together to make data manipulation, visualization, and analysis easier and more efficient. The packages within the tidyverse share a common approach to data manipulation, which emphasizes the use of tidy data principles. This involves structuring data in a consistent and standardized way, with each variable having its own column and each observation having its own row.


Example of what’s included in the above package? 

ggplot2: for creating data visualizations
dplyr: for data manipulation
tidyr: for data tidying
readr: for reading data into R
purrr: for working with func
StringR: for working with strings data

__Left Joins in R programming: __

A left join is a type of join that includes all the rows from the first (left) data frame and only the matching rows from the second (right) data frame.

__Right_Join in R programming __

A right join is a type of join that includes all the rows from the second (right) data frame and only the matching rows from the first (left) data frame


__Inner join in R programming: __
An inner join is a type of join that only includes the rows that have matching values in both data frames being joined. In other words, it only returns the rows that have a match in both data frames.

__Full join in R programming: __
 A full join is a type of join that includes all the rows from both data frames being joined, and fills in NA (missing) values for any non-matching rows

__semi_join(): __
This function returns all the rows from the left data frame that have a match in the right data frame, based on the specified column(s). It filters the rows of the right data frame based on the match condition before joining.

__anti_join(): __
This function returns all the rows from the left data frame that do not have a match in the right data frame, based on the specified column(s). It filters the rows of the right data frame based on the non-match condition before joining.

___Pivot_Longer___
pivot_longer() is a function in the tidyr package of R that is used for converting "wide" data to "long" format.
1. Rows increase and column reduce
2. pivot_longer(
  my_data, 
  cols = age_group, 
  names_to = "age_group_range", 
  values_to = "age_group_value"
)
___Pivot_wider___
pivot_wider() is a function in the tidyr package of R that is used for converting "long" data to "wide" format.

1. sampledf= pivot_wider(df1, names_from=Faily_members, values_from=n)
2. Rows decrease and column increase




____ Face Wrap____
facet_wrap() is a function in the R programming language that is used to create a multi-panel plot by grouping the data based on a categorical variable. It is a part of the ggplot2 package, which is a popular data visualization package in R.

my_data <- data.frame(
  x = rnorm(100),
  y = rnorm(100),
  group = rep(c("A", "B"), each = 50)
)

**Example of face wrap**

library(ggplot2)
ggplot(my_data, aes(x, y)) +
  geom_point() +
  facet_wrap(~group)

Face Grid
facet_grid() is another function in the ggplot2 package in R that is similar to facet_wrap(), but it allows you to create a grid of panels based on two categorical variables


my_data <- data.frame(
  x = rnorm(200),
  y = rnorm(200),
  group = rep(c("A", "B"), each = 100),
  color = rep(c("red", "blue"), times = 100)
)

**Example of facet Grid**
library(ggplot2)

ggplot(my_data, aes(x, y)) +
  geom_point(aes(color = color)) +
  facet_grid(group ~ color)

__________When is the best time to use face Grid or wrap__________
- Use facet_wrap() when you have one categorical variable that you want to use for grouping your data.

- Use facet_grid() when you have two categorical variables that you want to use for grouping your data. 

- Use facet_wrap() or facet_grid() when you have a large amount of data that would be difficult to visualize in a single plot. By splitting the data into separate panels, you can focus on specific subsets of the data and avoid overplotting.
