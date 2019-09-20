Bitnobi has a basic reporting package to let you visualize the data resulting from running a workflow. You can add one or more chart elements to the report, resize them and position them on the page.

Here are the elements available in the Reports editor:

| Element Type | Comments |
|----|----|
| Group | allows grouping charts, with data filtered by simple where clauses on columns. Group membership indicated by background colour. |
| [Scatter Plot Chart](#scatter-plot-chart) | displays a set of circles with one variable assigned to X, another to Y and a third to control circle size  |
| [Line Focus Chart](#line-focus-chart) | traditional x-y plot |
| [Donut Chart](#donut-chart) | displays % of total for each category |
| [Discrete Bar Chart](#discrete-bar-chart) | presents grouped data with rectangular bars with heights proportional to the values that they represent.|
| [Map Chart](#map-chart) | uses Google Maps to display either heatmap or markers |
| [Range Picker](#range-picker) | provides a slider so that user can filter data interactively |
| [Text Box](#text-box) | lets the user add text descriptions, HTML links and images to the report |

***

### Scatter Plot Chart <a name="scatter-plot-chart"></a>

[[images/scatter plot - movie industry.png]]

Here is a copy of the data used to create the above example: [[movies_data.csv]].  
Here are the parameters used to define the chart:

| Chart parameter| Parameter description | Data column or value used in example|
|----|----|----|
|Key Group (colour) |data values will be grouped by this data column and displayed with a common colour | genre |
|Data Series: X | data column to use on horizontal axis.  | rating |
|X column type | data type for horizontal axis. Can be either date or number. | number |
|Data Series: Y | data column to used for vertical axis. Must be numeric | production budget |
|Size |data column to set diameter of dot. Must be numeric | Box Office |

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

### Donut Chart

[[images/donut chart - movies by genre.png]]

Here is a copy of the data used to create the above example: [[movies_data.csv]].  
Here are the parameters used to define the chart:

| Chart parameter| Parameter description | Data column or value used in example|
|----|----|----|
|Data Series: | data column to use for grouping. Number of data points are counted and displayed as a percentage of total. | Genre |

***

### Discrete Bar Chart

[[images/discrete bar chart - movie box office receipts by genre.png]]

Here is a copy of the data used to create the above example: [[movies_data.csv]].  
Here are the parameters used to define the chart:

| Chart parameter| Parameter description | Data column or value used in example|
|----|----|----|
| Data Series: X |data column to use on horizontal axis. | Genre |
| Data Series: Y | data column to used for vertical axis. Must be numeric | Box Office (millions) |
| Metric |how to aggregate Y data if there are multiple values for the same X value. can be average, sum or count | sum |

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

