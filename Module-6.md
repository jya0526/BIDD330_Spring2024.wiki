###  Jacob Ahn
###  May 21, 2024
###  BIDD 330
###  Assignment 06

## Tableau Redux: An Overview of Assignment 6

# Introduction
The purpose of this write-up is to document the use of Tableau to create reports. Unlike the previous reports, these will be making greater use of Tableau’s features. Topics include the use of data extracts, table filters and calculations, and LOD expressions. Screenshots will be provided for demonstration purposes.

## Parameters and Calculated Fields/Dimensions
Parameters are customizable variables that can be used to alter constant values in calculations, filters, etc. While calculated fields utilize DAX code to create new fields/columns, parameters allow users to change how data is displayed based on certain factors. For example, creating a parameter that can toggle between state and county-level data as seen in Figure 1:


![Picture1](https://github.com/jya0526/BIDD330_Spring2024/assets/126039551/ea388ec6-658b-4c67-87c5-51ae2a845995)

However, this parameter cannot work without a dimension. Using a few lines of DAX, we can implement a custom dimension that enables the parameter to switch between the county and state level for a given graph. In this case, we implement a simple ‘if-else’ statement like in Figure2:


![Picture2](https://github.com/jya0526/BIDD330_Spring2024/assets/126039551/51dfecff-9cd7-4952-922c-7e1dab48e208)

 
Figure 2: Snippet of Dax Code used in 'H1' dimension.
Integrate the ‘H1’ dimension into either the filters or the columns/rows, and now we can switch between data for the county and state level. 

![Picture3](https://github.com/jya0526/BIDD330_Spring2024/assets/126039551/5acf30f6-f7ca-4eb6-850f-40ba8246c010)

 
Figure 3: Snippet of graph displaying state level data

![Picture4](https://github.com/jya0526/BIDD330_Spring2024/assets/126039551/3e760db7-79b4-49f6-8d76-27284a511245)

 
Figure 4: Snippet of Figure 3 graph but displaying county level data instead

