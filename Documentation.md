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


## Extensions
```org.eclipse.swtchart.extensions```