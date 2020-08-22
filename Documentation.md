# Documentation
The documentation is splitted into the basic and to the additional bundles.

## Basic
```org.eclipse.swtchart```

[http://www.swtchart.org/doc/index.html](http://www.swtchart.org/doc/index.html)


### Getting started

#### Installation

To use SWTChart as Eclipse plug-in, you can install it through update site:

1. open Add Repository dialog with Help > Install New Software... > Add...
2. specify update site shown at download page (e.g. https://download.eclipse.org/swtchart/releases/0.12.0/repository), and press Add button.
3. select Eclipse SWTChart, and press Next / Finish button.

To use SWTChart as standalone Java application without Eclipse, you can download jar files from download page and add to classpath.

#### How to show an empty chart

As a usual SWT widget, instantiate the class org.eclipse.swtchart.Chart giving a composite control and a style of control.

```java
new Chart(composite, SWT.NONE);
```

That's it. An empty chart will be shown as below.

![emptychart](images/documentation/emptychart.png)

#### How to show series

Next step is to show series on chart. Let's show the following double array as a line chart.

```java
double[] ySeries = { 0.3, 1.4, 1.3, 1.9, 2.1 };
```

1. Get a series set which is a container of series.

```java
ISeriesSet seriesSet = chart.getSeriesSet();
```

2. Create a series giving a series type and a series identifier.

This time, you will show a line chart, so the series type is SeriesType.LINE, while the identifier can be any string like "line series".

```java
ISeries series = seriesSet.createSeries(SeriesType.LINE, "line series");
```

3. Set the array for Y series.

```java
series.setYSeries(ySeries);
```

Now, line series is shown on chart.

![unscaled_linechart](images/documentation/unscaled_linechart.png)


The range for X and Y axis is still 0 ~ 1. It should be adjusted so that series are fully shown.

4. Get an axis set which is a container of axes.

```java
IAxisSet axisSet = chart.getAxisSet();
```

5. Adjust the range for all axes.

```java
axisSet.adjustRange();
```

Finally, series are fully shown.

![linechart](images/documentation/linechart.png)


### Concepts

#### Overview

As described in the class diagram below, Chart is composed of Legend, Title, Axis Set and Series Set. Axis Set and Series Set are a container of axes and series respectively. Axis is composed of Grid, Title and Axis Tick. Series has Series Label.

![class_diagram](images/documentation/class_diagram.png)

#### Chart

##### Plot Area

Plot Area is an area where series are drawn.

![plot_area](images/documentation/plot_area.png)

Since plot area is ```org.eclipse.swt.widgets.Composite```, you can add key/mouse listeners or pop up menus on it.

```java
Composite composite = chart.getPlotArea();
composite.addListener(SWT.MouseDown, new Listener() {
    public void handleEvent(Event event) {
        //
    }
});
```

##### Background

Background of chart is a background color except for legend and prot area. The background is set with org.eclipse.swt.graphics.Color.

![background](images/documentation/background.png)

The folowing example code sets the background to light red.

```java
Color color = new Color(Display.getDefault(), 255, 128, 128);
chart.setBackground(color);
```

##### Background in Plot Area

Background in Plot Area is a background color in plot area. The background is set with ```org.eclipse.swt.graphics.Color```.

![background_in_plotarea](images/documentation/background_in_plotarea.png)

The folowing example code sets the background in plot area to light red.

```java
Color color = new Color(Display.getDefault(), 255, 128, 128);
chart.setBackgroundInPlotArea(color);
```

##### Orientation

Orientation of chart is a state indicating whether chart orientation is horizontal or vertical. The horizontal orientation means that the direction of X axis (Jan, Feb, Mar,...) is horizontal as shown on the left hand side in the screenshot below. The vertical orientation means that the direction of X axis is vertical as shown on the right hand side in the screenshot.

The orientation is set with the following value.

| Description             | Value          |
| :---                    |     :----:     |
| horizontal orientation  | SWT.HORIZONTAL |
| vertical orientation    | SWT.VERTICAL   |

![orientation](images/documentation/orientation.png)

The folowing example code sets the vertical orientation.

```java
chart.setOrientation(SWT.VERTICAL);
```

#### Axis Set

Axis Set is a container of axes.

The folowing example code gets axis set from chart.

```java
IAxisSet axisSet = chart.getAxisSet();
```

##### Axis Id

Axis Id is an identifier of axis. By default, axis set has X axis and Y axis with axis id 0. SWTChart supports multiple axes (e.g. having one X Axis and two Y axes), and axis id will be automatically assigned when creating additional axes.

```java
int axisId = axisSet.createYAxis();
```

You can get an axis from axis set with axis id as below.

```java
IAxis yAxis = axisSet.getYAxis(axisId);
```

You can delete the created axis in axis set with axis id as below.

```java
axisSet.deleteYAxis(axisId);
```

##### Adjust Range

Adjust Range of axis set is an operation to adjust the range of all axes so that all series are fully shown. If you want to adjust the range of only a certain axis, please refer to [TODO LINK](###-axis-set) 2.4.5.

![adjust_range](images/documentation/adjust_range.png)

```java
axisSet.adjustRange();
```

##### Zoom

Zoom of axis set is an operation to zoom in or out the range of all axes. If you want to zoom only a certain axis, please refer to [TODO LINK](###-axis-set) 2.4.6.

![zoom.png](images/documentation/zoom.png)

```java
axisSet.zoomIn();
axisSet.zoomOut();
```


## Extensions
```org.eclipse.swtchart.extensions```