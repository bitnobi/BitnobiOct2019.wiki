Bitnobi has a basic reporting package to let you visualize the data resulting from running a workflow. You can add one or more chart elements to the report, resize them and position them on the page. 
The menu icon in the lower right-hand corner allows you to:
* add a new chart, 
* save the current report contents, 
* get general info about the report, and 
* copy the URL for this report to the clipboard.

Each chart has a title bar displaying the chart title, a properties edit button and a trash icon. Hovering over the title will pop-up a tooltip containing the description entered for that chart. 

Here are the chart types currently available in the Reports canvas. Click on the Chart Type link to jump to an example:

| Chart Type | Comments |
|----|----|
| [Pie Chart](#pie-chart) | displays % of total for each category |
| [Bar Chart](#bar-chart) | presents grouped data with rectangular bars with heights proportional to the values that they represent.|
| [Tabular Chart](#tabular-chart) | displays data as a scrollable table |
| [Map Chart](#map-chart) | uses Google Maps to display either heatmap or markers |
| [Multi-Bar Chart](#multi-bar-chart) | traditional x-y plot |
| [Multi-Series Line Chart](#multi-series-line-chart) | traditional x-y plot |
| [Text Box](#text-box) | lets the user add text descriptions, HTML links and images to the report |

***


### Pie Chart

[[images/pie chart - movies by genre.png]]

Here is a copy of the data used to create the above example: [[movies_data.csv]].  
Here are the parameters used to define the chart:

| Chart parameter| Parameter description | Data column or value used in example|
|----|----|----|
|Group By: | data column to use for grouping. Number of data points are counted and displayed as a percentage of total. | Genre |

***

### Bar Chart

[[images/bar chart - movie box office receipts by genre.png]]

Here is a copy of the data used to create the above example: [[movies_data.csv]].  
Here are the parameters used to define the chart:

| Chart parameter| Parameter description | Data column or value used in example|
|----|----|----|
| Select X Field |data column to use on horizontal axis. | Genre |
| Enter X Axis Label | label for X axis | "Genre" |
| Select Y Field | data column to used for vertical axis. Must be numeric | Box Office (millions) |
| Enter Y Axis Label | label for Y axis | "Box Office (million $)" |
| Select Metric Field |how to aggregate Y data if there are multiple values for the same X value. can be sum, mean or count | sum |

***

### Tabular Chart

[[images/tabular chart - movie box office receipts.png]]

Here is a copy of the data used to create the above example: [[movies_data.csv]].  
To minimize browser memory usage, this chart fetches a maximum of 1000 rows from the data source. 
It is possible to "page" through the entire data source using the arrow keys at the bottom of the chart.
***

### Map Chart

tbd

***

### Multi-Bar Chart

[[images/multi-bar chart - financial sample 25.png]]

Here is a copy of the data used to create the above example: [[financial_sample_25.csv]].  
Here are the parameters used to define the chart:

| Chart parameter| Parameter description | Data column or value used in example|
|----|----|----|
| Select Key Field | data column to use to segregate data. | Country |
| Select X Field |data column to use on horizontal axis. | Product |
| Enter X Axis Label | label for X axis | "Product" |
| Select Y Field | data column to used for vertical axis. Must be numeric | Units Sold |
| Enter Y Axis Label | label for Y axis | "Units Sold" |
| Select Metric Field |how to aggregate Y data if there are multiple values for the same X value. can be sum, mean or count | sum |

***

### Multi-Series Line Chart

[[images/multi-line chart - product sales over time.png]]

Here is a copy of the data used to create the above example: [[financial_sample_25.csv]].  
Here are the parameters used to define the chart:

| Chart parameter| Parameter description | Data column or value used in example|
|----|----|----|
|Select Key Field| data column to use for grouping data. A line with a different colour is generated for each group  | Product |
|Select X Field | data column to use on horizontal axis.  | Date|
|Select X axis datatype field| data type for horizontal axis. Can be either Date or Number. |Date |
|Enter X Axis Label | label string for X axis | "Date" |
|Select Y Field | data column to used for vertical axis. Must be numeric |Units Sold |
|Enter Y Axis Label | label string for X axis | "Date" |
|Metric  | how to aggregate data if there are multiple values for the same X coordinate. can be Sum, Mean or Count | Sum|

***

### Text Box

[[images/text box - example.png]]

This lets the user add text descriptions, HTML links and images to the report.
The text can be rendered with a number of pre-defined types and formats.
Pressing `Preview` hides the editing bar.

