
Working with text data using Stringr: 

****STR_DETECT
- We can use the str_detect () function to see if a specific string is included in a specific word
- We use the above function with filter 

         **Example of the str_detect()**
df_colors %>% filter(str_detect(colors, "red"))

df_colors %>% mutate(has_red=str_detect(colors, "red")) %>% view
- Same format here, but we use the mutate function to create a new column name has_red and view it right away

___STR_COUNT function___

This function allows us to count the number of occurrences of a specific substring within a string.
We also use this function with the filter or mutate function in dplyr 

**df_colors %>% filter(!str_count(colors, "e"))**

The above code will give us all the colors that do not have e in them 


___STR_length FUNCTION___
- Is a function in the stringr package of R that is used to find the length of s string. 

df_colors %>% filter(str_length(colors)==8)
- In the above quote, it will show all the colors that have 8 character 









