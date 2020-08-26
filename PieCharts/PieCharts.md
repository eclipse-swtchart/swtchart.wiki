# Pie Charts

![doughnut](../images/piecharts/doughnut_chart.png)

## Description
Pie charts are often used to display percentage data.

## Types

* Pie Chart
* Doughnut Chart
* Multilevel Pie Chart
* Multilevel Doughnut Chart

## Examples

```java
	public Chart createChart(Composite parent) {

		double[] values = {337309, 131646, 128948, 100123, 81708, 70478, 58226, 47806, 4067, 265783};
		String[] labels = {"USA", "Spain", "Italy", "Germany", "China", "France", "Iran", "UK", "India", "Other"};

		Chart chart = new Chart(parent, SWT.NONE);
		chart.getTitle().setText("Doughnut Chart");
		ICircularSeries<?> circularSeries = (ICircularSeries<?>)chart.getSeriesSet().createSeries(SeriesType.DOUGHNUT, "pie series");
		circularSeries.setSeries(labels, values);
		Color color = Display.getDefault().getSystemColor(SWT.COLOR_DARK_RED);
		circularSeries.setColor("India", color);
		//
		return chart;
	}
```

## ReadyMade APIs

* [SWTChart Bundle](Basic.md)
* [SWTChart Extensions Bundle](Extension.md)