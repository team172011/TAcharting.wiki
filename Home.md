# Welcome to the ta4j-charting wiki!



![TradingRecord](https://github.com/team172011/ta4j-charting/blob/master/src/main/java/data/screenshots/show_strategy.png)


### And Than?

Create a TaChart object with your time series and your chartIndicatorBox

`
TaChart taChartPanel = new TaChart(series,chartIndicatorBox);
taChartPanel.setVisible(true)
`

You can also just initialize the chartIndicatorBox with standard indicators by calling:

`
chartIndicatorBox.initAllIndicators(series); // add all ta4j indicators from properties file to the box
`
![Settings](https://github.com/team172011/ta4j-charting/blob/master/src/main/java/data/screenshots/IndicatorSettings.PNG)

And plot your TradingRecord
```
// run the strategies and add strategies
TimeSeriesManager manager = new TimeSeriesManager(series);
TradingRecord record = manager.run(strategyLong);
TradingRecord record2 = manager.run(strategyShort, Order.OrderType.SELL);
chartIndicatorBox.addTradingRecord("My Record Long", record);
chartIndicatorBox.addTradingRecord("My Record Short", record2);

//plot series, trading record and other indicators
TaChart taChartPanel = new TaChart(series,chartIndicatorBox);
taChartPanel.setDefaultCloseOperation(JFrame.DISPOSE_ON_CLOSE);
taChartPanel.setVisible(true);
```

![TradingRecord](https://github.com/team172011/ta4j-charting/blob/master/src/main/java/data/screenshots/plotRecord.png)

Take a look at the [Example.java](https://github.com/team172011/ta4j-charting/blob/master/src/example/Example.java) file for more information.
