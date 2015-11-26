# Line Chart Custom Style Example

![](https://dl.dropboxusercontent.com/u/40165535/LiveCharts/Custom%20Style%20Line.png)

**XAML**

```xml
<liveCharts:LineChart Name="Chart" Grid.Row="1" Grid.Column="0" AreaOpacity=".1" LineType="Polyline">
  <liveCharts:LineChart.Series>
    <liveCharts:LineSerie Title="Maria" 
                          PrimaryValues="20, 40, 45, 60, 55, 60, 65, 70" 
                          Color="#FFB300" 
                          PointRadius="0" 
                          StrokeThickness="4"></liveCharts:LineSerie>
    <liveCharts:LineSerie Title="John" 
                          PrimaryValues="30, 35, 43, 68, 65 ,70, 55, 60" 
                          Color="#FFA000" 
                          PointRadius="0" 
                          StrokeThickness="4"></liveCharts:LineSerie>
    <liveCharts:LineSerie Title="Erick" 
                          PrimaryValues="40, 42, 50, 70, 50, 55, 44, 73" 
                          Color="#FF8F00" 
                          PointRadius="0" 
                          StrokeThickness="4"></liveCharts:LineSerie>
  </liveCharts:LineChart.Series>
  <liveCharts:LineChart.PrimaryAxis>
    <liveCharts:Axis Title="Sold Items" Enabled="False" Foreground="White" FontSize="13" FontFamily="Arial">
      <liveCharts:Axis.Separator>
        <liveCharts:Separator Color="#404040" Thickness="2" Enabled="True"></liveCharts:Separator>
      </liveCharts:Axis.Separator>
    </liveCharts:Axis>
  </liveCharts:LineChart.PrimaryAxis>
  <liveCharts:LineChart.SecondaryAxis>
    <liveCharts:Axis Title="Month" Labels="Jan, Feb, Mar, Apr, May, Jun, Ago, Sep, Oct, Nov, Dec" Enabled="False">
      <liveCharts:Axis.Separator>
        <liveCharts:Separator Enabled="False"></liveCharts:Separator>
      </liveCharts:Axis.Separator>
    </liveCharts:Axis>
  </liveCharts:LineChart.SecondaryAxis>
</liveCharts:LineChart>
```