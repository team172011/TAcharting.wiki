# Welcome to the ta4j-charting wiki!

### How to create a chart indicator fast?
Instantiatie a `TaChartIndicatorBox` and add the wanted [Indicator<Decimal>](https://github.com/mdeverdelhan/ta4j/tree/master/ta4j/src/main/java/eu/verdelhan/ta4j/indicators) :<br>
<br>
_Add the green colored (`Color.GREEN`) VolumenIndicator (`New VolumenIndicator(yourSeries)`) as subplot (`true`) in the default categorie (`DEFAULT`)_<br>
`
TaChartIndicatorBox chartIndicatorBox = new TaChartIndicatorBox(); // create instance of ChartIndicatorBox chartIndicatorBox.addChartIndicator(new VolumeIndicator(series), Color.GREEN,"myEMA Short (20)", true, TaTypes.categories.DEFAULT);
`
<br>
### How to create detailed a chart indicator (e.g. that consists of several ta4j-indicators)?
Bollinger Bands, TaChartIndicator that need several indicators:<br>
`List<Indicator> indicatorList = new ArrayList<>();`<br>
`List<Paint> colorList = new ArrayList<>();`<br>
`List<String> namesList = new ArrayList<>();`<br>
`StandardDeviationIndicator standardDeviation = new StandardDeviationIndicator(closePriceIndicator, 20);`<br>
`BollingerBandsMiddleIndicator bbm = new BollingerBandsMiddleIndicator(closePriceIndicator);`<br>
`BollingerBandsUpperIndicator bbu = new BollingerBandsUpperIndicator(bbm, standardDeviation);`<br>
`BollingerBandsLowerIndicator bbl = new BollingerBandsLowerIndicator(bbm, standardDeviation);`<br>
`indicatorList.add(bbm);`<br>
`indicatorList.add(bbu);`<br>
`indicatorList.add(bbl);`<br>
`colorList.add(Color.YELLOW);`<br>
`colorList.add(Color.BLUE);`<br>
`colorList.add(Color.BLUE);`<br>
`namesList.add("Middle Band");`<br>
`namesList.add("Upper Band");`<br>
`namesList.add("Lower Band");`<br>
`// this way you can also plot a strategy (take a look at the Example.java)`<br>
`addChartIndicator(indicatorList,colorList,namesList,"Bollinger Bands (20, 2)",false, TaTypes.categories.BOLLINGER);`<br>

![TradingRecord](https://github.com/team172011/ta4j-charting/blob/master/src/data/screenshots/show_strategy.png)


### And Than?

Create a TaChart object with your time series and your chartIndicatorBox

`
TaChart taChartPanel = new TaChart(series,chartIndicatorBox);
taChartPanel.setVisible(true)
`

You can also initialize the chartIndicatorBox with standard indicators by calling (change parameters in class):

`
chartIndicatorBox.initAllIndicators(series); // add all ta4j indicators to the box,
`
![TradingRecord](https://github.com/team172011/ta4j-charting/blob/master/src/data/screenshots/show_graph.png)

And plot your TradingRecord

`TimeSeriesManager manager = new TimeSeriesManager(series); // run a strategy`<br>
`TradingRecord record = manager.run(strategy);`<br>
`TaChart taChartPanel = new TaChart(series,record,chartIndicatorBox);`<br>
`taChartPanel.setVisible(true);`<br>

![TradingRecord](https://github.com/team172011/ta4j-charting/blob/master/src/data/screenshots/show_trading_record.png)

Take a look at the [Example.java](https://github.com/team172011/ta4j-charting/blob/master/src/example/Example.java) file for more information.
