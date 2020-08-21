# Documentation
The documentation is splitted into the basic and to the additional bundles.

## Basic
```org.eclipse.swtchart```

[http://www.swtchart.org/doc/index.html](http://www.swtchart.org/doc/index.html)


### Getting started

#### Installation

To use SWTChart as Eclipse plug-in, you can install it through update site:

0. open Add Repository dialog with Help > Install New Software... > Add...
0. specify update site shown at download page (e.g. https://download.eclipse.org/swtchart/0.7.0/update), and press Add button.
0. select Eclipse SWTChart, and press Next / Finish button.

To use SWTChart as standalone Java application without Eclipse, you can download jar files from download page and add to classpath.

#### How to show an empty chart

As a usual SWT widget, instantiate the class org.eclipse.swtchart.Chart giving a composite control and a style of control.

```java
new Chart(composite, SWT.NONE);
```

That's it. An empty chart will be shown as below.

![emptychart](images/documentation/emptychart.png)

## Extensions
```org.eclipse.swtchart.extensions```