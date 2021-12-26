### IBinanceClientCoinFuturesApiTrading
`BinanceClient > CoinFuturesApi > Trading`  
*[generated documentation]*  
*Binance COIN-M futures trading endpoints, placing and mananging orders.*
  

***

<details>
<summary>
<b>CancelAllOrdersAfterTimeoutAsync</b>  

[https://binance-docs.github.io/apidocs/delivery/en/#auto-cancel-all-open-orders-trade](https://binance-docs.github.io/apidocs/delivery/en/#auto-cancel-all-open-orders-trade)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceFuturesCountDownResult>> CancelAllOrdersAfterTimeoutAsync(string symbol, TimeSpan countDownTime, [Optional] long? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol|
|`countDownTime`|The time after which all open orders should cancel, or 0 to cancel an existing timer|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Cancel all open orders of the specified symbol at the end of the specified countdown. This rest endpoint means to ensure your open orders are canceled in case of an outage. The endpoint should be called repeatedly as heartbeats*  
*so that the existing countdown time can be canceled and replaced by a new one.*  

</p>
</details>

***

<details>
<summary>
<b>CancelAllOrdersAsync</b>  

[https://binance-docs.github.io/apidocs/delivery/en/#cancel-all-open-orders-trade](https://binance-docs.github.io/apidocs/delivery/en/#cancel-all-open-orders-trade)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceFuturesCancelAllOrders>> CancelAllOrdersAsync(string symbol, [Optional] long? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol the order is for|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Cancels all open orders*  

</p>
</details>

***

<details>
<summary>
<b>CancelMultipleOrdersAsync</b>  

[https://binance-docs.github.io/apidocs/delivery/en/#cancel-multiple-orders-trade](https://binance-docs.github.io/apidocs/delivery/en/#cancel-multiple-orders-trade)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<CallResult<BinanceFuturesCancelOrder>>>> CancelMultipleOrdersAsync(string symbol, [Optional] List<long>? orderIdList, [Optional] List<string>? origClientOrderIdList, [Optional] long? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol the order is for|
|`orderIdList`|The list of order ids to cancel|
|`origClientOrderIdList`|The list of client order ids to cancel|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Cancels muliple orders*  

</p>
</details>

***

<details>
<summary>
<b>CancelOrderAsync</b>  

[https://binance-docs.github.io/apidocs/delivery/en/#cancel-order-trade](https://binance-docs.github.io/apidocs/delivery/en/#cancel-order-trade)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceFuturesCancelOrder>> CancelOrderAsync(string symbol, [Optional] long? orderId, [Optional] string? origClientOrderId, [Optional] long? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol the order is for|
|`orderId`|The order id of the order|
|`origClientOrderId`|The client order id of the order|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Cancels a pending order*  

</p>
</details>

***

<details>
<summary>
<b>GetForcedOrdersAsync</b>  

[https://binance-docs.github.io/apidocs/delivery/en/#user-39-s-force-orders-user_data](https://binance-docs.github.io/apidocs/delivery/en/#user-39-s-force-orders-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinanceFuturesOrder>>> GetForcedOrdersAsync([Optional] string? symbol, [Optional] AutoCloseType? closeType, [Optional] DateTime? startTime, [Optional] DateTime? endTime, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to get forced orders for|
|`closeType`|Filter by reason for close|
|`startTime`|Filter by start time|
|`endTime`|Filter by end time|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Gets a list of users forced orders*  

</p>
</details>

***

<details>
<summary>
<b>GetOpenOrderAsync</b>  

[https://binance-docs.github.io/apidocs/delivery/en/#query-current-open-order-user_data](https://binance-docs.github.io/apidocs/delivery/en/#query-current-open-order-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceFuturesOrder>> GetOpenOrderAsync(string symbol, [Optional] long? orderId, [Optional] string? origClientOrderId, [Optional] long? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol the order is for|
|`orderId`|The order id of the order|
|`origClientOrderId`|The client order id of the order|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Retrieves data for a specific open order. Either orderId or origClientOrderId should be provided.*  

</p>
</details>

***

<details>
<summary>
<b>GetOpenOrdersAsync</b>  

[https://binance-docs.github.io/apidocs/delivery/en/#current-all-open-orders-user_data](https://binance-docs.github.io/apidocs/delivery/en/#current-all-open-orders-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinanceFuturesOrder>>> GetOpenOrdersAsync([Optional] string? symbol, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to get open orders for|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Gets a list of open orders*  

</p>
</details>

***

<details>
<summary>
<b>GetOrderAsync</b>  

[https://binance-docs.github.io/apidocs/delivery/en/#query-order-user_data](https://binance-docs.github.io/apidocs/delivery/en/#query-order-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceFuturesOrder>> GetOrderAsync(string symbol, [Optional] long? orderId, [Optional] string? origClientOrderId, [Optional] long? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol the order is for|
|`orderId`|The order id of the order|
|`origClientOrderId`|The client order id of the order|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Retrieves data for a specific order. Either orderId or origClientOrderId should be provided.*  

</p>
</details>

***

<details>
<summary>
<b>GetOrdersAsync</b>  

[https://binance-docs.github.io/apidocs/delivery/en/#all-orders-user_data](https://binance-docs.github.io/apidocs/delivery/en/#all-orders-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinanceFuturesOrder>>> GetOrdersAsync([Optional] string? symbol, [Optional] long? orderId, [Optional] DateTime? startTime, [Optional] DateTime? endTime, [Optional] int? limit, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to get orders for|
|`orderId`|If set, only orders with an order id higher than the provided will be returned|
|`startTime`|If set, only orders placed after this time will be returned|
|`endTime`|If set, only orders placed before this time will be returned|
|`limit`|Max number of results|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Gets all orders for the provided symbol*  

</p>
</details>

***

<details>
<summary>
<b>GetUserTradesAsync</b>  

[https://binance-docs.github.io/apidocs/delivery/en/#account-trade-list-user_data](https://binance-docs.github.io/apidocs/delivery/en/#account-trade-list-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinanceFuturesCoinTrade>>> GetUserTradesAsync([Optional] string? symbol, [Optional] string? pair, [Optional] DateTime? startTime, [Optional] DateTime? endTime, [Optional] int? limit, [Optional] long? fromId, [Optional] long? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|Symbol to get trades for|
|`pair`|Symbol to get trades for|
|`startTime`|Orders newer than this date will be retrieved|
|`endTime`|Orders older than this date will be retrieved|
|`limit`|The max number of results|
|`fromId`|TradeId to fetch from. Default gets most recent trades|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Gets all user trades for provided symbol*  

</p>
</details>

***

<details>
<summary>
<b>PlaceMultipleOrdersAsync</b>  

[https://binance-docs.github.io/apidocs/delivery/en/#place-multiple-orders-trade](https://binance-docs.github.io/apidocs/delivery/en/#place-multiple-orders-trade)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<CallResult<BinanceFuturesPlacedOrder>>>> PlaceMultipleOrdersAsync(BinanceFuturesBatchOrder[] orders, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`orders`|The orders to place|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Place multiple orders in one call*  

</p>
</details>

***

<details>
<summary>
<b>PlaceOrderAsync</b>  

[https://binance-docs.github.io/apidocs/delivery/en/#new-order-trade](https://binance-docs.github.io/apidocs/delivery/en/#new-order-trade)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceFuturesPlacedOrder>> PlaceOrderAsync(string symbol, OrderSide side, OrderType type, decimal? quantity, [Optional] decimal? price, [Optional] PositionSide? positionSide, [Optional] TimeInForce? timeInForce, [Optional] bool? reduceOnly, [Optional] string? newClientOrderId, [Optional] decimal? stopPrice, [Optional] decimal? activationPrice, [Optional] decimal? callbackRate, [Optional] WorkingType? workingType, [Optional] bool? closePosition, [Optional] OrderResponseType? orderResponseType, [Optional] bool? priceProtect, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol the order is for|
|`side`|The order side (buy/sell)|
|`type`|The order type|
|`quantity`|The quantity of the base symbol|
|`price`|The price to use|
|`positionSide`|The position side|
|`timeInForce`|Lifetime of the order (GoodTillCancel/ImmediateOrCancel/FillOrKill)|
|`reduceOnly`|Specify as true if the order is intended to only reduce the position|
|`newClientOrderId`|Unique id for order|
|`stopPrice`|Used for stop orders|
|`activationPrice`|Used with TRAILING_STOP_MARKET orders, default as the latest price（supporting different workingType)|
|`callbackRate`|Used with TRAILING_STOP_MARKET orders|
|`workingType`|stopPrice triggered by: "MARK_PRICE", "CONTRACT_PRICE"|
|`closePosition`|Close-All，used with STOP_MARKET or TAKE_PROFIT_MARKET.|
|`orderResponseType`|The response type. Default Acknowledge|
|`priceProtect`|If true when price reaches stopPrice, difference between "MARK_PRICE" and "CONTRACT_PRICE" cannot be larger than "triggerProtect" of the symbol.|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Places a new order*  

</p>
</details>
