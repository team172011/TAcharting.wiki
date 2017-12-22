1. Improve performance
    - `CrosshairOverlayFX` makes the application very slow (with swing there was no such performance loss)
2. Support several `TimeSeries`
    - The user should be able to switch between different Symbols/TimeSeries that can be added to the application via 3.
3. Add API support for `TimeSeries` generation
    - Read CSV files
    - Read Excel files
    - Connect to Yahoo Financial service api
    - Connect Interactive Brokers api
4. Enable the possibility to use indicators on other indiators or to switch the underlying data base
    - At the moment the underlying data for an indicator is determined in source code and cannot be changed via runtime. The user should be able to change it, e.g. switch from EMA based on close price to EMA based on open price or another indicator