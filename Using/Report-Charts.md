Bitnobi has a basic reporting package to let you visualize the data resulting from running a workflow. You can add one or more chart elements to the report, resize them and position them on the page.

Here are the elements available in the Reports editor:

| Element Type | Comments |
|----|----|
| [Pie Chart](#pie-chart) | displays % of total for each category |
| [Bar Chart](#bar-chart) | presents grouped data with rectangular bars with heights proportional to the values that they represent.|
| [Tabular Chart](#tabular-chart) | displays data as a scrollable table |
| [Map Chart](#map-chart) | uses Google Maps to display either heatmap or markers |
| [Multi-Bar Chart](#multi-bar-chart) | traditional x-y plot |
| [Multi-Series Line Chart](#multi-series-line-chart) | traditional x-y plot |
| [Donut Chart](#donut-chart) | displays % of total for each category |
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

[[images/map chart - mlocation data.png]]

Here is a copy of the data used to create the above example: [[mlocation1.json]].  
Here are the parameters used to define the chart:

| Chart parameter| Parameter description | Data column used in example|
|----|----|----|
| Type: | how to mark the data points on the map. Can be markers or heatmap. | heatmap |
| Lattitude: | data column to use to provide lattitude. |lattitude |
| Longitude: | data column to use to provide longitude. |longitude |
| Data: | data column to use as text in pop up tag for markers. |deviceName |

***

### Multi-Bar Chart

[[images/multi-bar chart - sales by product segregated by country.png]]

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

### Line Focus Chart

[[images/line focus chart - music industry data.png]]

Here is a copy of the data used to create the above example: [[music_industry_time_series.csv]].  
Here are the parameters used to define the chart:

| Chart parameter| Parameter description | Data column or value used in example|
|----|----|----|
|Key Group | data column to use for grouping data. A line with a different colour is generated for each group  | media |
|Data Series: X | data column to use on horizontal axis.  | year |
|X column type | data type for horizontal axis. Can be either date or number. |date |
|Data Series: Y | data column to used for vertical axis. Must be numeric |market share |
|Metric  | how to aggregate data if there are multiple values for the same X coordinate. can be average, sum or count | average |


***

### Range Picker

[[images/Range Picker - music industry data.png]]

In this example, we use the Range Picker to control the Year range for music industry data displayed in a Line Focus Chart. Here is a copy of the data used to create the above example: [[music_industry_time_series.csv]].  
Here are the parameters used to define the chart:

| Chart parameter| Parameter description | Data column or value used in example|
|----|----|----|
| Range Source: |data column to filter | Year |
| Range Type: |data type of column. Must be date or number. | date |

### Text Box

[[images/text box example.png]]

This lets the user add text descriptions, HTML links and images to the report.
The text can be rendered with a number of pre-defined types and formats.

