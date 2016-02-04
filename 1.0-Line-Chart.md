# Line And Area Chart

* [WPF Examples](https://github.com/beto-rodriguez/Live-Charts/tree/master/WPFExamples)
* [WinFormsExamples](https://github.com/beto-rodriguez/Live-Charts/tree/master/WinFormsExamples)

#Properties

**S**: Static Property, **DP**: Dependency Property

| Property Name  | Description | Type |
| :-------------: | ------------- | :-------------: | 
| Colors (**S**) | Gets or sets list of colors that all charts will use, for example if you have 4 series in a chart and 3 colors, first series will use first color in this list, second series second color, thrid series thrid color, 4th series first color  | `List<Color>` |
| RandomizeStartingColor (**S**) | Gets or sets if charts should use a random index as starting color, for example if you create 2 charts and this property is `True` then the starting index from `Colors` property will be diferent from each chart, this property is useful when you have multiple charts in a view and you want them to be colorful. | `bool` | 
| Hoverable (**DP**) | Gets or sets if tooltip is shown when `MouseEnter` event occurs on a data shape | `bool` | 
| PointHoverColor (**DP**) | Gets or sets point hover color, in series that are drawn as a line (line series, scatter series, radar series) | `Color` | 
| DisableAnimation (**DP**) | Gets or set if a chart is animated or not | `bool` |
| Series (**DP**) | Gets or sets a list of series to be drawn | `List<Series>` |
| Canvas | Gets the canvas of the chart, all charts use a canvas to display all its elements, this property is useful when you need to add any `FrameworkElement` to a chart, then use the `Plot` event to place it at certain point | `Canvas` |
| XOfsset | Gets X Axis offset, this property is only grather than 0 if chart is `BarChart` or `StackedBarChart`, useful when you are placing a `FrameworkElement` in a Bar or Stacked Bar chart, you need to move your object `XOffset` units too. | `double` | 
| Shapes | Gets the list of `FrameworkElements` that were drawn in the `Canvas` of a chart | `List<FrameworkElement>` |
| HoverableShapes | Gets the list of hoverable shapes that were add to the `Canvas` of a chart | `List<HoverableShape>` |
| PrimaryAxis | Gets or sets the primary axis (Y Axis most of the times, excluding polar charts) | `Axis` |
| SecondaryAxis | Gets or sets the secondary axis (X Axis most of the times, excluding polar charts) | `Axis` |
| DataToolTip | Gets or sets the tooltip used in a chart | `UIElement` |
| PerformanceConfiguration | Get or sets the performance configuration for a chart, this property is useful when you need to display a big amount of data in a chart. | `PerformanceConfiguration` |
| Zooming | Gets or sets if a chart is able to zoom or not | `bool` |
| AreaOpacity | Gets or sets the default fill opacity of shapes in a chart | `double` |
| LineType | Gets or sets line type | `LineChartLineType` |

#Methods
| Property Name  | Description | Type | Parameters |
| :-------------: | ------------- | :-------------: | ------------- |
| ClearAndPlot | Forces chart redraw | `void` | |
| ZoomIn | Zooms a unit in | `void` | |
| ZoomOut | Zooms a unit out | `void` | |
| ToPlotArea | Transforms a value to coordinates in a chart | 1: `double`, 2: `Point` | 1: `Point`: point to scale, 2: `double`: value to scale, `AxisTags`: axis where value will be scaled  |



