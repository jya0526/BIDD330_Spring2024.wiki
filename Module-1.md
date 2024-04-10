
# Assignment 01 Writeup


## The Power of BI: An Overview of Assignment 1

### Introduction
The purpose of this write-up is to document my use of Power BI for this week’s assignment. As part of the first assignment of the course, this document will outline how to build the Power BI application in as much detail as possible. Screenshots will be provided for the convenience and aid of the reader(s). 

### The Report View
The Report View is responsible for viewing and creating reports from data organized by databases. 

![image](https://github.com/jya0526/BIDD330_Spring2024/assets/126039551/57b4aac9-47b7-4b01-a2e3-9427389391a9)
_Figure 1: Snippet of the report view used for HW1. Note the various measures to the right-most side._

Here, we can create graphs, cards, and other interactive visualizations that depict various statistics. In this case, we have a donut chart depicting various measures for unemployment, covid cases, what state/country they occurred in, etc. In addition, we have both regular and “slicer” cards for depicting other datapoints not shown on the donut chart. Regular cards are used to showcase miscellaneous datapoints such as the number of distinct states and countries. Slicer cards meanwhile are used to filter datapoints in a graph based on specified criteria. The slicer cards in this case are the ones with dropdown menus to the left that filter our data by country, state, and/or date range. 

### The Model View
The Model View showcases all the tables, columns, and relationships/joins in our model.  

![image](https://github.com/jya0526/BIDD330_Spring2024/assets/126039551/eaf2ee3a-a994-4028-885d-cda4220bf0d9)
_Figure 2: Note all the relationships between the tables._

Besides tracking our model, we can also make changes such as adding new tables or establishing new relationships. In this case, we established relationships between the various tables. The 1-* represents a one-to-many relationship between the tables. We also made a separate table for housing custom project measures for use in the report view.  
### Table View
Table view is where we view all the rows of data from each table. 
![image](https://github.com/jya0526/BIDD330_Spring2024/assets/126039551/71eacc4b-83a2-41f8-82c3-629c026904af)

_Figure 3: Snippet of the view for the DimDate Table_

Like Microsoft Pivot Tables, we can view each individual row of data and organize/filter them based on specific criteria. In this case, we mainly cleaned up the formatting for some columns such as “TheDate” for ease of viewing. 

PowerBI Application Link:
https://app.powerbi.com/groups/777f92d5-bef3-4145-92de-7ca2a66d192b/reports/1e5c4d9f-260f-4fcd-8fb8-3cf3addb7996/ReportSection?experience=power-bi

