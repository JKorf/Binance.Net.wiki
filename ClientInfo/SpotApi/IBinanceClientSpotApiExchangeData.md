### IBinanceClientSpotApiExchangeData
`BinanceClient > SpotApi > ExchangeData`  
*[generated documentation]*  
*Binance Spot exchange data endpoints. Exchange data includes market data (tickers, order books, etc) and system status.*
  

***

<details>
<summary>
<b>GetAggregatedTradeHistoryAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#compressed-aggregate-trades-list](https://binance-docs.github.io/apidocs/spot/en/#compressed-aggregate-trades-list)  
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
<b>GetAllBookPricesAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#symbol-order-book-ticker](https://binance-docs.github.io/apidocs/spot/en/#symbol-order-book-ticker)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinanceBookPrice>>> GetAllBookPricesAsync([Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`ct`|Cancellation token|

*Gets the best price/quantity on the order book for all symbols.*  

</p>
</details>

***

<details>
<summary>
<b>GetAssetDetailsAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#asset-detail-user_data](https://binance-docs.github.io/apidocs/spot/en/#asset-detail-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<Dictionary<string, BinanceAssetDetails>>> GetAssetDetailsAsync([Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Gets the withdraw/deposit details for an asset*  

</p>
</details>

***

<details>
<summary>
<b>GetBookPriceAsync</b>  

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
<b>GetCurrentAvgPriceAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#current-average-price](https://binance-docs.github.io/apidocs/spot/en/#current-average-price)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceAveragePrice>> GetCurrentAvgPriceAsync(string symbol, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to get the data for|
|`ct`|Cancellation token|

*Gets current average price for a symbol*  

</p>
</details>

***

<details>
<summary>
<b>GetExchangeInfoAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#exchange-information](https://binance-docs.github.io/apidocs/spot/en/#exchange-information)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceExchangeInfo>> GetExchangeInfoAsync(string symbol, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|Symbol to get data for token|
|`ct`|Cancellation token|

*Get's information about the exchange including rate limits and information on the provided symbol*  

</p>
</details>

***

<details>
<summary>
<b>GetExchangeInfoAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#exchange-information](https://binance-docs.github.io/apidocs/spot/en/#exchange-information)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceExchangeInfo>> GetExchangeInfoAsync(IEnumerable<string> symbols, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbols`|Symbols to get data for token|
|`ct`|Cancellation token|

*Get's information about the exchange including rate limits and information on the provided symbols*  

</p>
</details>

***

<details>
<summary>
<b>GetExchangeInfoAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#exchange-information](https://binance-docs.github.io/apidocs/spot/en/#exchange-information)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceExchangeInfo>> GetExchangeInfoAsync([Optional] CancellationToken ct);  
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
<b>GetIsolatedMarginSymbolAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#query-isolated-margin-symbol-user_data](https://binance-docs.github.io/apidocs/spot/en/#query-isolated-margin-symbol-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceIsolatedMarginSymbol>> GetIsolatedMarginSymbolAsync(string symbol, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Isolated margin symbol info*  

</p>
</details>

***

<details>
<summary>
<b>GetIsolatedMarginSymbolsAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#get-all-isolated-margin-symbol-user_data](https://binance-docs.github.io/apidocs/spot/en/#get-all-isolated-margin-symbol-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinanceIsolatedMarginSymbol>>> GetIsolatedMarginSymbolsAsync([Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Isolated margin symbol info*  

</p>
</details>

***

<details>
<summary>
<b>GetKlinesAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#kline-candlestick-data](https://binance-docs.github.io/apidocs/spot/en/#kline-candlestick-data)  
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
<b>GetLeveragedTokenInfoAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#get-blvt-info-market_data](https://binance-docs.github.io/apidocs/spot/en/#get-blvt-info-market_data)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinanceBlvtInfo>>> GetLeveragedTokenInfoAsync([Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Get blvt info*  

</p>
</details>

***

<details>
<summary>
<b>GetLeveragedTokensHistoricalKlinesAsync</b>  

[https://binance-docs.github.io/apidocs/futures/en/#historical-blvt-nav-kline-candlestick](https://binance-docs.github.io/apidocs/futures/en/#historical-blvt-nav-kline-candlestick)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinanceBlvtKline>>> GetLeveragedTokensHistoricalKlinesAsync(string symbol, KlineInterval interval, [Optional] DateTime? startTime, [Optional] DateTime? endTime, [Optional] int? limit, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The token|
|`interval`|Kline interval|
|`startTime`|Filter by startTime|
|`endTime`|Filter by endTime|
|`limit`|Number of results|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Get's historical klines*  

</p>
</details>

***

<details>
<summary>
<b>GetLiquidityPoolConfigurationAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#get-pool-configure-user_data](https://binance-docs.github.io/apidocs/spot/en/#get-pool-configure-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinanceBSwapPoolConfig>>> GetLiquidityPoolConfigurationAsync(int poolId, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`poolId`|Id of the pool|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Get pool config*  

</p>
</details>

***

<details>
<summary>
<b>GetLiquidityPoolsAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#list-all-swap-pools-market_data](https://binance-docs.github.io/apidocs/spot/en/#list-all-swap-pools-market_data)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinanceBSwapPool>>> GetLiquidityPoolsAsync([Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Get all swap pools*  

</p>
</details>

***

<details>
<summary>
<b>GetMarginAssetAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#query-margin-asset-market_data](https://binance-docs.github.io/apidocs/spot/en/#query-margin-asset-market_data)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceMarginAsset>> GetMarginAssetAsync(string asset, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`asset`|The symbol to get|
|`ct`|Cancellation token|

*Get a margin asset*  

</p>
</details>

***

<details>
<summary>
<b>GetMarginAssetsAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#get-all-margin-assets-market_data](https://binance-docs.github.io/apidocs/spot/en/#get-all-margin-assets-market_data)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinanceMarginAsset>>> GetMarginAssetsAsync([Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`ct`|Cancellation token|

*Get all assets available for margin trading*  

</p>
</details>

***

<details>
<summary>
<b>GetMarginPriceIndexAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#query-margin-priceindex-market_data](https://binance-docs.github.io/apidocs/spot/en/#query-margin-priceindex-market_data)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceMarginPriceIndex>> GetMarginPriceIndexAsync(string symbol, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to get|
|`ct`|Cancellation token|

*Get margin price index*  

</p>
</details>

***

<details>
<summary>
<b>GetMarginSymbolAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#query-cross-margin-pair-market_data](https://binance-docs.github.io/apidocs/spot/en/#query-cross-margin-pair-market_data)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceMarginPair>> GetMarginSymbolAsync(string symbol, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to get|
|`ct`|Cancellation token|

*Get a margin pair*  

</p>
</details>

***

<details>
<summary>
<b>GetMarginSymbolsAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#get-all-cross-margin-pairs-market_data](https://binance-docs.github.io/apidocs/spot/en/#get-all-cross-margin-pairs-market_data)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinanceMarginPair>>> GetMarginSymbolsAsync([Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`ct`|Cancellation token|

*Get all asset pairs available for margin trading*  

</p>
</details>

***

<details>
<summary>
<b>GetOrderBookAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#order-book](https://binance-docs.github.io/apidocs/spot/en/#order-book)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceOrderBook>> GetOrderBookAsync(string symbol, [Optional] int? limit, [Optional] CancellationToken ct);  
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

[https://binance-docs.github.io/apidocs/spot/en/#symbol-price-ticker](https://binance-docs.github.io/apidocs/spot/en/#symbol-price-ticker)  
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

[https://binance-docs.github.io/apidocs/spot/en/#symbol-price-ticker](https://binance-docs.github.io/apidocs/spot/en/#symbol-price-ticker)  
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
<b>GetProductsAsync</b>  

</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinanceProduct>>> GetProductsAsync([Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`ct`|Cancellation token|

*Get general data for the products available on Binance*  
*NOTE: This is not an official endpoint and might be changed or removed at any point by Binance*  

</p>
</details>

***

<details>
<summary>
<b>GetRecentTradesAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#recent-trades-list](https://binance-docs.github.io/apidocs/spot/en/#recent-trades-list)  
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

[https://binance-docs.github.io/apidocs/spot/en/#check-server-time](https://binance-docs.github.io/apidocs/spot/en/#check-server-time)  
</summary>
<p>

```C#  
Task<WebCallResult<DateTime>> GetServerTimeAsync([Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`ct`|Cancellation token|

*Requests the server for the local time*  

</p>
</details>

***

<details>
<summary>
<b>GetSystemStatusAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#system-status-system](https://binance-docs.github.io/apidocs/spot/en/#system-status-system)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceSystemStatus>> GetSystemStatusAsync([Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`ct`|Cancellation token|

*Gets the status of the Binance platform*  

</p>
</details>

***

<details>
<summary>
<b>GetTickerAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#24hr-ticker-price-change-statistics](https://binance-docs.github.io/apidocs/spot/en/#24hr-ticker-price-change-statistics)  
</summary>
<p>

```C#  
Task<WebCallResult<IBinanceTick>> GetTickerAsync(string symbol, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to get the data for|
|`ct`|Cancellation token|

*Get data regarding the last 24 hours for the provided symbol*  

</p>
</details>

***

<details>
<summary>
<b>GetTickersAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#24hr-ticker-price-change-statistics](https://binance-docs.github.io/apidocs/spot/en/#24hr-ticker-price-change-statistics)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<IBinanceTick>>> GetTickersAsync([Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`ct`|Cancellation token|

*Get data regarding the last 24 hours for all symbols*  

</p>
</details>

***

<details>
<summary>
<b>GetTradeFeeAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#trade-fee-user_data](https://binance-docs.github.io/apidocs/spot/en/#trade-fee-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinanceTradeFee>>> GetTradeFeeAsync([Optional] string? symbol, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|Symbol to get withdrawal fee for|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Gets the trade fee for a symbol*  

</p>
</details>

***

<details>
<summary>
<b>GetTradeHistoryAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#old-trade-lookup-market_data](https://binance-docs.github.io/apidocs/spot/en/#old-trade-lookup-market_data)  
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

[https://binance-docs.github.io/apidocs/spot/en/#test-connectivity](https://binance-docs.github.io/apidocs/spot/en/#test-connectivity)  
</summary>
<p>

```C#  
Task<WebCallResult<long>> PingAsync([Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`ct`|Cancellation token|

*Pings the Binance API*  

</p>
</details>
