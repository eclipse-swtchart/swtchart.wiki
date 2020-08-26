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
| :---                    |          ----: |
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

Adjust Range of axis set is an operation to adjust the range of all axes so that all series are fully shown. If you want to adjust the range of only a certain axis, please refer to [Axis: Adjust Range](###-axis).

![adjust_range](images/documentation/adjust_range.png)

```java
axisSet.adjustRange();
```

##### Zoom

Zoom of axis set is an operation to zoom in or out the range of all axes. If you want to zoom only a certain axis, please refer to [Axis: Zoom](###-axis).

![zoom.png](images/documentation/zoom.png)

```java
axisSet.zoomIn();
axisSet.zoomOut();
```

#### Axis

##### Direction

Direction of axis can be either X or Y. The direction cannot be changed once it is set when axis is created. Even if changing the orientation of chart, the direction of axis is persistent.

##### Position

Position of axis can be either primary or secondary. Primary means the position at bottom or left side of chart, while secondary means the position top or right side of chart. By default, the position is primary.

The position is set with the following enum value.

| Description         | Value              |
| :---                |              ----: |
| primary position    | Position.Primary   |
| secondary position  | Position.Secondary |

![position](images/documentation/position.png)

The folowing example code changes the position of Y axis from primary to secondary.

```java
IAxis yAxis = axisSet.getYAxis(0);
yAxis.setPosition(Position.Secondary);
```

##### Range

Range of axis is a range shown on plot area.

The folowing example code sets the range of X axis between 1.5 and 3.5.

```java
IAxis xAxis = axisSet.getXAxis(0);
xAxis.setRange(new Range(1.5, 3.5));
```

##### Log Scale

Log Scale is a state that the axis scale is logarithmic.

![logscale](images/documentation/logscale.png)

The folowing example code enables the log scale for Y axis.

```java
IAxis yAxis = axisSet.getYAxis(0);
yAxis.enableLogScale(true);
```

##### Adjust Range

Adjust Range of axis is an operation to adjust the range of axis.

![adjust_yrange](images/documentation/adjust_yrange.png)

The folowing example code adjusts the range of Y axis.

```java
IAxis yAxis = axisSet.getYAxis(0);
yAxis.adjustRange();
```

##### Zoom

Zoom of axis is an operation to zoom in or out the range of axis.

![zoom_y](images/documentation/zoom_y.png)

The folowing example code zooms in and out the range of Y axis.

```java
IAxis yAxis = axisSet.getYAxis(0);
yAxis.zoomIn();
yAxis.zoomOut();
```

The folowing example code zooms in and out the range of Y axis at the given coordinate instead of at center of axis range.

```java
IAxis yAxis = axisSet.getYAxis(0);
yAxis.zoomIn(0.5);
yAxis.zoomOut(0.5);
```

##### Scroll

Scroll of axis is an operation to scroll up or down the range of axis.

![scroll](images/documentation/scroll.png)

The folowing example code scrolls up or down the range of Y axis.

```java
IAxis yAxis = axisSet.getYAxis(0);
yAxis.scrollUp();
yAxis.scrollDown();
```

##### Category

Category is a type of axis to show a chart categorizing multile series. It retuires category series to be shown as tick labels on axis.

![category](images/documentation/category.png)

The folowing example code enables a category axis with cagegory series (Jan, Feb,...).

```java
IAxis xAxis = axisSet.getXAxis(0);
xAxis.setCategorySeries(new String[] { "Jan", "Feb", "Mar", "Apr", "May" });
xAxis.enableCategory(true)
```


#### Axis Tick

##### Foreground

Foreground of axis tick is a color of axis tick marks and labels. The foreground is set with ```org.eclipse.swt.graphics.Color```.

![axistick_foreground](images/documentation/axistick_foreground.png)

The folowing example code sets the foreground color of X axis tick to red.

```java
IAxisTick xTick = axisSet.getXAxis(0).getTick();

Color color = new Color(Display.getDefault(), 255, 0, 0);
xTick.setForeground(color);
```

##### Font

Font of axis tick is a font of axis tick labels which is set with org.eclipse.swt.graphics.Font.

![axistick_font](images/documentation/axistick_font.png)

The folowing example code sets the font size of X axis tick to 14 points.

```java
IAxisTick xTick = axisSet.getXAxis(0).getTick();

Font font = new Font(Display.getDefault(), "Tahoma", 14, SWT.BOLD);
xTick.setFont(font);
```

##### Visibility

Visibility of axis tick is a state indicating whether to show axis line, axis tick marks and labels.

![axistick_visibility](images/documentation/axistick_visibility.png)

The folowing example code sets the X axis tick invisible.

```java
IAxisTick xTick = axisSet.getXAxis(0).getTick();
xTick.setVisible(false);
```

##### Tick Mark Step Hint

Tick Mark Step Hint is a property to give a hint for calculating the size of tick mark step.

![axistick_stephint](images/documentation/axistick_stephint.png)

The folowing example code sets the tick mark step hint to 20 pixels.

```java
IAxisTick xTick = axisSet.getXAxis(0).getTick();
xTick.setTickMarkStepHint(20);
```

##### Format

Format is a property to format the axis tick labels. java.text.DecimalFormat and java.text.DateFormat should be used for double[] and java.util.Date[] respectively.

![axistick_format](images/documentation/axistick_format.png)

The folowing example code sets the format for double array to attach the unit "M" to Y axis tick value.

```java
IAxisTick yTick = axisSet.getYAxis(0).getTick();
yTick.setFormat(new DecimalFormat("#####.#M"));
```

The folowing example code sets the format for Date array to show hour and minute.

```java
lineSeries.setXDateSeries(xSeries); // xSeries is an array of java.util.Date
IAxisTick xTick = axisSet.getXAxis(0).getTick();

DateFormat format = new SimpleDateFormat("HH:mm");
xTick.setFormat(format);
```


#### Grid

##### Foreground

Foreground of grid is a color of grid line which is set with ```org.eclipse.swt.graphics.Color```.

![grid_foreground](images/documentation/grid_foreground.png)

The folowing example code sets the foreground of X grid to red.

```java
IGrid xGrid = axisSet.getXAxis(0).getGrid();

Color color = new Color(Display.getDefault(), 255, 0, 0);
xGrid.setForeground(color);
```

##### Style

Style of grid is a line style of grid line defined with the enum LineStyle.

| Description   | Value                | Style                                           |
| :---          |                ----: |                                           ----: |
| solid         | LineStyle.SOLID      | ![solid](images/documentation/solid.png)        |
| dash          | LineStyle.DASH       | ![dash](images/documentation/dash.png)          |
| dot           | LineStyle.DOT        | ![dot](images/documentation/dot.png)            |
| dash dot      | LineStyle.DASHDOT    | ![dashdot](images/documentation/dashdot.png)    |
| dash dot dot  | LineStyle.DASHDOTDOT | ![dashdotdot](images/documentation/dashdot.png) |
| none          | LineStyle.NONE       |                                                 |

The folowing example code sets the line style of X grid to solid.

```java
IGrid xGrid = axisSet.getXAxis(0).getGrid();
xGrid.setStyle(LineStyle.SOLID);
```


#### Series Set

Series Set is a container of series.

The folowing example code gets series set from chart.

```java
ISeriesSet seriesSet = chart.getSeriesSet();
```

##### Series Id

Series Id is an identifier of series. When creating series, series type and series id have to be given.

```java
String seriesId = "line series";
ISeries series = seriesSet.createSeries(SeriesType.LINE, seriesId);
```

You can get series from series set with series id as below.

```java
ISeries series = seriesSet.getSeries(seriesId);
```

You can delete series in series set with series id as below.

```java
seriesSet.deleteSeries(seriesId);
```

##### Series Order

Series Order is an order to draw series on chart. Typically, the series order can be important when enabling stack series or when series is overlaid by other series.

The series order is determined by the order of creating series, and can be re-ordered with following methods.

```java
seriesSet.bringForward("line series");
seriesSet.sendBackward("line series");
seriesSet.bringToFront("line series");
seriesSet.sendToBack("line series");
```


#### Series

##### Visibility

Visibility of series is a state indicating whether to show series.

The folowing example code sets the series invisible.

```java
ISeries series = seriesSet.getSeries(seriesId);
series.setVisible(false);
```

##### Series Type

Series Type is a property which can be either line series SeriesType.LINE or bar series SeriesType.BAR. When creating series, series type and series id have to be given.

```java
String seriesId = "line series";
ISeries series = seriesSet.createSeries(SeriesType.BAR, seriesId);
```

##### Stack

Stack of series is a property to stack multiple series.

![stack](images/documentation/stack.png)

The folowing example code stacks the bar series.

```java
barSeries1.enableStack(true);
barSeries2.enableStack(true);
```


#### Line Series

##### Symbol Type

Symbol Type is a tyle of plot symbol defined with the enum PlotSymbolType.

| Description       | Value                            | Style                                                            |
| :---              |                            ----: |                                                            ----: |
| circle            | PlotSymbolType.CIRCLE            | ![circle](images/documentation/circle.png)                       |
| square            | PlotSymbolType.SQUARE            | ![square](images/documentation/square.png)                       |
| diamond           | PlotSymbolType.DIAMOND           | ![diamond](images/documentation/diamond.png)                     |
| triangle          | PlotSymbolType.TRIANGLE          | ![triangle](images/documentation/triangle.png)                   |
| inverted triangle | PlotSymbolType.INVERTED_TRIANGLE | ![inverted_triangle](images/documentation/inverted_triangle.png) |
| cross             | PlotSymbolType.CROSS             | ![cross](images/documentation/cross.png)                         |
| plus              | PlotSymbolType.PLUS              | ![plus](images/documentation/plus.png)                           |
| none              | PlotSymbolType.NONE              |                                                                  |

![symboltype](images/documentation/symboltype.png)

The folowing example code sets the symbol type to square.

```java
series.setSymbolType(PlotSymbolType.SQUARE);
```

##### Symbol Size

Symbol Size is a side length of square to draw series symbol. If symbol type is circle, symbol size is equal to diameter.

![symbolsize](images/documentation/symbolsize.png)

The folowing example code sets the symbol size to 6 pixels.

```java
series.setSymbolSize(6);
```

##### Symbol Color

Symbol Color is a color of series symbol which is set with ```org.eclipse.swt.graphics.Color```.

![symbolcolor](images/documentation/symbolcolor.png)

The folowing example code sets the symbol color to red.

```java
Color color = new Color(Display.getDefault(), 255, 0, 0);
series.setSymbolColor(color);
```

The following example code sets the different symbol color for each data point.

```java
Color[] colors = ...
series.setSymbolColor(colors);
```

##### Line Style

Line Style of line series is a line style defined with the enum ```LineStyle```.

| Description   | Value                | Style                                           |
| :---          |                ----: |                                           ----: |
| solid         | LineStyle.SOLID      | ![solid](images/documentation/solid.png)        |
| dash          | LineStyle.DASH       | ![dash](images/documentation/dash.png)          |
| dot           | LineStyle.DOT        | ![dot](images/documentation/dot.png)            |
| dash dot      | LineStyle.DASHDOT    | ![dashdot](images/documentation/dashdot.png)    |
| dash dot dot  | LineStyle.DASHDOTDOT | ![dashdotdot](images/documentation/dashdot.png) |
| none          | LineStyle.NONE       |                                                 |

![series_linestyle](images/documentation/series_linestyle.png)

The folowing example code sets the line style to dot.

```java
series.setLineStyle(LineStyle.DOT);
```

##### Line Color

Line Color is a color of line series which is set with ```org.eclipse.swt.graphics.Color```.

![series_linecolor](images/documentation/series_linecolor.png)

The folowing example code sets the line color to red.

```java
Color color = new Color(Display.getDefault(), 255, 0, 0);
series.setLineColor(color);
```

##### Line Width

Line Width of line series is a width to draw line and plot symbol.

![series_linewidth](images/documentation/series_linewidth.png)

The folowing example code sets the line width to 3 pixels.

```java
series.setLineWidth(3);
```

##### Anti-Aliasing

Anti-Aliasing of line series is a property to set the anti-aliasing value for drawing line of line series.

The anti-aliasing is set with the following value.

| Description               | Value       |
| :---                      |       ----: |
| enable anti-aliasing      | SWT.ON      |
| disable anti-aliasing     | SWT.OFF     |
| set anti-aliasing default | SWT.DEFAULT |

If number of data points is too large, the series is drawn as a collection of dots rather than lines. In this case, the anti-alias doesn't really make effect, and just causes performance degradation. Therefore, client code may automatically enable/disable the anti-alias for each series depending on the number of data points, or alternatively may let end-user configure it.

The folowing example code enables anti-aliasing for line series.

```java
series.setAntialias(SWT.ON);
```

##### Area

Area of line series is a property to fill between line series and axis with color. If there are multiple stacked series with category axis, the area between line series will be filled.

![series_area](images/documentation/series_area.png)

The folowing example code enables the area chart.

```java
series.enableArea(true);
```

##### Step

Step of line series is a property to show line with step.

![series_step](images/documentation/series_step.png)

The folowing example code enables the step chart.

```java
series.enableStep(true);
```


#### Bar Series

##### Bar Padding

Bar Padding is a padding size of bar in percentage. By default, the bar padding is 20%.7

![series_barpadding](images/documentation/series_barpadding.png)

The folowing example code sets the bar padding to 50%.

```java
series.setBarPadding(50);
```

##### Bar Color

Bar Color is a color of bar series which is set with ```org.eclipse.swt.graphics.Color```.

![series_barcolor](images/documentation/series_barcolor.png)

The folowing example code sets the bar color to right green.

```java
Color color = new Color(Display.getDefault(), 80, 240, 180);
series.setBarColor(color);
```


#### Series Label

Series Label is a label shown next to each plot.

```java
ISeriesLabel seriesLabel = series.getLabel();
```

##### Format

Format is a format defined in ```java.text.DecimalFormat``` to show series label.

![serieslabel_format](images/documentation/serieslabel_format.png)

The folowing example code sets the format of series label to show with fixed point numbers.

```java
seriesLabel.setFormat("##.0");
```

The folowing example code sets the different format for each data point.

```java
String[] formats = ...
seriesLabel.setFormat(formats);
```


##### Foreground

Foreground of series label is a color of series label which is set with ```org.eclipse.swt.graphics.Color```.

![serieslabel_foreground](images/documentation/serieslabel_foreground.png)

The folowing example code sets the color of series label to red.

```java
Color color = new Color(Display.getDefault(), 255, 0, 0);
seriesLabel.setForeground(color);
```

##### Font

Font of series label is set with ```org.eclipse.swt.graphics.Font```.

![serieslabel_font](images/documentation/serieslabel_font.png)

The folowing example code sets the font of series label.

```java
Font font = new Font(Display.getDefault(), "Tahoma", 10, SWT.BOLD);
seriesLabel.setFont(font);
```

##### Visibility

Visibility of series label is a state indicating whether to show series label.

The folowing example code sets the series label invisible.

```java
seriesLabel.setVisible(false);
```


#### Error Bar

Error Bar is an bar typically used to indicate standard deviation or standard error.

```java
ISeries series = ...
IErrorBar xErrorBar = series.getXErrorBar();
IErrorBar yErrorBar = series.getYErrorBar();
```

##### Type

Type of error bar is a property defined with the enum ```ErrorBarType```.

| Description   | Value                | Style                                                        |
| :---          |                ----: |                                                        ----: |
| both          | ErrorBarType.BOTH    | ![error_bar_both](images/documentation/error_bar_both.png)   |
| plus          | ErrorBarType.PLUS    | ![error_bar_plus](images/documentation/error_bar_plus.png)   |
| minus         | ErrorBarType.MINUS   | ![error_bar_minus](images/documentation/error_bar_minus.png) |

![error_bar_type](images/documentation/error_bar_type.png)

The folowing example code sets the error bar type to both.

```java
yErrorBar.setType(ErrorBarType.BOTH);
```

##### Color

Color of error bar is set with ```org.eclipse.swt.graphics.Color```.

![error_bar_color](images/documentation/error_bar_color.png)

The folowing example code sets the color of error bar to red.

```java
Color color = new Color(Display.getDefault(), 255, 0, 0);
yErrorBar.setColor(color);
```

##### Line Width

Line Width is a width to draw line of error bar.

![error_bar_linewidth](images/documentation/error_bar_linewidth.png)

The folowing example code sets the line width to 3 pixels.

```java
yErrorBar.setLineWidth(3);
```

##### Error Value

Error Value can be set either as a common value for all data points or as different plus/minus value for each data point.

The folowing example code sets the error 0.1 for all data points.

```java
yErrorBar.setError(0.1);
```

The folowing example code sets the different error for each data point.

```java
yErrorBar.setPlusErrors(plusErrors);// plusError is an array of double
yErrorBar.setMinusErrors(minusErrors);// minusError is an array of double
```

##### Visibility

Visibility of error bar is a state indicating whether to show error bar.

The folowing example code sets the series label visible.

```java
yErrorBar.setVisible(true);
```


#### Legend

Legend is a legend shown next to plot area.

```java
ILegend legend = chart.getLegend();
```

##### Position

Position of legend can be set with the following enum value.

| Description               | Value       |
| :---                      |       ----: |
| top      | SWT.TOP      |
| bottom     | SWT.BOTTOM     |
| left | SWT.LEFT |
| right | SWT.RIGHT |

![legend_position](images/documentation/legend_position.png)

The folowing example code changes the position of legend from right to top.

```java
legend.setPosition(SWT.TOP);
```

##### Foreground

Foreground of legend is a color of series ids on legend which is set with ```org.eclipse.swt.graphics.Color```.

![legend_foreground](images/documentation/legend_foreground.png)

The folowing example code sets the foreground color of legend to red.

```java
Color color = new Color(Display.getDefault(), 255, 0, 0);
legend.setForeground(color);
```

##### Background

Background of legend is a background color of legend area which is set with ```org.eclipse.swt.graphics.Color```.

![legend_background](images/documentation/legend_background.png)

The folowing example code sets the background color of legend to green.

```java
Color color = new Color(Display.getDefault(), 80, 240, 180);
legend.setBackground(color);
```

##### Font

Font of legend is a font of series ids on legend which is set with ```org.eclipse.swt.graphics.Font```.

![legend_font](images/documentation/legend_font.png)

The folowing example code sets the font size of legend to 12 points.

```java
Font font = new Font(Display.getDefault(), "Tahoma", 12, SWT.BOLD);
legend.setFont(font);
```

##### Visibility

Visibility of legend is a state indicating whether to show legend.

The folowing example code sets the legend visible.

```java
legend.setVisible(true);
```


#### Title

Title is shown at the top of chart as a chart title, and also shown at each title as a axis title.

The folowing example code gets the graph title, X axis title and Y axis title.

```java
ITitle graphTitle = chart.getTitle();
ITitle xAxisTitle = xAxis.getTitle();
ITitle yAxisTitle = yAxis.getTitle();
```

##### Text

Text of title is set with ```java.lang.String```.

![title](images/documentation/title.png)

The folowing example code sets the text of graph title, X axis title and Y axis title.

```java
graphTitle.setText("Chart");
xAxisTitle.setText("X Axis");
yAxisTitle.setText("Y Axis");
```

##### Foreground

Foreground of title is a color of title which is set with ```org.eclipse.swt.graphics.Color```.

![title_foreground](images/documentation/title_foreground.png)

The folowing example code sets the foreground of titles to red.

```java
Color color = new Color(Display.getDefault(), 255, 0, 0);
graphTitle.setForeground(color);
xAxisTitle.setForeground(color);
yAxisTitle.setForeground(color);
```

##### Font

Font of title is set with ```org.eclipse.swt.graphics.Font```.

![title_font](images/documentation/title_font.png)

The folowing example code sets the font size of title to 16 points, and sets the font style to italic.

```java
Font font = new Font(Display.getDefault(), "Tahoma", 16, SWT.ITALIC);
graphTitle.setFont(font);
xAxisTitle.setFont(font);
yAxisTitle.setFont(font);
```

##### Visibility

Visibility of title is a state indicating whether to show title.

The folowing example code sets the titles invisible.

```java
graphTitle.setVisible(false);
xAxisTitle.setVisible(false);
yAxisTitle.setVisible(false);
```


#### Examples

##### Showing line chart

```java
// create a chart
Chart chart = new Chart(composite, SWT.NONE);

// set titles
chart.getTitle().setText("Line Chart Example");
chart.getAxisSet().getXAxis(0).getTitle().setText("Data Points");
chart.getAxisSet().getYAxis(0).getTitle().setText("Amplitude");

// create line series
ILineSeries lineSeries = (ILineSeries) chart.getSeriesSet()
    .createSeries(SeriesType.LINE, "line series");
lineSeries.setYSeries(ySeries);

// adjust the axis range
chart.getAxisSet().adjustRange();
```

##### Showing bar series

```java
// create a chart
Chart chart = new Chart(composite, SWT.NONE);

// set titles
chart.getTitle().setText("Bar Chart Example");
chart.getAxisSet().getXAxis(0).getTitle().setText("Data Points");
chart.getAxisSet().getYAxis(0).getTitle().setText("Amplitude");

// create bar series
IBarSeries barSeries = (IBarSeries) chart.getSeriesSet()
    .createSeries(SeriesType.BAR, "bar series");
barSeries.setYSeries(ySeries);

// adjust the axis range
chart.getAxisSet().adjustRange();
```

##### Showing scatter chart

```java
// create a chart
Chart chart = new Chart(composite, SWT.NONE);

// set titles
chart.getTitle().setText("Scatter Chart Example");
chart.getAxisSet().getXAxis(0).getTitle().setText("Score A");
chart.getAxisSet().getYAxis(0).getTitle().setText("Score B");

// create scatter series
ILineSeries scatterSeries = (ILineSeries) chart.getSeriesSet()
        .createSeries(SeriesType.LINE, "scatter series");
scatterSeries.setLineStyle(LineStyle.NONE);
scatterSeries.setXSeries(xSeries);
scatterSeries.setYSeries(ySeries);

// adjust the axis range
chart.getAxisSet().adjustRange();
```

##### Showing area chart

```java
// create a chart
Chart chart = new Chart(composite, SWT.NONE);

// set titles
chart.getTitle().setText("Area Chart Example");

// create line series
ILineSeries lineSeries1 = (ILineSeries) chart.getSeriesSet()
        .createSeries(SeriesType.LINE, "line series 1");
scatterSeries.setYSeries(ySeries1);
lineSeries1.setLineColor(Display.getDefault().getSystemColor(
                SWT.COLOR_RED));
lineSeries1.enableArea(true);

ILineSeries lineSeries2 = (ILineSeries) chart.getSeriesSet()
        .createSeries(SeriesType.LINE, "line series 2");
lineSeries2.setYSeries(ySeries2);
lineSeries2.enableArea(true);

// adjust the axis range
chart.getAxisSet().adjustRange();
```

##### Showing step chart

```java
// create a chart
Chart chart = new Chart(composite, SWT.NONE);

// set titles
chart.getTitle().setText("Step Chart Example");

// create line series
ILineSeries lineSeries = (ILineSeries) chart.getSeriesSet()
        .createSeries(SeriesType.LINE, "line series");
lineSeries.setYSeries(ySeries);
lineSeries.setSymbolType(PlotSymbolType.NONE);
lineSeries.enableStep(true);

// adjust the axis range
chart.getAxisSet().adjustRange();
```

##### Showing stack series

```java
// create a chart
Chart chart = new Chart(composite, SWT.NONE);

// set titles
chart.getTitle().setText("Stack Series Example");
chart.getAxisSet().getXAxis(0).getTitle().setText("Month");
chart.getAxisSet().getYAxis(0).getTitle().setText("Amplitude");

// set category
chart.getAxisSet().getXAxis(0).enableCategory(true);
chart.getAxisSet().getXAxis(0).setCategorySeries(
        new String[] { "Jan", "Feb", "Mar", "Apr", "May" });

// create bar series
IBarSeries barSeries1 = (IBarSeries) chart.getSeriesSet().createSeries(
        SeriesType.BAR, "bar series 1");
barSeries1.setYSeries(ySeries1);
barSeries1.setBarColor(Display.getDefault().getSystemColor(
                SWT.COLOR_GREEN));

IBarSeries barSeries2 = (IBarSeries) chart.getSeriesSet().createSeries(
        SeriesType.BAR, "bar series 2");
barSeries2.setYSeries(ySeries2);

// enable stack series
barSeries1.enableStack(true);
barSeries2.enableStack(true);

// adjust the axis range
chart.getAxisSet().adjustRange();
```

##### Showing axis with log scale

```java
// create a chart
Chart chart = new Chart(composite, SWT.NONE);

// set titles
chart.getTitle().setText("Log Scale Example");
chart.getAxisSet().getXAxis(0).getTitle().setText("Data Points");
chart.getAxisSet().getYAxis(0).getTitle().setText("Amplitude");

// create line series
ILineSeries lineSeries = (ILineSeries) chart.getSeriesSet()
        .createSeries(SeriesType.LINE, "line series");
lineSeries.setYSeries(ySeries);

// set log scale
chart.getAxisSet().getYAxis(0).enableLogScale(true);

// adjust the axis range
chart.getAxisSet().adjustRange();
```

##### Setting orientation

```java
// create a chart
Chart chart = new Chart(composite, SWT.NONE);

// set the chart orientation
chart.setOrientation(SWT.VERTICAL);

// set titles
chart.getTitle().setText("Orientation Example");
chart.getAxisSet().getXAxis(0).getTitle().setText("Data Points");
chart.getAxisSet().getYAxis(0).getTitle().setText("Amplitude");

// create bar series
IBarSeries barSeries = (IBarSeries) chart.getSeriesSet()
        .createSeries(SeriesType.BAR, "bar series");
barSeries.setYSeries(ySeries);

// adjust the axis range
chart.getAxisSet().adjustRange();
```

##### Showing category axis

```java
// create a chart
Chart chart = new Chart(composite, SWT.NONE);

// set titles
chart.getTitle().setText("Category Axis Example");
chart.getAxisSet().getXAxis(0).getTitle().setText("Month");
chart.getAxisSet().getYAxis(0).getTitle().setText("Amplitude");

// set category
chart.getAxisSet().getXAxis(0).enableCategory(true);
chart.getAxisSet().getXAxis(0).setCategorySeries(
        new String[] { "Jan", "Feb", "Mar", "Apr", "May" });

// create bar series
IBarSeries barSeries1 = (IBarSeries) chart.getSeriesSet().createSeries(
        SeriesType.BAR, "bar series 1");
barSeries1.setYSeries(ySeries1);
barSeries1.setBarColor(Display.getDefault().getSystemColor(
        SWT.COLOR_GREEN));

IBarSeries barSeries2 = (IBarSeries) chart.getSeriesSet().createSeries(
        SeriesType.BAR, "bar series 2");
barSeries2.setYSeries(ySeries2);

// adjust the axis range
chart.getAxisSet().adjustRange();
```

##### Showing series label

```java
// create a chart
Chart chart = new Chart(composite, SWT.NONE);

// set titles
chart.getTitle().setText("Series Label Example");
chart.getAxisSet().getXAxis(0).getTitle().setText("Data Points");
chart.getAxisSet().getYAxis(0).getTitle().setText("Amplitude");

// create line series
ILineSeries lineSeries = (ILineSeries) chart.getSeriesSet()
    .createSeries(SeriesType.LINE, "line series");
lineSeries.setYSeries(ySeries);

// set label visible
lineSeries.getLabel().setVisible(true);

// adjust the axis range
chart.getAxisSet().adjustRange();
```

##### Showing error bars

```java
// create a chart
Chart chart = new Chart(composite, SWT.NONE);

// create line series
ILineSeries lineSeries = (ILineSeries) chart.getSeriesSet()
    .createSeries(SeriesType.LINE, "line series");
lineSeries.setYSeries(ySeries);

// set error bars
IErrorBar errorBar = series.getYErrorBar();
errorBar.setVisible(true);
errorBar.setError(0.1);

// adjust the axis range
chart.getAxisSet().adjustRange();
```

##### Showing multiple axes

```java
// create a chart
Chart chart = new Chart(composite, SWT.NONE);

// set titles
chart.getTitle().setText("Multiple Axes Example");
chart.getAxisSet().getXAxis(0).getTitle().setText("Data Points");
chart.getAxisSet().getYAxis(0).getTitle().setText("Amplitude 1");

// create second Y axis
int axisId = chart.getAxisSet().createYAxis();

// set the properties of second Y axis
IAxis yAxis2 = chart.getAxisSet().getYAxis(axisId);
yAxis2.setPosition(Position.Secondary);
final Color RED = Display.getDefault().getSystemColor(SWT.COLOR_RED);
yAxis2.getTick().setForeground(RED);
yAxis2.getTitle().setForeground(RED);
yAxis2.getTitle().setText("Amplitude 2");

// create line series
ILineSeries lineSeries1 = (ILineSeries) chart.getSeriesSet()
        .createSeries(SeriesType.LINE, "line series 1");
lineSeries1.setYSeries(ySeries1);
ILineSeries lineSeries2 = (ILineSeries) chart.getSeriesSet()
        .createSeries(SeriesType.LINE, "line series 2");
lineSeries2.setYSeries(ySeries2);
lineSeries2.setLineColor(RED);

// assign series to second Y axis
lineSeries2.setYAxisId(axisId);

// adjust the axis range
chart.getAxisSet().adjustRange();
```

Note: you can find some other example code at [GitHub](https://github.com/eclipse/swtchart).

1. clone or download git workspace from https://github.com/eclipse/swtchart.
2. import Eclipse projects into Eclipse workspace.
3. run *Example or RunAllExamples in org.eclipse.swtchart.examples as Java application.


#### References

##### Links

[SWT: The Standard Widget Toolkit](http://www.eclipse.org/swt)


## Extensions
```org.eclipse.swtchart.extensions```

### Getting started

#### Scrollable Chart

The base SWTChart is encapsulated via the ```ScrollableChart``` composite.

![scrollable_chart](images/documentation/scrollable_chart.png)

The scrollable chart enriches the charts by many useful patterns and extensions like:

  * horizontal scroll bar
  * vertical scroll bar
  * unified way to create/handle additional X and Y axes
  * export options
  * the menu and event system can be designed customer-specific
  * unique way to handle the chart and series settings


#### Chart Settings

All chart settings of the basic documentation can be accessed/modified via the ```IChartSettings``` instance.

```java
IChartSettings chartSettings = scrollableChart.getChartSettings();
chartSettings.setTitle("Demo");
chartSettings.setCreateMenu(true);
scrollableChart.applySettings(chartSettings);
```

#### Series Settings

All series settings of the basic documentation can be accessed/modified via the ```ISeriesSettings``` instance.

```java
ISeriesData seriesData = SeriesConverter.getSeriesXY(SeriesConverter.LINE_SERIES_1);
ILineSeriesData lineSeriesData = new LineSeriesData(seriesData);
ILineSeriesSettings lineSeriesSettings = lineSeriesData.getSettings();
lineSeriesSettings.setEnableArea(true);
```

