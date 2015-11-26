# Installation

 1. Install package from [**Nuget**](https://www.nuget.org/packages/LiveCharts) `Install-Package LiveCharts`
 2. Add name space to your `Window` `XAML` `xmlns:liveCharts="clr-namespace:LiveCharts;assembly=LiveCharts"`
 3. Thats it. You are ready.

here is an example to build your first charts.

```xml
<liveCharts:LineChart Margin="0 0 10 0">
  <liveCharts:LineChart.Series>
    <liveCharts:LineSerie Title="Asia" PrimaryValues="1, 6, 10, 0"></liveCharts:LineSerie>
    <liveCharts:LineSerie Title="Europe" PrimaryValues="4, 2, 3, 8"></liveCharts:LineSerie>
  </liveCharts:LineChart.Series>
</liveCharts:LineChart>

<liveCharts:ScatterChart  Margin="10 0 0 0" >
  <liveCharts:ScatterChart.Series>
    <liveCharts:ScatterSerie Title="Plot 1" PrimaryValues="1, 5, 3" SecondaryValues="5, 2, 6"/>
      <liveCharts:ScatterSerie Title="Plot 2" PrimaryValues="-3, 5, -3" SecondaryValues="5, -2, 6"/>
      <liveCharts:ScatterSerie Title="Plot 3" PrimaryValues="1, 6, 2" SecondaryValues="0, 3, 2"/>
   </liveCharts:ScatterChart.Series>
</liveCharts:ScatterChart>

<liveCharts:BarChart Margin="0 0 10 0">
  <liveCharts:BarChart.Series>
    <liveCharts:BarSerie Title="Maria" PrimaryValues="4, 2, 2"></liveCharts:BarSerie>
    <liveCharts:BarSerie Title="Jose" PrimaryValues="2, 1, 5"></liveCharts:BarSerie>
  </liveCharts:BarChart.Series>
</liveCharts:BarChart>

<liveCharts:StackedBarChart Margin="10 0 0 0">
  <liveCharts:StackedBarChart.Series>
    <liveCharts:StackedBarSerie Title="John" PrimaryValues="4, 2, 2"></liveCharts:StackedBarSerie>
    <liveCharts:StackedBarSerie Title="Susan" PrimaryValues="2, 1, 5"></liveCharts:StackedBarSerie>
  </liveCharts:StackedBarChart.Series>
</liveCharts:StackedBarChart>

<liveCharts:PieChart Margin="0 0 10 0">
  <liveCharts:PieChart.Series>
     <liveCharts:PieSerie PrimaryValues="4, 2, 2, 2"></liveCharts:PieSerie>
  </liveCharts:PieChart.Series>
</liveCharts:PieChart>

```