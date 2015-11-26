# Line And Area Examples

**Simple Example**

![](https://dl.dropboxusercontent.com/u/40165535/LiveCharts/SimpleLine.png)

XAML

```xml
<liveCharts:LineChart Name="Chart" Grid.Row="1" Grid.Column="0">
  <liveCharts:LineChart.Series>
    <liveCharts:LineSerie Title="Maria" PrimaryValues="20, 40, 45, 60, 55, 60, 65, 70"></liveCharts:LineSerie>
    <liveCharts:LineSerie Title="John" PrimaryValues="30, 35, 43, 68, 65 ,70, 55, 60"></liveCharts:LineSerie>
  </liveCharts:LineChart.Series>
  <liveCharts:LineChart.PrimaryAxis>
    <liveCharts:Axis Title="Sold Items"></liveCharts:Axis>
  </liveCharts:LineChart.PrimaryAxis>
  <liveCharts:LineChart.SecondaryAxis>
    <liveCharts:Axis Title="Month" Labels="Jan, Feb, Mar, Apr, May, Jun, Ago, Sep, Oct, Nov, Dec"></liveCharts:Axis>
  </liveCharts:LineChart.SecondaryAxis>
</liveCharts:LineChart>
```