1. Create a data frame with the names of all colors whose names are exactly 7 characters long. Print a summary of this data frame with the number of colors and the first and last alphabetically in the list.

Every_colors=df_colors %>% 
  filter(str_length(color)==7) %>% 
  select(color) 

2. How many of the previous color names contain no digits? Create a second data frame which eliminates the rows from your solution to the previous problem any color names which contain a digit. Print a summary of this data frame with the number of colors and the first and last alphabetically in the list.

Every_colors %>% 
  filter(!str_detect(color, "[:digit:]")) %>% 
  summarise(colors_count=n(),
            first_color=min(color),
            Last_color=max(color)) %>% 
  print()

3. Find all colors which contain consecutive letters “e”. Print a summary with a count of how many such colors there are and the first and last alphabetically.

consecutive_letter_e=df_colors %>% 
  filter(str_detect(color, "ee")) %>% 
  summarise(colors_count=n(),
            first_color=min(color),
            second_color=max(color)) %>% 
  print()


