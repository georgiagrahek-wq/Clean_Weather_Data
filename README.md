# Clean_Weather_Data
Start with a messy weather data set and transform it into a tidy table that is comprehensible. 
# First lets load the libraries so we have the tools to clean this data
library(tidyverse)
library(stringr)
# Next load the data with read_csv and assign it to "weather"
weather <- read_csv('/Users/georgiagrahek/Data sets/weather.txt')
#> Rows: 1713 Columns: 1
#> ── Column specification ────────────────────────────────────────────────────────
#> Delimiter: ","
#> chr (1): MX000017004195504TMAX  310  I  310  I  310  I  320  I  330  I  320 ...
#> 
#> ℹ Use `spec()` to retrieve the full column specification for this data.
#> ℹ Specify the column types or set `show_col_types = FALSE` to quiet this message.
# Now that we have the data loaded my goal is to look at the first ten rows
# to make sure it loaded correctly and look at it for the first time.
weather
#> # A tibble: 1,713 × 1
#>    MX000017004195504TMAX  310  I  310  I  310  I  320  I  330  I  320  I  320 …¹
#>    <chr>                                                                        
#>  1 MX000017004195504TMIN  150  I  150  I  160  I  150  I  160  I  160  I  160  …
#>  2 MX000017004195504PRCP    0  I    0  I    0  I    0  I    0  I    0  I    0  …
#>  3 MX000017004195505TMAX  310  I  310  I  310  I  300  I  300  I  300  I  310  …
#>  4 MX000017004195505TMIN  200  I  160  I  160  I  150  I  150  I  150  I  160  …
#>  5 MX000017004195505PRCP    0  I    0  I    0  I    0  I    0  I    0  I    0  …
#>  6 MX000017004195506TMAX  300  I  290  I  280  I  270  I  280  I  260  I  230  …
#>  7 MX000017004195506TMIN  160  I  160  I  150  I  140  I  160  I  150  I  150  …
#>  8 MX000017004195506PRCP  103  I  435  I  422  I    0  I  243  I   17  I    0  …
#>  9 MX000017004195507TMAX  270  I  270  I  260  I  260  I  240  I  240  I  190  …
#> 10 MX000017004195507TMIN  150  I  150  I  160  I  150  I  160  I  150  I  150  …
#> # ℹ 1,703 more rows
#> # ℹ abbreviated name:
#> #   ¹​`MX000017004195504TMAX  310  I  310  I  310  I  320  I  330  I  320  I  320  I  330  I  330  I  330  I  330  I  320  I  310  I  310  I  320  I  320  I  320  I  310  I  310  I  320  I  320  I  330  I  330  I  330  I  330  I  330  I  330  I  340  I  330  I  320  I-9999`
# This shows us the first ten rows of the data. The first row was used as the column
# name since there was non before. 
# My first interpretations of the layout of the data goes as follows:
# Layout: id (first 11 characters) then year (4) then month (2) then element (4)
# elements: TMIN TMAX and PRCP I would think is minimum-temp, maximum-temp,
# and precipitation levels and -999 are most likely NA since they are impossible values

# I want to see the dimensions of the data to know more, I will use dim()
dim(weather)
#> [1] 1713    1
# The dimensions say one column with 1713 rows
# This confirms that all the data is in a single column 
# This makes it hard to read the data when its all in a single column with no column names

# Now I want to read the data with read_lines() to read the data as a string then 
# use str_match to separate the columns with a regular expression patter
# I want to separate the first bit of data into columns based on some things I 
# pointed out earlier:
# 1st column (first 11 characters) : the first initial letters and numbers combination
# 2nd column(next 4 characters): the year
# 3rd column(next 2 characters): month
# 4th column(next 4 characters): element
# last column: the rest of the data 

# First read the data as a string with read_lines()
data <- read_lines("/Users/georgiagrahek/Data sets/weather.txt")
# Lets look to see if it loaded correctly
#data
# It looks like the data was read correctly by read_lines. The data is now in a 
# long string form for each row.

# Now lets use str_match() and create a regex pattern to split the data. 
# In plain English this regex pattern means: starting from the beginning of the string
# match the first 11 of any characters, then save the next 4,2,4, and lastly capture all
# remaining characters. We will assign this the "new_data"
new_data <- str_match(data, "^(.{11})(.{4})(.{2})(.{4})(.*)$")
# Lets look at the new data
#new_data
# Looking at the output it is in a similar format and hard to read
# To see if it worked I will use dim() to get the dimensions to see if the columns
# were separated like we wanted
dim(new_data)
#> [1] 1714    6
# The dimensions show 1714 rows and 6 columns so it worked correctly.

# Next I want to use what I did above to separate the columns put the data into
# a table.
# I will use a tibble() and index the columns and name them accordingly
# I will call this "df" for dataframe
df <- tibble(
  id = new_data[, 2],
  year = new_data[, 3],
  month = new_data[, 4],
  element = new_data[, 5],
  other = new_data[, 6]
)
# View data to see if it worked correctly 
df
#> # A tibble: 1,714 × 5
#>    id          year  month element other                                        
#>    <chr>       <chr> <chr> <chr>   <chr>                                        
#>  1 MX000017004 1955  04    TMAX    "  310  I  310  I  310  I  320  I  330  I  3…
#>  2 MX000017004 1955  04    TMIN    "  150  I  150  I  160  I  150  I  160  I  1…
#>  3 MX000017004 1955  04    PRCP    "    0  I    0  I    0  I    0  I    0  I   …
#>  4 MX000017004 1955  05    TMAX    "  310  I  310  I  310  I  300  I  300  I  3…
#>  5 MX000017004 1955  05    TMIN    "  200  I  160  I  160  I  150  I  150  I  1…
#>  6 MX000017004 1955  05    PRCP    "    0  I    0  I    0  I    0  I    0  I   …
#>  7 MX000017004 1955  06    TMAX    "  300  I  290  I  280  I  270  I  280  I  2…
#>  8 MX000017004 1955  06    TMIN    "  160  I  160  I  150  I  140  I  160  I  1…
#>  9 MX000017004 1955  06    PRCP    "  103  I  435  I  422  I    0  I  243  I   …
#> 10 MX000017004 1955  07    TMAX    "  270  I  270  I  260  I  260  I  240  I  2…
#> # ℹ 1,704 more rows
# The data frame shows all the columns that we just named so it worked correctly
# Now the data is a little easier to read but still a little confusing with the last column

# Next I want to do some data cleaning
# First by replacing the -999 with "NA" 
# I will use mutate() to manipulate the "other" column
# then str_replace_all() to replace the regex pattern "-9999" with "NA"
df <- df |> 
 mutate(other = str_replace_all(other, '-9999' , 'NA'))
# Lets check to see if it worked. We will search the data for values of -9999
# We will do this by using filter() and str_detect() to search for the value
df |> filter(str_detect(other, "-9999"))
#> # A tibble: 0 × 5
#> # ℹ 5 variables: id <chr>, year <chr>, month <chr>, element <chr>, other <chr>
# This returned an empty table. So we know that we replaced all the -9999 values with NA
# since there where non found.

# There is also non numeric values in the data that are uneaded right now so I will remove them
# I will do the same process as above but with a different regex pattern: '[A-Z]'
# which detects all letters and replaces them with nothing
df <- df |> 
  mutate(other = str_replace_all(other, '[A-Z]' , ""))
# Check:
df |> filter(str_detect(other, "[A-Z]"))
#> # A tibble: 0 × 5
#> # ℹ 5 variables: id <chr>, year <chr>, month <chr>, element <chr>, other <chr>
# This returned an empty table. So we know that we removed all the letters

# Lets also take out the unneeded spaces at the beginning of the "other" column
df <- df |> mutate(other = str_replace(other, '[\\s]+', '')) |>
  print()
#> # A tibble: 1,714 × 5
#>    id          year  month element other                                        
#>    <chr>       <chr> <chr> <chr>   <chr>                                        
#>  1 MX000017004 1955  04    TMAX    "310    310    310    320    330    320    3…
#>  2 MX000017004 1955  04    TMIN    "150    150    160    150    160    160    1…
#>  3 MX000017004 1955  04    PRCP    "0      0      0      0      0      0      0…
#>  4 MX000017004 1955  05    TMAX    "310    310    310    300    300    300    3…
#>  5 MX000017004 1955  05    TMIN    "200    160    160    150    150    150    1…
#>  6 MX000017004 1955  05    PRCP    "0      0      0      0      0      0      0…
#>  7 MX000017004 1955  06    TMAX    "300    290    280    270    280    260    2…
#>  8 MX000017004 1955  06    TMIN    "160    160    150    140    160    150    1…
#>  9 MX000017004 1955  06    PRCP    "103    435    422      0    243     17     …
#> 10 MX000017004 1955  07    TMAX    "270    270    260    260    240    240    1…
#> # ℹ 1,704 more rows
# By looking at the table we can see there is no longer spaces in front of the 
# first characters in the "other" column.

# If we look closer at the data table there are many spaces in between the values
# to separate them. These are unneeded and can be removed so we can more easily 
# put the values in separate columns eventually. 
# I will do this similarily to above. Using str_replace_all I will use the 
# regex [\\s]+ that matches one or more space characters and replaces with just 
# a single space to keep the values separated.
df <- df |> 
  mutate(other = str_replace_all(other, '[\\s]+' , " ")) |> 
  print()
#> # A tibble: 1,714 × 5
#>    id          year  month element other                                        
#>    <chr>       <chr> <chr> <chr>   <chr>                                        
#>  1 MX000017004 1955  04    TMAX    "310 310 310 320 330 320 320 330 330 330 330…
#>  2 MX000017004 1955  04    TMIN    "150 150 160 150 160 160 160 160 160 170 170…
#>  3 MX000017004 1955  04    PRCP    "0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0…
#>  4 MX000017004 1955  05    TMAX    "310 310 310 300 300 300 310 310 310 300 300…
#>  5 MX000017004 1955  05    TMIN    "200 160 160 150 150 150 160 160 170 170 170…
#>  6 MX000017004 1955  05    PRCP    "0 0 0 0 0 0 0 0 0 0 0 12 24 0 0 0 0 0 0 0 5…
#>  7 MX000017004 1955  06    TMAX    "300 290 280 270 280 260 230 270 280 280 270…
#>  8 MX000017004 1955  06    TMIN    "160 160 150 140 160 150 150 150 160 150 160…
#>  9 MX000017004 1955  06    PRCP    "103 435 422 0 243 17 0 0 0 27 0 15 292 0 28…
#> 10 MX000017004 1955  07    TMAX    "270 270 260 260 240 240 190 210 250 250 260…
#> # ℹ 1,704 more rows
# We can now see the output of the "other" column is more compact and neet. 

# Now is a good time to split up the "other" column. We can use a space as the 
# deliminator. I will use separate_wider_delim(), select the column name (other),
# the deliminator(' '), and how the new column names should be separated ('-'). 
df |> separate_wider_delim(
  other,
  delim = ' ',
  names_sep = '-')
#> Error in `separate_wider_delim()`:
#> ! Expected 32 pieces in each element of `other`.
#> ! 1190 values were too short.
#> ℹ Use `too_few = "debug"` to diagnose the problem.
#> ℹ Use `too_few = "align_start"/"align_end"` to silence this message.
# This returned an error and suggests we use the "too_few()" to fix this. Lets try this. 
df <- df |> separate_wider_delim(
  other,
  delim = ' ',
  names_sep = '-',
  too_few = 'align_start'
)
# Lets look at the result:
df
#> # A tibble: 1,714 × 36
#>    id      year  month element `other-1` `other-2` `other-3` `other-4` `other-5`
#>    <chr>   <chr> <chr> <chr>   <chr>     <chr>     <chr>     <chr>     <chr>    
#>  1 MX0000… 1955  04    TMAX    310       310       310       320       330      
#>  2 MX0000… 1955  04    TMIN    150       150       160       150       160      
#>  3 MX0000… 1955  04    PRCP    0         0         0         0         0        
#>  4 MX0000… 1955  05    TMAX    310       310       310       300       300      
#>  5 MX0000… 1955  05    TMIN    200       160       160       150       150      
#>  6 MX0000… 1955  05    PRCP    0         0         0         0         0        
#>  7 MX0000… 1955  06    TMAX    300       290       280       270       280      
#>  8 MX0000… 1955  06    TMIN    160       160       150       140       160      
#>  9 MX0000… 1955  06    PRCP    103       435       422       0         243      
#> 10 MX0000… 1955  07    TMAX    270       270       260       260       240      
#> # ℹ 1,704 more rows
#> # ℹ 27 more variables: `other-6` <chr>, `other-7` <chr>, `other-8` <chr>,
#> #   `other-9` <chr>, `other-10` <chr>, `other-11` <chr>, `other-12` <chr>,
#> #   `other-13` <chr>, `other-14` <chr>, `other-15` <chr>, `other-16` <chr>,
#> #   `other-17` <chr>, `other-18` <chr>, `other-19` <chr>, `other-20` <chr>,
#> #   `other-21` <chr>, `other-22` <chr>, `other-23` <chr>, `other-24` <chr>,
#> #   `other-25` <chr>, `other-26` <chr>, `other-27` <chr>, `other-28` <chr>, …
# The result is what we wanted. Each value is in its own column. Lets see what the
# dimmension of the new table is using dim().
dim(df)
#> [1] 1714   36
# Looking at this we can see there are 36 columns. That means there are 32 rows
# for the "other" column. This leads me to believe this data has a value for every day 
# of the month. The 32nd column is filled with NA values so it makes sense to remove it. 
# The too_few = 'align_start' padded this with NA.
# Using select() put the column name after a "!" to negate and remove the column.
df <- df |> select(!'other-32')
# We can check that this worked seeing that the dimensions of the table changed
dim(df)
#> [1] 1714   35

#lets rename the column names so that they answer a simple question: What day of the month
# I will use rename_with() and use str_replace() inside to replace columns that 
# start with "other" to "day"
df <- df |>
  rename_with(~ str_replace(.x, "^other", "day"), starts_with("other"))
# Lets look
df
#> # A tibble: 1,714 × 35
#>    id        year  month element `day-1` `day-2` `day-3` `day-4` `day-5` `day-6`
#>    <chr>     <chr> <chr> <chr>   <chr>   <chr>   <chr>   <chr>   <chr>   <chr>  
#>  1 MX000017… 1955  04    TMAX    310     310     310     320     330     320    
#>  2 MX000017… 1955  04    TMIN    150     150     160     150     160     160    
#>  3 MX000017… 1955  04    PRCP    0       0       0       0       0       0      
#>  4 MX000017… 1955  05    TMAX    310     310     310     300     300     300    
#>  5 MX000017… 1955  05    TMIN    200     160     160     150     150     150    
#>  6 MX000017… 1955  05    PRCP    0       0       0       0       0       0      
#>  7 MX000017… 1955  06    TMAX    300     290     280     270     280     260    
#>  8 MX000017… 1955  06    TMIN    160     160     150     140     160     150    
#>  9 MX000017… 1955  06    PRCP    103     435     422     0       243     17     
#> 10 MX000017… 1955  07    TMAX    270     270     260     260     240     240    
#> # ℹ 1,704 more rows
#> # ℹ 25 more variables: `day-7` <chr>, `day-8` <chr>, `day-9` <chr>,
#> #   `day-10` <chr>, `day-11` <chr>, `day-12` <chr>, `day-13` <chr>,
#> #   `day-14` <chr>, `day-15` <chr>, `day-16` <chr>, `day-17` <chr>,
#> #   `day-18` <chr>, `day-19` <chr>, `day-20` <chr>, `day-21` <chr>,
#> #   `day-22` <chr>, `day-23` <chr>, `day-24` <chr>, `day-25` <chr>,
#> #   `day-26` <chr>, `day-27` <chr>, `day-28` <chr>, `day-29` <chr>, …
# We can see that the columns are now renamed for every day of the month

# We still have some empty values. Lets convert them to NA.
# I will do this with mutate() and across() to catch all of the values
# If there is no data in a cell it will be replaced with NA
df <- df |>
  mutate(across(starts_with("day"), ~ na_if(.x, "")))
# The final data frame is cleaned and in tidy form, meaning every column answers
# a simple question making this table easy to read and interpret. 
df
#> # A tibble: 1,714 × 35
#>    id        year  month element `day-1` `day-2` `day-3` `day-4` `day-5` `day-6`
#>    <chr>     <chr> <chr> <chr>   <chr>   <chr>   <chr>   <chr>   <chr>   <chr>  
#>  1 MX000017… 1955  04    TMAX    310     310     310     320     330     320    
#>  2 MX000017… 1955  04    TMIN    150     150     160     150     160     160    
#>  3 MX000017… 1955  04    PRCP    0       0       0       0       0       0      
#>  4 MX000017… 1955  05    TMAX    310     310     310     300     300     300    
#>  5 MX000017… 1955  05    TMIN    200     160     160     150     150     150    
#>  6 MX000017… 1955  05    PRCP    0       0       0       0       0       0      
#>  7 MX000017… 1955  06    TMAX    300     290     280     270     280     260    
#>  8 MX000017… 1955  06    TMIN    160     160     150     140     160     150    
#>  9 MX000017… 1955  06    PRCP    103     435     422     0       243     17     
#> 10 MX000017… 1955  07    TMAX    270     270     260     260     240     240    
#> # ℹ 1,704 more rows
#> # ℹ 25 more variables: `day-7` <chr>, `day-8` <chr>, `day-9` <chr>,
#> #   `day-10` <chr>, `day-11` <chr>, `day-12` <chr>, `day-13` <chr>,
#> #   `day-14` <chr>, `day-15` <chr>, `day-16` <chr>, `day-17` <chr>,
#> #   `day-18` <chr>, `day-19` <chr>, `day-20` <chr>, `day-21` <chr>,
#> #   `day-22` <chr>, `day-23` <chr>, `day-24` <chr>, `day-25` <chr>,
#> #   `day-26` <chr>, `day-27` <chr>, `day-28` <chr>, `day-29` <chr>, …
Created on 2026-12-16 with reprex v2.1.1
