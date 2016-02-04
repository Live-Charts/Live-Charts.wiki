This example explains how to update a chart when a property of your model changes, we built something similar to `INotifyPropertyChanged` from Windows Presentation Foundation.

[WPF full code](https://github.com/beto-rodriguez/Live-Charts/tree/master/WPFExamples/BarExamples/UsingObservableChartPoint), [WinForms full code]()(not built yet)

<p align="center">
  <img src="https://dl.dropboxusercontent.com/u/40165535/ObsevablePoint.gif" />
</p>

Define a view model that implements `IObservableChartPoint`
```c#
public class StoreViewModel : IObservableChartPoint
{
   private double _income;

   public double Income
   {
      get { return _income; }
      set
      {
         _income = value;
         if (ValueChanged != null) ValueChanged.Invoke();
      }
   }

   public event Action ValueChanged;
}
```

Now its time to configure our Chart for `StoreViewModel`

```c#
//create a config for StoreViewModel
var config = new SeriesConfiguration<StoreViewModel>()
                    .Y(y => y.Income); //use Income property as Y
                                       //do not configure X
                                       //this will pull a zero based index as X

//create a SeriesCollection with this config
var storesCollection = new SeriesCollection(config);

//add some Series with ChartValues<StoreViewModel>
storesCollection.Add(new BarSeries
{
   Title = "Apple Store",
   Values = new ChartValues<StoreViewModel>
   {
      new StoreViewModel {Income = 15}
   }
});
storesCollection.Add(new BarSeries
{
  Title = "Google Play",
  Values = new ChartValues<StoreViewModel>
  {
     new StoreViewModel {Income = 5}
  }
});

//finally use set storesCollection instance to Chart.Series, 
//use wpf binding if necessary
myChart.Series = storesCollection;
```

That's it live charts is ready to update when `Income` property changes

For example create a `Button` and in the `Click` event modify `Income` property
```c#
storesCollection[0].Values[0].Income = 15;
```

that will update your chart.