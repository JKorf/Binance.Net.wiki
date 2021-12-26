### IBinanceSocketClientCoinFuturesStreams
`BinanceClient > CoinFuturesApi > CoinFuturesStreams`  
*[generated documentation]*  
*Binance Coin futures streams*
  

***

<details>
<summary>
<b>SubscribeToAggregatedTradeUpdatesAsync</b>  

[https://binance-docs.github.io/apidocs/delivery/en/#aggregate-trade-streams](https://binance-docs.github.io/apidocs/delivery/en/#aggregate-trade-streams)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToAggregatedTradeUpdatesAsync(string symbol, Action<DataEvent<BinanceStreamAggregatedTrade>> onMessage, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol|
|`onMessage`|The event handler for the received data|
|`ct`|Cancellation token for closing this subscription|

*Subscribes to the aggregated trades update stream for the provided symbol*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToAggregatedTradeUpdatesAsync</b>  

[https://binance-docs.github.io/apidocs/delivery/en/#aggregate-trade-streams](https://binance-docs.github.io/apidocs/delivery/en/#aggregate-trade-streams)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToAggregatedTradeUpdatesAsync(IEnumerable<string> symbols, Action<DataEvent<BinanceStreamAggregatedTrade>> onMessage, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbols`|The symbols|
|`onMessage`|The event handler for the received data|
|`ct`|Cancellation token for closing this subscription|

*Subscribes to the aggregated trades update stream for the provided symbols*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToAllBookTickerUpdatesAsync</b>  

[https://binance-docs.github.io/apidocs/delivery/en/#all-book-tickers-stream](https://binance-docs.github.io/apidocs/delivery/en/#all-book-tickers-stream)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToAllBookTickerUpdatesAsync(Action<DataEvent<BinanceStreamBookPrice>> onMessage, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`onMessage`|The event handler for the received data|
|`ct`|Cancellation token for closing this subscription|

*Subscribes to all book ticker update streams*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToAllLiquidationUpdatesAsync</b>  

[https://binance-docs.github.io/apidocs/delivery/en/#all-market-liquidation-order-streams](https://binance-docs.github.io/apidocs/delivery/en/#all-market-liquidation-order-streams)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToAllLiquidationUpdatesAsync(Action<DataEvent<BinanceFuturesStreamLiquidation>> onMessage, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`onMessage`|The event handler for the received data|
|`ct`|Cancellation token for closing this subscription|

*Subscribes to all forced liquidations stream*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToAllMiniTickerUpdatesAsync</b>  

[https://binance-docs.github.io/apidocs/delivery/en/#all-market-mini-tickers-stream](https://binance-docs.github.io/apidocs/delivery/en/#all-market-mini-tickers-stream)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToAllMiniTickerUpdatesAsync(Action<DataEvent<IEnumerable<IBinanceMiniTick>>> onMessage, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`onMessage`|The event handler for the received data|
|`ct`|Cancellation token for closing this subscription|

*Subscribes to mini ticker updates stream for all symbols*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToAllTickerUpdatesAsync</b>  

[https://binance-docs.github.io/apidocs/delivery/en/#all-market-tickers-streams](https://binance-docs.github.io/apidocs/delivery/en/#all-market-tickers-streams)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToAllTickerUpdatesAsync(Action<DataEvent<IEnumerable<IBinanceTick>>> onMessage, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`onMessage`|The event handler for the received data|
|`ct`|Cancellation token for closing this subscription|

*Subscribes to ticker updates stream for all symbols*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToBookTickerUpdatesAsync</b>  

[https://binance-docs.github.io/apidocs/delivery/en/#individual-symbol-book-ticker-streams](https://binance-docs.github.io/apidocs/delivery/en/#individual-symbol-book-ticker-streams)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToBookTickerUpdatesAsync(string symbol, Action<DataEvent<BinanceFuturesStreamBookPrice>> onMessage, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol|
|`onMessage`|The event handler for the received data|
|`ct`|Cancellation token for closing this subscription|

*Subscribes to the book ticker update stream for the provided symbol*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToBookTickerUpdatesAsync</b>  

[https://binance-docs.github.io/apidocs/delivery/en/#individual-symbol-book-ticker-streams](https://binance-docs.github.io/apidocs/delivery/en/#individual-symbol-book-ticker-streams)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToBookTickerUpdatesAsync(IEnumerable<string> symbols, Action<DataEvent<BinanceFuturesStreamBookPrice>> onMessage, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbols`|The symbols|
|`onMessage`|The event handler for the received data|
|`ct`|Cancellation token for closing this subscription|

*Subscribes to the book ticker update stream for the provided symbols*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToContinuousContractKlineUpdatesAsync</b>  

[https://binance-docs.github.io/apidocs/delivery/en/#continuous-contract-kline-candlestick-streams](https://binance-docs.github.io/apidocs/delivery/en/#continuous-contract-kline-candlestick-streams)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToContinuousContractKlineUpdatesAsync(string pair, ContractType contractType, KlineInterval interval, Action<DataEvent<BinanceStreamKlineData>> onMessage, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`pair`|The pair|
|`contractType`|The contract type|
|`interval`|The interval of the candlesticks|
|`onMessage`|The event handler for the received data|
|`ct`|Cancellation token for closing this subscription|

*Subscribes to the continuous contract candlestick update stream for the provided pair*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToContinuousContractKlineUpdatesAsync</b>  

[https://binance-docs.github.io/apidocs/delivery/en/#continuous-contract-kline-candlestick-streams](https://binance-docs.github.io/apidocs/delivery/en/#continuous-contract-kline-candlestick-streams)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToContinuousContractKlineUpdatesAsync(IEnumerable<string> pairs, ContractType contractType, KlineInterval interval, Action<DataEvent<BinanceStreamKlineData>> onMessage, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`pairs`|The pairs|
|`contractType`|The contract type|
|`interval`|The interval of the candlesticks|
|`onMessage`|The event handler for the received data|
|`ct`|Cancellation token for closing this subscription|

*Subscribes to the continuous contract candlestick update stream for the provided pairs*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToIndexKlineUpdatesAsync</b>  

[https://binance-docs.github.io/apidocs/delivery/en/#index-kline-candlestick-streams](https://binance-docs.github.io/apidocs/delivery/en/#index-kline-candlestick-streams)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToIndexKlineUpdatesAsync(string pair, KlineInterval interval, Action<DataEvent<BinanceStreamIndexKlineData>> onMessage, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`pair`|The pair|
|`interval`|The interval of the candlesticks|
|`onMessage`|The event handler for the received data|
|`ct`|Cancellation token for closing this subscription|

*Subscribes to the index candlestick update stream for the provided pair*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToIndexKlineUpdatesAsync</b>  

[https://binance-docs.github.io/apidocs/delivery/en/#index-kline-candlestick-streams](https://binance-docs.github.io/apidocs/delivery/en/#index-kline-candlestick-streams)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToIndexKlineUpdatesAsync(IEnumerable<string> pairs, KlineInterval interval, Action<DataEvent<BinanceStreamIndexKlineData>> onMessage, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`pairs`|The pairs|
|`interval`|The interval of the candlesticks|
|`onMessage`|The event handler for the received data|
|`ct`|Cancellation token for closing this subscription|

*Subscribes to the index candlestick update stream for the provided pairs*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToIndexPriceUpdatesAsync</b>  

[https://binance-docs.github.io/apidocs/delivery/en/#index-price-stream](https://binance-docs.github.io/apidocs/delivery/en/#index-price-stream)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToIndexPriceUpdatesAsync(string pair, int? updateInterval, Action<DataEvent<IEnumerable<BinanceFuturesStreamIndexPrice>>> onMessage, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`pair`|The symbol|
|`updateInterval`|Update interval in milliseconds, either 1000 or 3000. Defaults to 3000|
|`onMessage`|The event handler for the received data|
|`ct`|Cancellation token for closing this subscription|

*Subscribes to the Index price update stream for a single pair*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToIndexPriceUpdatesAsync</b>  

[https://binance-docs.github.io/apidocs/delivery/en/#index-price-stream](https://binance-docs.github.io/apidocs/delivery/en/#index-price-stream)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToIndexPriceUpdatesAsync(IEnumerable<string> pairs, int? updateInterval, Action<DataEvent<IEnumerable<BinanceFuturesStreamIndexPrice>>> onMessage, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`pairs`|The pairs|
|`updateInterval`|Update interval in milliseconds, either 1000 or 3000. Defaults to 3000|
|`onMessage`|The event handler for the received data|
|`ct`|Cancellation token for closing this subscription|

*Subscribes to the Index price update stream for a list of pairs*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToKlineUpdatesAsync</b>  

[https://binance-docs.github.io/apidocs/delivery/en/#kline-candlestick-streams](https://binance-docs.github.io/apidocs/delivery/en/#kline-candlestick-streams)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToKlineUpdatesAsync(string symbol, KlineInterval interval, Action<DataEvent<IBinanceStreamKlineData>> onMessage, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol|
|`interval`|The interval of the candlesticks|
|`onMessage`|The event handler for the received data|
|`ct`|Cancellation token for closing this subscription|

*Subscribes to the candlestick update stream for the provided symbol*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToKlineUpdatesAsync</b>  

[https://binance-docs.github.io/apidocs/delivery/en/#kline-candlestick-streams](https://binance-docs.github.io/apidocs/delivery/en/#kline-candlestick-streams)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToKlineUpdatesAsync(string symbol, IEnumerable<KlineInterval> intervals, Action<DataEvent<IBinanceStreamKlineData>> onMessage, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol|
|`intervals`|The intervals of the candlesticks|
|`onMessage`|The event handler for the received data|
|`ct`|Cancellation token for closing this subscription|

*Subscribes to the candlestick update stream for the provided symbol and intervals*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToKlineUpdatesAsync</b>  

[https://binance-docs.github.io/apidocs/delivery/en/#kline-candlestick-streams](https://binance-docs.github.io/apidocs/delivery/en/#kline-candlestick-streams)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToKlineUpdatesAsync(IEnumerable<string> symbols, KlineInterval interval, Action<DataEvent<IBinanceStreamKlineData>> onMessage, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbols`|The symbols|
|`interval`|The interval of the candlesticks|
|`onMessage`|The event handler for the received data|
|`ct`|Cancellation token for closing this subscription|

*Subscribes to the candlestick update stream for the provided symbols*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToKlineUpdatesAsync</b>  

[https://binance-docs.github.io/apidocs/delivery/en/#kline-candlestick-streams](https://binance-docs.github.io/apidocs/delivery/en/#kline-candlestick-streams)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToKlineUpdatesAsync(IEnumerable<string> symbols, IEnumerable<KlineInterval> intervals, Action<DataEvent<IBinanceStreamKlineData>> onMessage, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbols`|The symbols|
|`intervals`|The intervals of the candlesticks|
|`onMessage`|The event handler for the received data|
|`ct`|Cancellation token for closing this subscription|

*Subscribes to the candlestick update stream for the provided symbols and intervals*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToLiquidationUpdatesAsync</b>  

[https://binance-docs.github.io/apidocs/delivery/en/#liquidation-order-streams](https://binance-docs.github.io/apidocs/delivery/en/#liquidation-order-streams)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToLiquidationUpdatesAsync(string symbol, Action<DataEvent<BinanceFuturesStreamLiquidation>> onMessage, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol|
|`onMessage`|The event handler for the received data|
|`ct`|Cancellation token for closing this subscription|

*Subscribes to specific symbol forced liquidations stream*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToLiquidationUpdatesAsync</b>  

[https://binance-docs.github.io/apidocs/delivery/en/#liquidation-order-streams](https://binance-docs.github.io/apidocs/delivery/en/#liquidation-order-streams)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToLiquidationUpdatesAsync(IEnumerable<string> symbols, Action<DataEvent<BinanceFuturesStreamLiquidation>> onMessage, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbols`|The symbols|
|`onMessage`|The event handler for the received data|
|`ct`|Cancellation token for closing this subscription|

*Subscribes to list of symbol forced liquidations stream*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToMarkPriceKlineUpdatesAsync</b>  

[https://binance-docs.github.io/apidocs/delivery/en/#mark-price-kline-candlestick-streams](https://binance-docs.github.io/apidocs/delivery/en/#mark-price-kline-candlestick-streams)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToMarkPriceKlineUpdatesAsync(string symbol, KlineInterval interval, Action<DataEvent<BinanceStreamIndexKlineData>> onMessage, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol|
|`interval`|The interval of the candlesticks|
|`onMessage`|The event handler for the received data|
|`ct`|Cancellation token for closing this subscription|

*Subscribes to the mark price candlestick update stream for the provided symbol*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToMarkPriceKlineUpdatesAsync</b>  

[https://binance-docs.github.io/apidocs/delivery/en/#mark-price-kline-candlestick-streams](https://binance-docs.github.io/apidocs/delivery/en/#mark-price-kline-candlestick-streams)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToMarkPriceKlineUpdatesAsync(IEnumerable<string> symbols, KlineInterval interval, Action<DataEvent<BinanceStreamIndexKlineData>> onMessage, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbols`|The symbols|
|`interval`|The interval of the candlesticks|
|`onMessage`|The event handler for the received data|
|`ct`|Cancellation token for closing this subscription|

*Subscribes to the mark price candlestick update stream for the provided symbols*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToMarkPriceUpdatesAsync</b>  

[https://binance-docs.github.io/apidocs/delivery/en/#mark-price-stream](https://binance-docs.github.io/apidocs/delivery/en/#mark-price-stream)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToMarkPriceUpdatesAsync(string symbol, int? updateInterval, Action<DataEvent<IEnumerable<BinanceFuturesCoinStreamMarkPrice>>> onMessage, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol|
|`updateInterval`|Update interval in milliseconds, either 1000 or 3000. Defaults to 3000|
|`onMessage`|The event handler for the received data|
|`ct`|Cancellation token for closing this subscription|

*Subscribes to the Mark price update stream for a single symbol*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToMarkPriceUpdatesAsync</b>  

[https://binance-docs.github.io/apidocs/delivery/en/#mark-price-stream](https://binance-docs.github.io/apidocs/delivery/en/#mark-price-stream)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToMarkPriceUpdatesAsync(IEnumerable<string> symbols, int? updateInterval, Action<DataEvent<IEnumerable<BinanceFuturesCoinStreamMarkPrice>>> onMessage, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbols`|The symbols|
|`updateInterval`|Update interval in milliseconds, either 1000 or 3000. Defaults to 3000|
|`onMessage`|The event handler for the received data|
|`ct`|Cancellation token for closing this subscription|

*Subscribes to the Mark price update stream for a list of symbols*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToMiniTickerUpdatesAsync</b>  

[https://binance-docs.github.io/apidocs/delivery/en/#individual-symbol-mini-ticker-stream](https://binance-docs.github.io/apidocs/delivery/en/#individual-symbol-mini-ticker-stream)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToMiniTickerUpdatesAsync(string symbol, Action<DataEvent<IBinanceMiniTick>> onMessage, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to subscribe to|
|`onMessage`|The event handler for the received data|
|`ct`|Cancellation token for closing this subscription|

*Subscribes to mini ticker updates stream for a specific symbol*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToMiniTickerUpdatesAsync</b>  

[https://binance-docs.github.io/apidocs/delivery/en/#individual-symbol-mini-ticker-stream](https://binance-docs.github.io/apidocs/delivery/en/#individual-symbol-mini-ticker-stream)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToMiniTickerUpdatesAsync(IEnumerable<string> symbols, Action<DataEvent<IBinanceMiniTick>> onMessage, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbols`|The symbols to subscribe to|
|`onMessage`|The event handler for the received data|
|`ct`|Cancellation token for closing this subscription|

*Subscribes to mini ticker updates stream for a list of symbol*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToOrderBookUpdatesAsync</b>  

[https://binance-docs.github.io/apidocs/delivery/en/#diff-book-depth-streams](https://binance-docs.github.io/apidocs/delivery/en/#diff-book-depth-streams)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToOrderBookUpdatesAsync(string symbol, int? updateInterval, Action<DataEvent<IBinanceFuturesEventOrderBook>> onMessage, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol|
|`updateInterval`|Update interval in milliseconds, either 0 or 100, 500 or 1000, depending on endpoint|
|`onMessage`|The event handler for the received data|
|`ct`|Cancellation token for closing this subscription|

*Subscribes to the order book updates for the provided symbol*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToOrderBookUpdatesAsync</b>  

[https://binance-docs.github.io/apidocs/delivery/en/#diff-book-depth-streams](https://binance-docs.github.io/apidocs/delivery/en/#diff-book-depth-streams)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToOrderBookUpdatesAsync(IEnumerable<string> symbols, int? updateInterval, Action<DataEvent<IBinanceFuturesEventOrderBook>> onMessage, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbols`|The symbols|
|`updateInterval`|Update interval in milliseconds, either 0 or 100, 500 or 1000, depending on endpoint|
|`onMessage`|The event handler for the received data|
|`ct`|Cancellation token for closing this subscription|

*Subscribes to the depth update stream for the provided symbols*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToPartialOrderBookUpdatesAsync</b>  

[https://binance-docs.github.io/apidocs/delivery/en/#partial-book-depth-streams](https://binance-docs.github.io/apidocs/delivery/en/#partial-book-depth-streams)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToPartialOrderBookUpdatesAsync(string symbol, int levels, int? updateInterval, Action<DataEvent<IBinanceFuturesEventOrderBook>> onMessage, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to subscribe on|
|`levels`|The amount of entries to be returned in the update|
|`updateInterval`|Update interval in milliseconds|
|`onMessage`|The event handler for the received data|
|`ct`|Cancellation token for closing this subscription|

*Subscribes to the depth updates for the provided symbol*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToPartialOrderBookUpdatesAsync</b>  

[https://binance-docs.github.io/apidocs/delivery/en/#partial-book-depth-streams](https://binance-docs.github.io/apidocs/delivery/en/#partial-book-depth-streams)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToPartialOrderBookUpdatesAsync(IEnumerable<string> symbols, int levels, int? updateInterval, Action<DataEvent<IBinanceFuturesEventOrderBook>> onMessage, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbols`|The symbols to subscribe on|
|`levels`|The amount of entries to be returned in the update of each symbol|
|`updateInterval`|Update interval in milliseconds, either 100 or 500. Defaults to 250|
|`onMessage`|The event handler for the received data|
|`ct`|Cancellation token for closing this subscription|

*Subscribes to the depth updates for the provided symbols*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToTickerUpdatesAsync</b>  

[https://binance-docs.github.io/apidocs/delivery/en/#individual-symbol-ticker-streams](https://binance-docs.github.io/apidocs/delivery/en/#individual-symbol-ticker-streams)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToTickerUpdatesAsync(string symbol, Action<DataEvent<IBinanceTick>> onMessage, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to subscribe to|
|`onMessage`|The event handler for the received data|
|`ct`|Cancellation token for closing this subscription|

*Subscribes to ticker updates stream for a specific symbol*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToTickerUpdatesAsync</b>  

[https://binance-docs.github.io/apidocs/delivery/en/#individual-symbol-ticker-streams](https://binance-docs.github.io/apidocs/delivery/en/#individual-symbol-ticker-streams)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToTickerUpdatesAsync(IEnumerable<string> symbols, Action<DataEvent<IBinanceTick>> onMessage, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbols`|The symbols to subscribe to|
|`onMessage`|The event handler for the received data|
|`ct`|Cancellation token for closing this subscription|

*Subscribes to ticker updates stream for a specific symbol*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToUserDataUpdatesAsync</b>  

[https://binance-docs.github.io/apidocs/delivery/en/#user-data-streams](https://binance-docs.github.io/apidocs/delivery/en/#user-data-streams)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToUserDataUpdatesAsync(string listenKey, Action<DataEvent<BinanceFuturesStreamConfigUpdate>>? onLeverageUpdate, Action<DataEvent<BinanceFuturesStreamMarginUpdate>>? onMarginUpdate, Action<DataEvent<BinanceFuturesStreamAccountUpdate>>? onAccountUpdate, Action<DataEvent<BinanceFuturesStreamOrderUpdate>>? onOrderUpdate, Action<DataEvent<BinanceStreamEvent>> onListenKeyExpired, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`listenKey`|Listen key retrieved by the StartUserStream method|
|`onLeverageUpdate`|The event handler for leverage changed update|
|`onMarginUpdate`|The event handler for whenever a margin has changed|
|`onAccountUpdate`|The event handler for whenever an account update is received|
|`onOrderUpdate`|The event handler for whenever an order status update is received|
|`onListenKeyExpired`|Responds when the listen key for the stream has expired. Initiate a new instance of the stream here|
|`ct`|Cancellation token for closing this subscription|

*Subscribes to the account update stream. Prior to using this, the BinanceClient.Futures.UserStreams.StartUserStream method should be called.*  

</p>
</details>
