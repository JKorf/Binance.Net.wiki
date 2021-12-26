### IBinanceClientUsdFuturesApiExchangeData
`BinanceClient > UsdFuturesApi > ExchangeData`  
*[generated documentation]*  
*Binance USD-M futures exchange data endpoints. Exchange data includes market data (tickers, order books, etc) and system status.*
  

***

<details>
<summary>
<b>GetAggregatedTradeHistoryAsync</b>  

[https://binance-docs.github.io/apidocs/futures/en/#compressed-aggregate-trades-list](https://binance-docs.github.io/apidocs/futures/en/#compressed-aggregate-trades-list)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinanceAggregatedTrade>>> GetAggregatedTradeHistoryAsync(string symbol, [Optional] long? fromId, [Optional] DateTime? startTime, [Optional] DateTime? endTime, [Optional] int? limit, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to get the trades for|
|`fromId`|ID to get aggregate trades from INCLUSIVE.|
|`startTime`|Time to start getting trades from|
|`endTime`|Time to stop getting trades from|
|`limit`|Max number of results|
|`ct`|Cancellation token|

*Gets compressed, aggregate trades. Trades that fill at the time, from the same order, with the same price will have the quantity aggregated.*  

</p>
</details>

***

<details>
<summary>
<b>GetAssetIndexAsync</b>  

[https://binance-docs.github.io/apidocs/futures/en/#multi-assets-mode-asset-index](https://binance-docs.github.io/apidocs/futures/en/#multi-assets-mode-asset-index)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceFuturesAssetIndex>> GetAssetIndexAsync(string symbol, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol|
|`ct`|Cancellation token|

*Get asset index for Multi-Assets mode for a symbol*  

</p>
</details>

***

<details>
<summary>
<b>GetAssetIndexesAsync</b>  

[https://binance-docs.github.io/apidocs/futures/en/#multi-assets-mode-asset-index](https://binance-docs.github.io/apidocs/futures/en/#multi-assets-mode-asset-index)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinanceFuturesAssetIndex>>> GetAssetIndexesAsync([Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`ct`|Cancellation token|

*Get asset indexex for Multi-Assets mode for all symbols*  

</p>
</details>

***

<details>
<summary>
<b>GetBookPriceAsync</b>  

[https://binance-docs.github.io/apidocs/futures/en/#symbol-order-book-ticker](https://binance-docs.github.io/apidocs/futures/en/#symbol-order-book-ticker)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceBookPrice>> GetBookPriceAsync(string symbol, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|Symbol to get book price for|
|`ct`|Cancellation token|

*Gets the best price/quantity on the order book for a symbol.*  

</p>
</details>

***

<details>
<summary>
<b>GetBookPricesAsync</b>  

[https://binance-docs.github.io/apidocs/futures/en/#symbol-order-book-ticker](https://binance-docs.github.io/apidocs/futures/en/#symbol-order-book-ticker)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinanceBookPrice>>> GetBookPricesAsync([Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`ct`|Cancellation token|

*Gets the best price/quantity on the order book.*  

</p>
</details>

***

<details>
<summary>
<b>GetCompositeIndexInfoAsync</b>  

[https://binance-docs.github.io/apidocs/futures/en/#composite-index-symbol-information](https://binance-docs.github.io/apidocs/futures/en/#composite-index-symbol-information)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinanceFuturesCompositeIndexInfo>>> GetCompositeIndexInfoAsync([Optional] string? symbol, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to get the data for|
|`ct`|Cancellation token|

*Gets composite index info*  

</p>
</details>

***

<details>
<summary>
<b>GetContinuousContractKlinesAsync</b>  

[https://binance-docs.github.io/apidocs/futures/en/#continuous-contract-kline-candlestick-data](https://binance-docs.github.io/apidocs/futures/en/#continuous-contract-kline-candlestick-data)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<IBinanceKline>>> GetContinuousContractKlinesAsync(string pair, ContractType contractType, KlineInterval interval, [Optional] DateTime? startTime, [Optional] DateTime? endTime, [Optional] int? limit, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`pair`|The symbol to get the data for|
|`contractType`|The contract type|
|`interval`|The candlestick timespan|
|`startTime`|Start time to get candlestick data|
|`endTime`|End time to get candlestick data|
|`limit`|Max number of results|
|`ct`|Cancellation token|

*Get candlestick data for the provided pair*  

</p>
</details>

***

<details>
<summary>
<b>GetExchangeInfoAsync</b>  

[https://binance-docs.github.io/apidocs/futures/en/#exchange-information](https://binance-docs.github.io/apidocs/futures/en/#exchange-information)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceFuturesUsdtExchangeInfo>> GetExchangeInfoAsync([Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`ct`|Cancellation token|

*Get's information about the exchange including rate limits and symbol list*  

</p>
</details>

***

<details>
<summary>
<b>GetFundingRatesAsync</b>  

[https://binance-docs.github.io/apidocs/futures/en/#get-funding-rate-history](https://binance-docs.github.io/apidocs/futures/en/#get-funding-rate-history)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinanceFuturesFundingRateHistory>>> GetFundingRatesAsync(string symbol, [Optional] DateTime? startTime, [Optional] DateTime? endTime, [Optional] int? limit, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to get the data for|
|`startTime`|Start time to get funding rate history|
|`endTime`|End time to get funding rate history|
|`limit`|Max number of results|
|`ct`|Cancellation token|

*Get funding rate history for the provided symbol*  

</p>
</details>

***

<details>
<summary>
<b>GetGlobalLongShortAccountRatioAsync</b>  

[https://binance-docs.github.io/apidocs/futures/en/#long-short-ratio](https://binance-docs.github.io/apidocs/futures/en/#long-short-ratio)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinanceFuturesLongShortRatio>>> GetGlobalLongShortAccountRatioAsync(string symbol, PeriodInterval period, int? limit, DateTime? startTime, DateTime? endTime, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to get the data for|
|`period`|The period timespan|
|`limit`|Max number of results|
|`startTime`|Start time to get global long/short ratio (accounts)|
|`endTime`|End time to get global long/short ratio (accounts)|
|`ct`|Cancellation token|

*Gets Global Long/Short Ratio (Accounts)*  

</p>
</details>

***

<details>
<summary>
<b>GetIndexPriceKlinesAsync</b>  

[https://binance-docs.github.io/apidocs/futures/en/#index-price-kline-candlestick-data](https://binance-docs.github.io/apidocs/futures/en/#index-price-kline-candlestick-data)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<IBinanceKline>>> GetIndexPriceKlinesAsync(string pair, KlineInterval interval, [Optional] DateTime? startTime, [Optional] DateTime? endTime, [Optional] int? limit, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`pair`|The symbol to get the data for|
|`interval`|The candlestick timespan|
|`startTime`|Start time to get candlestick data|
|`endTime`|End time to get candlestick data|
|`limit`|Max number of results|
|`ct`|Cancellation token|

*Get Kline/candlestick data for the index price of a pair.*  

</p>
</details>

***

<details>
<summary>
<b>GetKlinesAsync</b>  

[https://binance-docs.github.io/apidocs/futures/en/#kline-candlestick-data](https://binance-docs.github.io/apidocs/futures/en/#kline-candlestick-data)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<IBinanceKline>>> GetKlinesAsync(string symbol, KlineInterval interval, [Optional] DateTime? startTime, [Optional] DateTime? endTime, [Optional] int? limit, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol|
|`interval`|The kline interval|
|`startTime`|Filter by start time|
|`endTime`|Filter by end time|
|`limit`|Max number of results|
|`ct`|Cancellation token|

*Get klines for a symbol*  

</p>
</details>

***

<details>
<summary>
<b>GetMarkPriceAsync</b>  

[https://binance-docs.github.io/apidocs/futures/en/#mark-price](https://binance-docs.github.io/apidocs/futures/en/#mark-price)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceFuturesMarkPrice>> GetMarkPriceAsync(string symbol, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to get the data for|
|`ct`|Cancellation token|

*Get Mark Price and Funding Rate for the provided symbol*  

</p>
</details>

***

<details>
<summary>
<b>GetMarkPriceKlinesAsync</b>  

[https://binance-docs.github.io/apidocs/futures/en/#mark-price-kline-candlestick-data](https://binance-docs.github.io/apidocs/futures/en/#mark-price-kline-candlestick-data)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinanceMarkIndexKline>>> GetMarkPriceKlinesAsync(string symbol, KlineInterval interval, [Optional] int? limit, [Optional] DateTime? startTime, [Optional] DateTime? endTime, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol get the data for|
|`interval`|The interval of the klines|
|`limit`|Max number of results|
|`startTime`|Start time|
|`endTime`|End time|
|`ct`|Cancellation token|

*Kline/candlestick bars for the mark price of a symbol*  

</p>
</details>

***

<details>
<summary>
<b>GetMarkPricesAsync</b>  

[https://binance-docs.github.io/apidocs/futures/en/#mark-price](https://binance-docs.github.io/apidocs/futures/en/#mark-price)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinanceFuturesMarkPrice>>> GetMarkPricesAsync([Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`ct`|Cancellation token|

*Get Mark Price and Funding Rate for all symbols*  

</p>
</details>

***

<details>
<summary>
<b>GetOpenInterestAsync</b>  

[https://binance-docs.github.io/apidocs/futures/en/#open-interest](https://binance-docs.github.io/apidocs/futures/en/#open-interest)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceFuturesOpenInterest>> GetOpenInterestAsync(string symbol, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to get the data for|
|`ct`|Cancellation token|

*Get present open interest of a specific symbol.*  

</p>
</details>

***

<details>
<summary>
<b>GetOpenInterestHistoryAsync</b>  

[https://binance-docs.github.io/apidocs/futures/en/#open-interest-statistics](https://binance-docs.github.io/apidocs/futures/en/#open-interest-statistics)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinanceFuturesOpenInterestHistory>>> GetOpenInterestHistoryAsync(string symbol, PeriodInterval period, [Optional] int? limit, [Optional] DateTime? startTime, [Optional] DateTime? endTime, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to get the data for|
|`period`|The period timespan|
|`limit`|Max number of results|
|`startTime`|Start time to get open interest history|
|`endTime`|End time to get open interest history|
|`ct`|Cancellation token|

*Gets Open Interest History*  

</p>
</details>

***

<details>
<summary>
<b>GetOrderBookAsync</b>  

[https://binance-docs.github.io/apidocs/futures/en/#order-book](https://binance-docs.github.io/apidocs/futures/en/#order-book)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceFuturesOrderBook>> GetOrderBookAsync(string symbol, [Optional] int? limit, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to get the order book for|
|`limit`|Max number of results|
|`ct`|Cancellation token|

*Gets the order book for the provided symbol*  

</p>
</details>

***

<details>
<summary>
<b>GetPriceAsync</b>  

[https://binance-docs.github.io/apidocs/futures/en/#symbol-price-ticker](https://binance-docs.github.io/apidocs/futures/en/#symbol-price-ticker)  
</summary>
<p>

```C#  
Task<WebCallResult<BinancePrice>> GetPriceAsync(string symbol, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to get the price for|
|`ct`|Cancellation token|

*Gets the price of a symbol*  

</p>
</details>

***

<details>
<summary>
<b>GetPricesAsync</b>  

[https://binance-docs.github.io/apidocs/futures/en/#symbol-price-ticker](https://binance-docs.github.io/apidocs/futures/en/#symbol-price-ticker)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinancePrice>>> GetPricesAsync([Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`ct`|Cancellation token|

*Get a list of the prices of all symbols*  

</p>
</details>

***

<details>
<summary>
<b>GetRecentTradesAsync</b>  

[https://binance-docs.github.io/apidocs/futures/en/#recent-trades-list](https://binance-docs.github.io/apidocs/futures/en/#recent-trades-list)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<IBinanceRecentTrade>>> GetRecentTradesAsync(string symbol, [Optional] int? limit, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to get trades for|
|`limit`|Max amount of results|
|`ct`|Cancellation token|

*Get the most recent trades for a symbol*  

</p>
</details>

***

<details>
<summary>
<b>GetServerTimeAsync</b>  

[https://binance-docs.github.io/apidocs/futures/en/#check-server-time](https://binance-docs.github.io/apidocs/futures/en/#check-server-time)  
</summary>
<p>

```C#  
Task<WebCallResult<DateTime>> GetServerTimeAsync(bool resetAutoTimestamp, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`resetAutoTimestamp`|Whether the response should be used for a new auto timestamp calculation|
|`ct`|Cancellation token|

*Requests the server for the local time. This function also determines the offset between server and local time and uses this for subsequent API calls*  

</p>
</details>

***

<details>
<summary>
<b>GetTakerBuySellVolumeRatioAsync</b>  

[https://binance-docs.github.io/apidocs/futures/en/#taker-buy-sell-volume](https://binance-docs.github.io/apidocs/futures/en/#taker-buy-sell-volume)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinanceFuturesBuySellVolumeRatio>>> GetTakerBuySellVolumeRatioAsync(string symbol, PeriodInterval period, [Optional] int? limit, [Optional] DateTime? startTime, [Optional] DateTime? endTime, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to get the data for|
|`period`|The period timespan|
|`limit`|Max number of results|
|`startTime`|Start time to get taker buy/sell volume ratio|
|`endTime`|End time to get taker buy/sell volume ratio|
|`ct`|Cancellation token|

*Gets Taker Buy/Sell Volume Ratio*  

</p>
</details>

***

<details>
<summary>
<b>GetTickerAsync</b>  

[https://binance-docs.github.io/apidocs/futures/en/#24hr-ticker-price-change-statistics](https://binance-docs.github.io/apidocs/futures/en/#24hr-ticker-price-change-statistics)  
</summary>
<p>

```C#  
Task<WebCallResult<IBinance24HPrice>> GetTickerAsync(string symbol, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to get the data for|
|`ct`|Cancellation token|

*Get data regarding the last 24 hours change*  

</p>
</details>

***

<details>
<summary>
<b>GetTickersAsync</b>  

[https://binance-docs.github.io/apidocs/futures/en/#24hr-ticker-price-change-statistics](https://binance-docs.github.io/apidocs/futures/en/#24hr-ticker-price-change-statistics)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<IBinance24HPrice>>> GetTickersAsync([Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`ct`|Cancellation token|

*Get data regarding the last 24 hours change*  

</p>
</details>

***

<details>
<summary>
<b>GetTopLongShortAccountRatioAsync</b>  

[https://binance-docs.github.io/apidocs/futures/en/#top-trader-long-short-ratio-accounts](https://binance-docs.github.io/apidocs/futures/en/#top-trader-long-short-ratio-accounts)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinanceFuturesLongShortRatio>>> GetTopLongShortAccountRatioAsync(string symbol, PeriodInterval period, int? limit, DateTime? startTime, DateTime? endTime, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to get the data for|
|`period`|The period timespan|
|`limit`|Max number of results|
|`startTime`|Start time to get top trader long/short ratio (accounts)|
|`endTime`|End time to get top trader long/short ratio (accounts)|
|`ct`|Cancellation token|

*Gets Top Trader Long/Short Ratio (Accounts)*  

</p>
</details>

***

<details>
<summary>
<b>GetTopLongShortPositionRatioAsync</b>  

[https://binance-docs.github.io/apidocs/futures/en/#top-trader-long-short-ratio-positions](https://binance-docs.github.io/apidocs/futures/en/#top-trader-long-short-ratio-positions)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinanceFuturesLongShortRatio>>> GetTopLongShortPositionRatioAsync(string symbol, PeriodInterval period, int? limit, DateTime? startTime, DateTime? endTime, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to get the data for|
|`period`|The period timespan|
|`limit`|Max number of results|
|`startTime`|Start time to get top trader long/short ratio (positions)|
|`endTime`|End time to get top trader long/short ratio (positions)|
|`ct`|Cancellation token|

*Gets Top Trader Long/Short Ratio (Positions)*  

</p>
</details>

***

<details>
<summary>
<b>GetTradeHistoryAsync</b>  

[https://binance-docs.github.io/apidocs/futures/en/#old-trades-lookup-market_data](https://binance-docs.github.io/apidocs/futures/en/#old-trades-lookup-market_data)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<IBinanceRecentTrade>>> GetTradeHistoryAsync(string symbol, [Optional] int? limit, [Optional] long? fromId, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to get trades for|
|`limit`|The max amount of results|
|`fromId`|Retrun trades after this trade id|
|`ct`|Cancellation token|

*Get trade history for a symbol*  

</p>
</details>

***

<details>
<summary>
<b>PingAsync</b>  

[https://binance-docs.github.io/apidocs/futures/en/#test-connectivity](https://binance-docs.github.io/apidocs/futures/en/#test-connectivity)  
</summary>
<p>

```C#  
Task<WebCallResult<long>> PingAsync([Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`ct`|Cancellation token|

*Pings the Binance Futures API*  

</p>
</details>
