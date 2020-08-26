# Extended Pie Charts (enhanced interactivity)

## Initialise
For both Pie Chart and Doughnut Chart,
```java
    PieChart circularChart = new PieChart(Composite parent, int style);
```

## Set Data
```java
	ICircularSeriesData circularSeriesData = new CircularSeriesData();
    circularSeriesData.setSeries(String[] labels, double[] values);
    circularSeriesData.getNodeById("Element Label").addChildren(String[] childrenLabels, double  childrenValues);
```
[Set the settings](#set-series-settings), before applying the data to the chart

```java
    circularChart.addSeriesData(circularSeriesData);
```

## Set Series Settings

```java
    ICircularSettings circularSettings = circularSeriesData.getSettings();
```

### Set SeriesType
```java
    circularSettings.setSeriesType(SeriesType type);
```

### setting to render chart dynamically
```java
    circularSettings.setRedrawOnClick(boolean setRedrawOnClick);
    // set true to render chart dynamically. If false, will highlight the node on click.
```

### when false
#### on clicking on Asia
![highlight](../images/piecharts/highlightPie.png)

### when true
![multilevelWithLegend](../images/piecharts/legendMultiLevelPie.png)
#### on clicking Asia
![redrawn](../images/piecharts/redrawn_pie_chart.png)

#### setting to maximise the space utilised by the charts
```java
    circularSettings.setFillEntireSpace(boolean fillEntireSpace);
    //set true to enable
```

## Set Chart Settings

```java
	IChartSettings chartSettings = getChartSettings();
```

### Set tooltip
Displays data of the node on hover.

```java
    chartSettings.setShowLegendMarker(boolean showLegendMarker);
```
![hover pie chart](../images/piecharts/hoverPieChart.png)
