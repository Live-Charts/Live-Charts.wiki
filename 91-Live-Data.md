This example updates data every second, [WPF Full Code](https://github.com/beto-rodriguez/Live-Charts/tree/master/WPFExamples/Line%20Examples/DynamicLine), [WinForms full code]() (not built yet)

<p align="center">
  <img src="https://dl.dropboxusercontent.com/u/40165535/LiveData.gif"/>
</p>

Create a class as follows

```c#
public class WeatherViewModel
{
    public double Temperature { get; set; }
    public DateTime DateTime { get; set; }
}
```

```c#
//In this case we will not only plot double values
//to make it easier to handle "live-data" we are going to use WeatherViewModel class
//we need to let LiveCharts know how to use this model

//first we create a new configuration for WeatherViewModel
var config = new SeriesConfiguration<WeatherViewModel>();

//now we map X and Y
//we will use Temperature as Y
config.Y(model => model.Temperature);
//and DateTime as X, we convert to OADate so we can plot it easly.
config.X(model => model.DateTime.ToOADate());

//now we create our series with this configuration
var seriesCol = new SeriesCollection(config) 
{
    new LineSeries {Values = new ChartValues<WeatherViewModel>()}
};

//to display a custom label we will use a formatter,
//formatters are just functions that take a double value as parameter
//and return a string, in this case we will convert the OADate to DateTime
//and then use a custom date format
XFormatter = val => DateTime.FromOADate(val).ToString("hh:mm:ss tt");
//now for Y we are rounding and adding ° for degrees
YFormatter = val => Math.Round(val) + " °";

//Now you just assing this properties to our chart
//use wpf binding if necessary
myChart.Series = seriesCol;
myChart.AxisY.LabelFormatter = YFormatter;
myChart.AxisX.LabelFormatter = XFormatter;
```

That's it live charts will update everytime you add a new element to `seriesCol` instance, in this case we created a timer  with an interval of 1 second and every tick we add a new value like this:

```c#
seriesCol[0].Values.Add(new WeatherViewModel
{
   Temperature = 5, //or use any random value
   DateTime = DateTime.Now
});
```

You can also add more series to `SeriesCol` instance and chart will automatically update
```c#
seriesCol.Add(new LineSeries 
{
    Values = new ChartValues<WeatherViewModel>
    {
        new WeatherViewModel { ... },
        new WeatherViewModel { ... }
    }
});
```