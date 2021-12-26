### IBinanceClientCoinFuturesApiExchangeData
`BinanceClient > CoinFuturesApi > ExchangeData`  
*[generated documentation]*  
*Binance COIN-M futures exchange data endpoints. Exchange data includes market data (tickers, order books, etc) and system status.*
  

***

<details>
<summary>
<b>GetAggregatedTradeHistoryAsync</b>  

[https://binance-docs.github.io/apidocs/delivery/en/#compressed-aggregate-trades-list](https://binance-docs.github.io/apidocs/delivery/en/#compressed-aggregate-trades-list)  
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
<b>GetBasisAsync</b>  

[https://binance-docs.github.io/apidocs/delivery/en/#basis](https://binance-docs.github.io/apidocs/delivery/en/#basis)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinanceFuturesBasis>>> GetBasisAsync(string pair, ContractType contractType, PeriodInterval period, [Optional] int? limit, [Optional] DateTime? startTime, [Optional] DateTime? endTime, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`pair`|The pair to get the data for|
|`contractType`|The contract type|
|`period`|The period timespan|
|`limit`|Max number of results|
|`startTime`|Start time|
|`endTime`|End time|
|`ct`|Cancellation token|

*Gets basis*  

</p>
</details>

***

<details>
<summary>
<b>GetBookPricesAsync</b>  

[https://binance-docs.github.io/apidocs/delivery/en/#symbol-order-book-ticker](https://binance-docs.github.io/apidocs/delivery/en/#symbol-order-book-ticker)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinanceFuturesBookPrice>>> GetBookPricesAsync([Optional] string? symbol, [Optional] string? pair, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|Symbol to get book price for|
|`pair`|Filter by pair|
|`ct`|Cancellation token|

*Gets the best price/quantity on the order book for a symbol.*  

</p>
</details>

***

<details>
<summary>
<b>GetContinuousContractKlinesAsync</b>  

[https://binance-docs.github.io/apidocs/delivery/en/#continuous-contract-kline-candlestick-data](https://binance-docs.github.io/apidocs/delivery/en/#continuous-contract-kline-candlestick-data)  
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

[https://binance-docs.github.io/apidocs/delivery/en/#exchange-information](https://binance-docs.github.io/apidocs/delivery/en/#exchange-information)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceFuturesCoinExchangeInfo>> GetExchangeInfoAsync([Optional] CancellationToken ct);  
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

[https://binance-docs.github.io/apidocs/delivery/en/#index-price-and-mark-price](https://binance-docs.github.io/apidocs/delivery/en/#index-price-and-mark-price)  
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

[https://binance-docs.github.io/apidocs/delivery/en/#long-short-ratio](https://binance-docs.github.io/apidocs/delivery/en/#long-short-ratio)  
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

[https://binance-docs.github.io/apidocs/delivery/en/#index-price-kline-candlestick-data](https://binance-docs.github.io/apidocs/delivery/en/#index-price-kline-candlestick-data)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinanceMarkIndexKline>>> GetIndexPriceKlinesAsync(string pair, KlineInterval interval, [Optional] DateTime? startTime, [Optional] DateTime? endTime, [Optional] int? limit, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`pair`|The symbol to get the data for|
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
<b>GetKlinesAsync</b>  

[https://binance-docs.github.io/apidocs/delivery/en/#kline-candlestick-data](https://binance-docs.github.io/apidocs/delivery/en/#kline-candlestick-data)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<IBinanceKline>>> GetKlinesAsync(string symbol, KlineInterval interval, [Optional] DateTime? startTime, [Optional] DateTime? endTime, [Optional] int? limit, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to get the data for|
|`interval`|The candlestick timespan|
|`startTime`|Start time to get candlestick data|
|`endTime`|End time to get candlestick data|
|`limit`|Max number of results|
|`ct`|Cancellation token|

*Get candlestick data for the provided symbol*  

</p>
</details>

***

<details>
<summary>
<b>GetMarkPriceKlinesAsync</b>  

[https://binance-docs.github.io/apidocs/delivery/en/#mark-price-kline-candlestick-data](https://binance-docs.github.io/apidocs/delivery/en/#mark-price-kline-candlestick-data)  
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

[https://binance-docs.github.io/apidocs/delivery/en/#index-price-and-mark-price](https://binance-docs.github.io/apidocs/delivery/en/#index-price-and-mark-price)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinanceFuturesCoinMarkPrice>>> GetMarkPricesAsync([Optional] string? symbol, [Optional] string? pair, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to get the data for|
|`pair`|Filter by pair|
|`ct`|Cancellation token|

*Get Mark Price and Funding Rate for the provided symbol*  

</p>
</details>

***

<details>
<summary>
<b>GetOpenInterestAsync</b>  

[https://binance-docs.github.io/apidocs/delivery/en/#open-interest](https://binance-docs.github.io/apidocs/delivery/en/#open-interest)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceFuturesCoinOpenInterest>> GetOpenInterestAsync(string symbol, [Optional] CancellationToken ct);  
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

[https://binance-docs.github.io/apidocs/delivery/en/#open-interest-statistics](https://binance-docs.github.io/apidocs/delivery/en/#open-interest-statistics)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinanceFuturesCoinOpenInterestHistory>>> GetOpenInterestHistoryAsync(string pair, ContractType contractType, PeriodInterval period, [Optional] int? limit, [Optional] DateTime? startTime, [Optional] DateTime? endTime, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`pair`|The pair to get the data for|
|`contractType`|The contract type|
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

[https://binance-docs.github.io/apidocs/delivery/en/#order-book](https://binance-docs.github.io/apidocs/delivery/en/#order-book)  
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
<b>GetPricesAsync</b>  

[https://binance-docs.github.io/apidocs/delivery/en/#symbol-price-ticker](https://binance-docs.github.io/apidocs/delivery/en/#symbol-price-ticker)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinanceFuturesCoinPrice>>> GetPricesAsync([Optional] string? symbol, [Optional] string? pair, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|Retrieve for a symbol|
|`pair`|Retrieve prices for a specific pair|
|`ct`|Cancellation token|

*Get a list of the prices of all symbols*  

</p>
</details>

***

<details>
<summary>
<b>GetRecentTradesAsync</b>  

[https://binance-docs.github.io/apidocs/delivery/en/#recent-trades-list](https://binance-docs.github.io/apidocs/delivery/en/#recent-trades-list)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<IBinanceRecentTrade>>> GetRecentTradesAsync(string symbol, [Optional] int? limit, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to get recent trades for|
|`limit`|Result limit|
|`ct`|Cancellation token|

*Gets the recent trades for a symbol*  

</p>
</details>

***

<details>
<summary>
<b>GetServerTimeAsync</b>  

[https://binance-docs.github.io/apidocs/delivery/en/#check-server-time](https://binance-docs.github.io/apidocs/delivery/en/#check-server-time)  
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

[https://binance-docs.github.io/apidocs/delivery/en/#taker-buy-sell-volume](https://binance-docs.github.io/apidocs/delivery/en/#taker-buy-sell-volume)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinanceFuturesCoinBuySellVolumeRatio>>> GetTakerBuySellVolumeRatioAsync(string pair, ContractType contractType, PeriodInterval period, [Optional] int? limit, [Optional] DateTime? startTime, [Optional] DateTime? endTime, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`pair`|The pair to get the data for|
|`contractType`|The contract type|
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
<b>GetTickersAsync</b>  

[https://binance-docs.github.io/apidocs/delivery/en/#24hr-ticker-price-change-statistics](https://binance-docs.github.io/apidocs/delivery/en/#24hr-ticker-price-change-statistics)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<IBinance24HPrice>>> GetTickersAsync([Optional] string? symbol, [Optional] string? pair, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to get the data for|
|`pair`|Filter by pair|
|`ct`|Cancellation token|

*Get data regarding the last 24 hours change*  

</p>
</details>

***

<details>
<summary>
<b>GetTopLongShortAccountRatioAsync</b>  

[https://binance-docs.github.io/apidocs/delivery/en/#top-trader-long-short-ratio-accounts](https://binance-docs.github.io/apidocs/delivery/en/#top-trader-long-short-ratio-accounts)  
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

[https://binance-docs.github.io/apidocs/delivery/en/#top-trader-long-short-ratio-positions](https://binance-docs.github.io/apidocs/delivery/en/#top-trader-long-short-ratio-positions)  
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

[https://binance-docs.github.io/apidocs/delivery/en/#old-trades-lookup-market_data](https://binance-docs.github.io/apidocs/delivery/en/#old-trades-lookup-market_data)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<IBinanceRecentTrade>>> GetTradeHistoryAsync(string symbol, [Optional] int? limit, [Optional] long? fromId, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to get recent trades for|
|`limit`|Result limit|
|`fromId`|From which trade id on results should be retrieved|
|`ct`|Cancellation token|

*Gets the historical  trades for a symbol*  

</p>
</details>

***

<details>
<summary>
<b>PingAsync</b>  

[https://binance-docs.github.io/apidocs/delivery/en/#test-connectivity](https://binance-docs.github.io/apidocs/delivery/en/#test-connectivity)  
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
