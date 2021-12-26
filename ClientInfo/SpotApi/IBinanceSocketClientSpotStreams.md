### IBinanceSocketClientSpotStreams
`BinanceClient > SpotApi > SpotStreams`  
*[generated documentation]*  
*Binance Spot streams*
  

***

<details>
<summary>
<b>SubscribeToAggregatedTradeUpdatesAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#aggregate-trade-streams](https://binance-docs.github.io/apidocs/spot/en/#aggregate-trade-streams)  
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

[https://binance-docs.github.io/apidocs/spot/en/#aggregate-trade-streams](https://binance-docs.github.io/apidocs/spot/en/#aggregate-trade-streams)  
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

[https://binance-docs.github.io/apidocs/spot/en/#all-book-tickers-stream](https://binance-docs.github.io/apidocs/spot/en/#all-book-tickers-stream)  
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
<b>SubscribeToAllMiniTickerUpdatesAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#all-market-mini-tickers-stream](https://binance-docs.github.io/apidocs/spot/en/#all-market-mini-tickers-stream)  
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

[https://binance-docs.github.io/apidocs/spot/en/#all-market-tickers-stream](https://binance-docs.github.io/apidocs/spot/en/#all-market-tickers-stream)  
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

[https://binance-docs.github.io/apidocs/spot/en/#individual-symbol-book-ticker-streams](https://binance-docs.github.io/apidocs/spot/en/#individual-symbol-book-ticker-streams)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToBookTickerUpdatesAsync(string symbol, Action<DataEvent<BinanceStreamBookPrice>> onMessage, [Optional] CancellationToken ct);  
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

[https://binance-docs.github.io/apidocs/spot/en/#individual-symbol-book-ticker-streams](https://binance-docs.github.io/apidocs/spot/en/#individual-symbol-book-ticker-streams)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToBookTickerUpdatesAsync(IEnumerable<string> symbols, Action<DataEvent<BinanceStreamBookPrice>> onMessage, [Optional] CancellationToken ct);  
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
<b>SubscribeToKlineUpdatesAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#kline-candlestick-streams](https://binance-docs.github.io/apidocs/spot/en/#kline-candlestick-streams)  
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

[https://binance-docs.github.io/apidocs/spot/en/#kline-candlestick-streams](https://binance-docs.github.io/apidocs/spot/en/#kline-candlestick-streams)  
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

[https://binance-docs.github.io/apidocs/spot/en/#kline-candlestick-streams](https://binance-docs.github.io/apidocs/spot/en/#kline-candlestick-streams)  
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

[https://binance-docs.github.io/apidocs/spot/en/#kline-candlestick-streams](https://binance-docs.github.io/apidocs/spot/en/#kline-candlestick-streams)  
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
<b>SubscribeToMiniTickerUpdatesAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#individual-symbol-mini-ticker-stream](https://binance-docs.github.io/apidocs/spot/en/#individual-symbol-mini-ticker-stream)  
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

[https://binance-docs.github.io/apidocs/spot/en/#individual-symbol-mini-ticker-stream](https://binance-docs.github.io/apidocs/spot/en/#individual-symbol-mini-ticker-stream)  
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

[https://binance-docs.github.io/apidocs/spot/en/#diff-depth-stream](https://binance-docs.github.io/apidocs/spot/en/#diff-depth-stream)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToOrderBookUpdatesAsync(string symbol, int? updateInterval, Action<DataEvent<IBinanceEventOrderBook>> onMessage, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol|
|`updateInterval`|Update interval in milliseconds|
|`onMessage`|The event handler for the received data|
|`ct`|Cancellation token for closing this subscription|

*Subscribes to the order book updates for the provided symbol*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToOrderBookUpdatesAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#diff-depth-stream](https://binance-docs.github.io/apidocs/spot/en/#diff-depth-stream)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToOrderBookUpdatesAsync(IEnumerable<string> symbols, int? updateInterval, Action<DataEvent<IBinanceEventOrderBook>> onMessage, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbols`|The symbols|
|`updateInterval`|Update interval in milliseconds|
|`onMessage`|The event handler for the received data|
|`ct`|Cancellation token for closing this subscription|

*Subscribes to the depth update stream for the provided symbols*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToPartialOrderBookUpdatesAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#partial-book-depth-streams](https://binance-docs.github.io/apidocs/spot/en/#partial-book-depth-streams)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToPartialOrderBookUpdatesAsync(string symbol, int levels, int? updateInterval, Action<DataEvent<IBinanceOrderBook>> onMessage, [Optional] CancellationToken ct);  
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

[https://binance-docs.github.io/apidocs/spot/en/#partial-book-depth-streams](https://binance-docs.github.io/apidocs/spot/en/#partial-book-depth-streams)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToPartialOrderBookUpdatesAsync(IEnumerable<string> symbols, int levels, int? updateInterval, Action<DataEvent<IBinanceOrderBook>> onMessage, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbols`|The symbols to subscribe on|
|`levels`|The amount of entries to be returned in the update of each symbol|
|`updateInterval`|Update interval in milliseconds|
|`onMessage`|The event handler for the received data|
|`ct`|Cancellation token for closing this subscription|

*Subscribes to the depth updates for the provided symbols*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToTickerUpdatesAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#individual-symbol-ticker-streams](https://binance-docs.github.io/apidocs/spot/en/#individual-symbol-ticker-streams)  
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

[https://binance-docs.github.io/apidocs/spot/en/#individual-symbol-ticker-streams](https://binance-docs.github.io/apidocs/spot/en/#individual-symbol-ticker-streams)  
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
<b>SubscribeToTradeUpdatesAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#trade-streams](https://binance-docs.github.io/apidocs/spot/en/#trade-streams)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToTradeUpdatesAsync(string symbol, Action<DataEvent<BinanceStreamTrade>> onMessage, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol|
|`onMessage`|The event handler for the received data|
|`ct`|Cancellation token for closing this subscription|

*Subscribes to the trades update stream for the provided symbol*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToTradeUpdatesAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#trade-streams](https://binance-docs.github.io/apidocs/spot/en/#trade-streams)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToTradeUpdatesAsync(IEnumerable<string> symbols, Action<DataEvent<BinanceStreamTrade>> onMessage, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbols`|The symbols|
|`onMessage`|The event handler for the received data|
|`ct`|Cancellation token for closing this subscription|

*Subscribes to the trades update stream for the provided symbols*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToUserDataUpdatesAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#user-data-streams](https://binance-docs.github.io/apidocs/spot/en/#user-data-streams)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToUserDataUpdatesAsync(string listenKey, Action<DataEvent<BinanceStreamOrderUpdate>>? onOrderUpdateMessage, Action<DataEvent<BinanceStreamOrderList>>? onOcoOrderUpdateMessage, Action<DataEvent<BinanceStreamPositionsUpdate>>? onAccountPositionMessage, Action<DataEvent<BinanceStreamBalanceUpdate>>? onAccountBalanceUpdate, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`listenKey`|Listen key retrieved by the StartUserStream method|
|`onOrderUpdateMessage`|The event handler for whenever an order status update is received|
|`onOcoOrderUpdateMessage`|The event handler for whenever an oco order status update is received|
|`onAccountPositionMessage`|The event handler for whenever an account position update is received. Account position updates are a list of changed funds|
|`onAccountBalanceUpdate`|The event handler for whenever a deposit or withdrawal has been processed and the account balance has changed|
|`ct`|Cancellation token for closing this subscription|

*Subscribes to the account update stream. Prior to using this, the BinanceClient.Spot.UserStreams.StartUserStream method should be called.*  

</p>
</details>
