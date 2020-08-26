# Basic PieCharts and Doughnut Charts(limited interactivity)

### Pie Charts and Doughnut Charts in the SWTChart bundle support building single level and MultiLevel Charts.

## Initialising

```java
    Chart chart = new Chart(parent, SWT.NONE);
	chart.getTitle().setText("Title");
```

### The only point where the APIs for Pie Chart and Doughnut Chart differ is this.

### Pie Charts
```java
	ICircularSeries<?> circularSeries = (ICircularSeries<?>)chart.getSeriesSet().createSeries(SeriesType.PIE, "series title here");
```
### Doughnut Charts
```java
	ICircularSeries<?> circularSeries = (ICircularSeries<?>)chart.getSeriesSet().createSeries(SeriesType.DOUGHNUT, "series title here");
```

## Setting Data

### Set the base series
```java
    circularSeries.setSeries(String[] labels, double[] values);
```
Error is thrown if labels.length != values.length

![singlePie](../images/piecharts/singleLevelPie.png)

![singleLevelDoughnut](../images/piecharts/singleLevelDoughnut.png)

### Set the children of any element.
```java
    circularSeries.getNodeById("Element Label").addChildren(String[] childrenLabels, double  childrenValues);
```
![multiLevelDoughnut](../images/piecharts/multiLevelDoughnut.png)
![multiLevelPie](../images/piecharts/multiLevelPie.png)

## Set settings

### Change color of a node
```java
    circularSeries.setColor("Label of Node", Color color);
```

### Highlight a node
```java
    multiLevelPie.setHighlightedNode(multiLevelPie.getNodeById("Label"));
```

Set the highlight settings
```java
    circularSeries.setHighlightLineWidth(int width);
    circularSeries.setHighlightColor(Color color);
```

### Border settings
```java
    circularSeries.setBorderStyle(int borderStyle);
    circularSeries.setBorderWidth(int borderWidth);
    circularSeries.setBorderColor(Color color);
```

### Use the same data for different circular chart
```java
    circularSeries.setDataModel(IdNodeDataModel data);
    circularSeries.getModel();
```

### Get the node from the position
```java
    circularSeries.getPieSliceFromPosition(int x, int y);
```