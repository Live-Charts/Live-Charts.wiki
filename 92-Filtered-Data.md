In this case we are simulating a chart that pulls data from a data base according to a simple user filter, LiveCharts makes this easy [WPF full code](https://github.com/beto-rodriguez/Live-Charts/tree/master/WPFExamples/BarExamples/FilterChart), [WinForms full code]()(not built yet)
<p align="center">
  <img src="https://dl.dropboxusercontent.com/u/40165535/filteredChart.gif" />
</p>

In this example our data base pulls an array of `City` class
```c#
public class City
{
   public Guid Id { get; set; }
   public string Name { get; set; }
   public double Population { get; set; }
   public double Density { get; set; }
   public string Country { get; set; }
}
```

So we need to setup our chart to recive cities
```c#
//create a configuration for City class
var config = new SeriesConfiguration<City>()
                    .Y(city => city.Population); // use Population an Y
                                                 // X will use default config,
                                                 // a zero based index
            
//create a series collection with this config
seriesColl = new SeriesCollection(config);

//lets pull some initials results from our data base
var results = DataBase.Cities.OrderByDescending(city => city.Population).Take(15).ToArray();

populationSeries = new BarSeries
{
   Title = "Population by city 2015",
   Values = results.AsChartValues(),
   DataLabels = true // this property displays a label in each data point.
};

//there are 2 types of labels, when we use a formatter, and a strong array mapping
//in this case instead of a label formatter we use a strong array labels
//since X is a zero based index LiveCharts automatically maps this array with X
//so when X = 0 label will be labels[0], when X = 1 labels[1], X = 2 labels[2], X = n labels[n]
myChart.AxixX.Labels = results.Select(city => city.Name).ToArray();

seriesColl.Add(populationSeries);

//finally map set chart series to seriesColl using wpf binding or in code behind
myChart.Series = seriesColl;
```

That's it LiveCharts is ready to handle your filter, in this case lets create a TextBox and in `TextChangedEvent` lets filter our data base and `populationSeries` instance

```c#
var c = Criteria.ToUpper();

var results = DataBase.Cities
                .Where(city => city.Name.ToUpper().Contains(c) || city.Country.ToUpper().Contains(c))
                .OrderByDescending(city => city.Population)
                .Take(15)
                .ToArray();

//don't forget to update labels too
myChart.AxixX.Labels = results.Select(city => city.Name).ToArray();
populationSeries.Values = results.AsChartValues();
```