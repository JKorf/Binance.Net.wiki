### IBinanceClientSpotApiTrading
`BinanceClient > SpotApi > Trading`  
*[generated documentation]*  
*Binance Spot trading endpoints, placing and mananging orders.*
  

***

<details>
<summary>
<b>AddToLiquidityPoolAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#add-liquidity-trade](https://binance-docs.github.io/apidocs/spot/en/#add-liquidity-trade)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceBSwapOperationResult>> AddToLiquidityPoolAsync(int poolId, string asset, decimal quantity, [Optional] LiquidityType? type, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`poolId`|The pool|
|`asset`|The asset|
|`quantity`|Quantity to add|
|`type`|Add type|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Add liquidity to a pool*  

</p>
</details>

***

<details>
<summary>
<b>AddToLiquidityPoolPreviewAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#add-liquidity-preview-user_data](https://binance-docs.github.io/apidocs/spot/en/#add-liquidity-preview-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceBSwapPreviewResult>> AddToLiquidityPoolPreviewAsync(int poolId, string asset, decimal quantity, LiquidityType type, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`poolId`|The pool|
|`asset`|The asset|
|`quantity`|Quantity to add|
|`type`|Add type|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Calculate expected share quantity for adding liquidity in single or dual token.*  

</p>
</details>

***

<details>
<summary>
<b>CancelAllMarginOrdersAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#margin-account-cancel-all-open-orders-on-a-symbol-trade](https://binance-docs.github.io/apidocs/spot/en/#margin-account-cancel-all-open-orders-on-a-symbol-trade)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinanceOrderBase>>> CancelAllMarginOrdersAsync(string symbol, [Optional] bool? isIsolated, [Optional] long? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol the to cancel orders for|
|`isIsolated`|For isolated margin or not|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Cancel all active orders for a symbol*  

</p>
</details>

***

<details>
<summary>
<b>CancelAllOrdersAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#cancel-all-open-orders-on-a-symbol-trade](https://binance-docs.github.io/apidocs/spot/en/#cancel-all-open-orders-on-a-symbol-trade)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinanceOrderBase>>> CancelAllOrdersAsync(string symbol, [Optional] long? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol the order is for|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Cancels all open orders on a symbol*  

</p>
</details>

***

<details>
<summary>
<b>CancelMarginOcoOrderAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#margin-account-cancel-oco-trade](https://binance-docs.github.io/apidocs/spot/en/#margin-account-cancel-oco-trade)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceMarginOrderOcoList>> CancelMarginOcoOrderAsync(string symbol, [Optional] bool? isIsolated, [Optional] long? orderListId, [Optional] string? listClientOrderId, [Optional] string? newClientOrderId, [Optional] long? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol the order is for|
|`isIsolated`|For isolated margin or not|
|`orderListId`|The id of the order list to cancel|
|`listClientOrderId`|The client order id of the order list to cancel|
|`newClientOrderId`|The new client order list id for the order list|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Cancels a pending margin oco order*  

</p>
</details>

***

<details>
<summary>
<b>CancelMarginOrderAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#margin-account-cancel-order-trade](https://binance-docs.github.io/apidocs/spot/en/#margin-account-cancel-order-trade)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceOrderBase>> CancelMarginOrderAsync(string symbol, [Optional] long? orderId, [Optional] string? origClientOrderId, [Optional] string? newClientOrderId, [Optional] bool? isIsolated, [Optional] long? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol the order is for|
|`orderId`|The order id of the order|
|`origClientOrderId`|The client order id of the order|
|`newClientOrderId`|Unique identifier for this cancel|
|`isIsolated`|For isolated margin or not|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Cancel an active order for margin account*  

</p>
</details>

***

<details>
<summary>
<b>CancelOcoOrderAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#cancel-oco-trade](https://binance-docs.github.io/apidocs/spot/en/#cancel-oco-trade)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceOrderOcoList>> CancelOcoOrderAsync(string symbol, [Optional] long? orderListId, [Optional] string? listClientOrderId, [Optional] string? newClientOrderId, [Optional] long? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol the order is for|
|`orderListId`|The id of the order list to cancel|
|`listClientOrderId`|The client order id of the order list to cancel|
|`newClientOrderId`|The new client order list id for the order list|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Cancels a pending oco order*  

</p>
</details>

***

<details>
<summary>
<b>CancelOrderAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#cancel-order-trade](https://binance-docs.github.io/apidocs/spot/en/#cancel-order-trade)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceOrderBase>> CancelOrderAsync(string symbol, [Optional] long? orderId, [Optional] string? origClientOrderId, [Optional] string? newClientOrderId, [Optional] long? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol the order is for|
|`orderId`|The order id of the order|
|`origClientOrderId`|The client order id of the order|
|`newClientOrderId`|Unique identifier for this cancel|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Cancels a pending order*  

</p>
</details>

***

<details>
<summary>
<b>GetLeveragedTokensRedemptionRecordsAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#query-redemption-record-user_data](https://binance-docs.github.io/apidocs/spot/en/#query-redemption-record-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinanceBlvtRedemption>>> GetLeveragedTokensRedemptionRecordsAsync([Optional] string? tokenName, [Optional] long? id, [Optional] DateTime? startTime, [Optional] DateTime? endTime, [Optional] int? limit, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`tokenName`|Filter by token|
|`id`|Filter by id|
|`startTime`|Filter by start time|
|`endTime`|Filter by end time|
|`limit`|Max number of results|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Get redemption records*  

</p>
</details>

***

<details>
<summary>
<b>GetLeveragedTokensSubscriptionRecordsAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#query-subscription-record-user_data](https://binance-docs.github.io/apidocs/spot/en/#query-subscription-record-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinanecBlvtSubscription>>> GetLeveragedTokensSubscriptionRecordsAsync([Optional] string? tokenName, [Optional] long? id, [Optional] DateTime? startTime, [Optional] DateTime? endTime, [Optional] int? limit, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`tokenName`|Filter by token|
|`id`|Filter by id|
|`startTime`|Filter by start time|
|`endTime`|Filter by end time|
|`limit`|Max number of results|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Get subscription records*  

</p>
</details>

***

<details>
<summary>
<b>GetLiquidityPoolInfoAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#get-liquidity-information-of-a-pool-user_data](https://binance-docs.github.io/apidocs/spot/en/#get-liquidity-information-of-a-pool-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinanceBSwapPoolLiquidity>>> GetLiquidityPoolInfoAsync([Optional] int? poolId, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`poolId`|Get a specific pool|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Get liquidity info for a pool*  

</p>
</details>

***

<details>
<summary>
<b>GetLiquidityPoolOperationRecordsAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#get-liquidity-operation-record-user_data](https://binance-docs.github.io/apidocs/spot/en/#get-liquidity-operation-record-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinanceBSwapOperation>>> GetLiquidityPoolOperationRecordsAsync([Optional] long? operationId, [Optional] int? poolId, [Optional] BSwapOperation? operation, [Optional] DateTime? startTime, [Optional] DateTime? endTime, [Optional] int? limit, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`operationId`|Filter by operationId|
|`poolId`|Filter by poolId|
|`operation`|Filter by operation|
|`startTime`|Filter by start time|
|`endTime`|Filter by end time|
|`limit`|Max number of results|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Get liquidity operation records*  

</p>
</details>

***

<details>
<summary>
<b>GetLiquidityPoolSwapHistoryAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#get-swap-history-user_data](https://binance-docs.github.io/apidocs/spot/en/#get-swap-history-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinanceBSwapRecord>>> GetLiquidityPoolSwapHistoryAsync([Optional] long? swapId, [Optional] BSwapStatus? status, [Optional] string? quoteAsset, [Optional] string? baseAsset, [Optional] DateTime? startTime, [Optional] DateTime? endTime, [Optional] int? limit, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`swapId`|Filter by swapId|
|`status`|Filter by status|
|`quoteAsset`|Filter by quote asset|
|`baseAsset`|Filter by base asset|
|`startTime`|Filter by start time|
|`endTime`|Filter by end time|
|`limit`|Max number of results|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Get swap history records*  

</p>
</details>

***

<details>
<summary>
<b>GetLiquidityPoolSwapQuoteAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#request-quote-user_data](https://binance-docs.github.io/apidocs/spot/en/#request-quote-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceBSwapQuote>> GetLiquidityPoolSwapQuoteAsync(string quoteAsset, string baseAsset, decimal quoteQuantity, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`quoteAsset`|Quote asset|
|`baseAsset`|Base asset|
|`quoteQuantity`|Quote quantity|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Request a quote for swap quote asset (selling asset) for base asset (buying asset), essentially price/exchange rates. quoteQty is quantity of quote asset(to sell).*  
*Please be noted the quote is for reference only, the actual price will change as the liquidity changes, it's recommended to swap immediate after request a quote for slippage prevention.*  

</p>
</details>

***

<details>
<summary>
<b>GetMarginOcoOrderAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#query-margin-account-39-s-oco-user_data](https://binance-docs.github.io/apidocs/spot/en/#query-margin-account-39-s-oco-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceMarginOrderOcoList>> GetMarginOcoOrderAsync([Optional] string? symbol, [Optional] bool? isIsolated, [Optional] long? orderListId, [Optional] string? origClientOrderId, [Optional] long? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|Mandatory for isolated margin, not supported for cross margin|
|`isIsolated`|For isolated margin or not|
|`orderListId`|The list order id of the order|
|`origClientOrderId`|Either orderListId or listClientOrderId must be provided|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Retrieves data for a specific margin oco order. Either orderListId or listClientOrderId should be provided.*  

</p>
</details>

***

<details>
<summary>
<b>GetMarginOcoOrdersAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#query-margin-account-39-s-all-oco-user_data](https://binance-docs.github.io/apidocs/spot/en/#query-margin-account-39-s-all-oco-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinanceMarginOrderOcoList>>> GetMarginOcoOrdersAsync([Optional] string? symbol, [Optional] bool? isIsolated, [Optional] long? fromId, [Optional] DateTime? startTime, [Optional] DateTime? endTime, [Optional] int? limit, [Optional] long? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|Mandatory for isolated margin, not supported for cross margin|
|`isIsolated`|For isolated margin or not|
|`fromId`|Only return oco orders with id higher than this|
|`startTime`|Only return oco orders placed later than this. Only valid if fromId isn't provided|
|`endTime`|Only return oco orders placed before this. Only valid if fromId isn't provided|
|`limit`|Max number of results|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Retrieves a list of margin oco orders matching the parameters*  

</p>
</details>

***

<details>
<summary>
<b>GetMarginOpenOcoOrdersAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#query-margin-account-39-s-open-oco-user_data](https://binance-docs.github.io/apidocs/spot/en/#query-margin-account-39-s-open-oco-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinanceMarginOrderOcoList>>> GetMarginOpenOcoOrdersAsync([Optional] string? symbol, [Optional] bool? isIsolated, [Optional] long? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|Mandatory for isolated margin, not supported for cross margin|
|`isIsolated`|For isolated margin or not|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Retrieves a list of open margin oco orders*  

</p>
</details>

***

<details>
<summary>
<b>GetMarginOrderAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#query-margin-account-39-s-order-user_data](https://binance-docs.github.io/apidocs/spot/en/#query-margin-account-39-s-order-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceOrder>> GetMarginOrderAsync(string symbol, [Optional] long? orderId, [Optional] string? origClientOrderId, [Optional] bool? isIsolated, [Optional] long? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol the order is for|
|`orderId`|The order id of the order|
|`origClientOrderId`|The client order id of the order|
|`isIsolated`|For isolated margin or not|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Retrieves data for a specific margin account order. Either orderId or origClientOrderId should be provided.*  

</p>
</details>

***

<details>
<summary>
<b>GetMarginOrdersAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#query-margin-account-39-s-all-orders-user_data](https://binance-docs.github.io/apidocs/spot/en/#query-margin-account-39-s-all-orders-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinanceOrder>>> GetMarginOrdersAsync(string symbol, [Optional] long? orderId, [Optional] DateTime? startTime, [Optional] DateTime? endTime, [Optional] int? limit, [Optional] bool? isIsolated, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to get orders for|
|`orderId`|If set, only orders with an order id higher than the provided will be returned|
|`startTime`|If set, only orders placed after this time will be returned|
|`endTime`|If set, only orders placed before this time will be returned|
|`limit`|Max number of results|
|`isIsolated`|For isolated margin or not|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Gets all margin account orders for the provided symbol*  

</p>
</details>

***

<details>
<summary>
<b>GetMarginUserTradesAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#query-margin-account-39-s-trade-list-user_data](https://binance-docs.github.io/apidocs/spot/en/#query-margin-account-39-s-trade-list-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinanceTrade>>> GetMarginUserTradesAsync(string symbol, [Optional] DateTime? startTime, [Optional] DateTime? endTime, [Optional] int? limit, [Optional] long? fromId, [Optional] bool? isIsolated, [Optional] long? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|Symbol to get trades for|
|`startTime`|Orders newer than this date will be retrieved|
|`endTime`|Orders older than this date will be retrieved|
|`limit`|The max number of results|
|`fromId`|TradeId to fetch from. Default gets most recent trades|
|`isIsolated`|For isolated margin or not|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Gets all user margin account trades for provided symbol*  

</p>
</details>

***

<details>
<summary>
<b>GetOcoOrderAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#query-oco-user_data](https://binance-docs.github.io/apidocs/spot/en/#query-oco-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceOrderOcoList>> GetOcoOrderAsync([Optional] long? orderListId, [Optional] string? listClientOrderId, [Optional] long? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`orderListId`|The list order id of the order|
|`listClientOrderId`|The client order id of the list order|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Retrieves data for a specific oco order. Either orderListId or listClientOrderId should be provided.*  

</p>
</details>

***

<details>
<summary>
<b>GetOcoOrdersAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#query-all-oco-user_data](https://binance-docs.github.io/apidocs/spot/en/#query-all-oco-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinanceOrderOcoList>>> GetOcoOrdersAsync([Optional] long? fromId, [Optional] DateTime? startTime, [Optional] DateTime? endTime, [Optional] int? limit, [Optional] long? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`fromId`|Only return oco orders with id higher than this|
|`startTime`|Only return oco orders placed later than this. Only valid if fromId isn't provided|
|`endTime`|Only return oco orders placed before this. Only valid if fromId isn't provided|
|`limit`|Max number of results|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Retrieves a list of oco orders matching the parameters*  

</p>
</details>

***

<details>
<summary>
<b>GetOpenMarginOrdersAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#query-margin-account-39-s-open-orders-user_data](https://binance-docs.github.io/apidocs/spot/en/#query-margin-account-39-s-open-orders-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinanceOrder>>> GetOpenMarginOrdersAsync([Optional] string? symbol, [Optional] bool? isIsolated, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to get open orders for|
|`isIsolated`|For isolated margin or not|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Gets a list of open margin account orders*  

</p>
</details>

***

<details>
<summary>
<b>GetOpenOcoOrdersAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#query-open-oco-user_data](https://binance-docs.github.io/apidocs/spot/en/#query-open-oco-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinanceOrderOcoList>>> GetOpenOcoOrdersAsync([Optional] long? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Retrieves a list of open oco orders*  

</p>
</details>

***

<details>
<summary>
<b>GetOpenOrdersAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#current-open-orders-user_data](https://binance-docs.github.io/apidocs/spot/en/#current-open-orders-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinanceOrder>>> GetOpenOrdersAsync([Optional] string? symbol, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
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

[https://binance-docs.github.io/apidocs/spot/en/#query-order-user_data](https://binance-docs.github.io/apidocs/spot/en/#query-order-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceOrder>> GetOrderAsync(string symbol, [Optional] long? orderId, [Optional] string? origClientOrderId, [Optional] long? receiveWindow, [Optional] CancellationToken ct);  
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

[https://binance-docs.github.io/apidocs/spot/en/#all-orders-user_data](https://binance-docs.github.io/apidocs/spot/en/#all-orders-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinanceOrder>>> GetOrdersAsync(string symbol, [Optional] long? orderId, [Optional] DateTime? startTime, [Optional] DateTime? endTime, [Optional] int? limit, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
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

[https://binance-docs.github.io/apidocs/spot/en/#account-trade-list-user_data](https://binance-docs.github.io/apidocs/spot/en/#account-trade-list-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinanceTrade>>> GetUserTradesAsync(string symbol, [Optional] long? orderId, [Optional] DateTime? startTime, [Optional] DateTime? endTime, [Optional] int? limit, [Optional] long? fromId, [Optional] long? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|Symbol to get trades for|
|`orderId`|Get trades for this order id|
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
<b>LiquidityPoolSwapAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#swap-trade](https://binance-docs.github.io/apidocs/spot/en/#swap-trade)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceBSwapResult>> LiquidityPoolSwapAsync(string quoteAsset, string baseAsset, decimal quoteQuantity, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`quoteAsset`|Quote asset|
|`baseAsset`|Base asset|
|`quoteQuantity`|Quote quantity|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Swap quote asset for base asset*  

</p>
</details>

***

<details>
<summary>
<b>PlaceMarginOCOOrderAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#margin-account-new-oco-trade](https://binance-docs.github.io/apidocs/spot/en/#margin-account-new-oco-trade)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceMarginOrderOcoList>> PlaceMarginOCOOrderAsync(string symbol, OrderSide side, decimal price, decimal stopPrice, decimal quantity, [Optional] decimal? stopLimitPrice, [Optional] TimeInForce? stopLimitTimeInForce, [Optional] decimal? stopIcebergQuantity, [Optional] decimal? limitIcebergQuantity, [Optional] SideEffectType? sideEffectType, [Optional] bool? isIsolated, [Optional] string? listClientOrderId, [Optional] string? limitClientOrderId, [Optional] string? stopClientOrderId, [Optional] OrderResponseType? orderResponseType, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol the order is for|
|`side`|The order side (buy/sell)|
|`price`|The price to use|
|`stopPrice`|The stop price|
|`quantity`|The quantity of the symbol|
|`stopLimitPrice`|The price for the stop limit order|
|`stopLimitTimeInForce`|Lifetime of the stop order (GoodTillCancel/ImmediateOrCancel/FillOrKill)|
|`stopIcebergQuantity`|Iceberg quantity for the stop order|
|`limitIcebergQuantity`|Iceberg quantity for the limit order|
|`sideEffectType`|Side effect type|
|`isIsolated`|Is isolated|
|`listClientOrderId`|Client id for the order list|
|`limitClientOrderId`|Client id for the limit order|
|`stopClientOrderId`|Client id for the stop order|
|`orderResponseType`|Order response type|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Places a new margin OCO(One cancels other) order*  

</p>
</details>

***

<details>
<summary>
<b>PlaceMarginOrderAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#margin-account-new-order-trade](https://binance-docs.github.io/apidocs/spot/en/#margin-account-new-order-trade)  
</summary>
<p>

```C#  
Task<WebCallResult<BinancePlacedOrder>> PlaceMarginOrderAsync(string symbol, OrderSide side, OrderType type, [Optional] decimal? quantity, [Optional] decimal? quoteQuantity, [Optional] string? newClientOrderId, [Optional] decimal? price, [Optional] TimeInForce? timeInForce, [Optional] decimal? stopPrice, [Optional] decimal? icebergQuantity, [Optional] SideEffectType? sideEffectType, [Optional] bool? isIsolated, [Optional] OrderResponseType? orderResponseType, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol the order is for|
|`side`|The order side (buy/sell)|
|`type`|The order type|
|`quantity`|The quantity of the symbol|
|`quoteQuantity`|The quantity of the quote symbol. Only valid for market orders|
|`newClientOrderId`|Unique id for order|
|`price`|The price to use|
|`timeInForce`|Lifetime of the order (GoodTillCancel/ImmediateOrCancel/FillOrKill)|
|`stopPrice`|Used for stop orders|
|`icebergQuantity`|Used for iceberg orders|
|`sideEffectType`|Side effect type for this order|
|`isIsolated`|For isolated margin or not|
|`orderResponseType`|Used for the response JSON|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Margin account new order*  

</p>
</details>

***

<details>
<summary>
<b>PlaceOcoOrderAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#new-oco-trade](https://binance-docs.github.io/apidocs/spot/en/#new-oco-trade)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceOrderOcoList>> PlaceOcoOrderAsync(string symbol, OrderSide side, decimal quantity, decimal price, decimal stopPrice, [Optional] decimal? stopLimitPrice, [Optional] string? listClientOrderId, [Optional] string? limitClientOrderId, [Optional] string? stopClientOrderId, [Optional] decimal? limitIcebergQuantity, [Optional] decimal? stopIcebergQuantity, [Optional] TimeInForce? stopLimitTimeInForce, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol the order is for|
|`side`|The order side (buy/sell)|
|`quantity`|The quantity of the symbol|
|`price`|The price to use|
|`stopPrice`|The stop price|
|`stopLimitPrice`|The price for the stop limit order|
|`listClientOrderId`|Client id for the order list|
|`limitClientOrderId`|Client id for the limit order|
|`stopClientOrderId`|Client id for the stop order|
|`limitIcebergQuantity`|Iceberg quantity for the limit order|
|`stopIcebergQuantity`|Iceberg quantity for the stop order|
|`stopLimitTimeInForce`|Lifetime of the stop order (GoodTillCancel/ImmediateOrCancel/FillOrKill)|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Places a new OCO(One cancels other) order*  

</p>
</details>

***

<details>
<summary>
<b>PlaceOrderAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#new-order-trade](https://binance-docs.github.io/apidocs/spot/en/#new-order-trade)  
</summary>
<p>

```C#  
Task<WebCallResult<BinancePlacedOrder>> PlaceOrderAsync(string symbol, OrderSide side, OrderType type, [Optional] decimal? quantity, [Optional] decimal? quoteQuantity, [Optional] string? newClientOrderId, [Optional] decimal? price, [Optional] TimeInForce? timeInForce, [Optional] decimal? stopPrice, [Optional] decimal? icebergQty, [Optional] OrderResponseType? orderResponseType, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol the order is for|
|`side`|The order side (buy/sell)|
|`type`|The order type|
|`quantity`|The quantity of the symbol|
|`quoteQuantity`|The quantity of the quote symbol. Only valid for market orders|
|`newClientOrderId`|Unique id for order|
|`price`|The price to use|
|`timeInForce`|Lifetime of the order (GoodTillCancel/ImmediateOrCancel/FillOrKill)|
|`stopPrice`|Used for stop orders|
|`icebergQty`|Used for iceberg orders|
|`orderResponseType`|Used for the response JSON|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Places a new order*  

</p>
</details>

***

<details>
<summary>
<b>PlaceTestOrderAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#test-new-order-trade](https://binance-docs.github.io/apidocs/spot/en/#test-new-order-trade)  
</summary>
<p>

```C#  
Task<WebCallResult<BinancePlacedOrder>> PlaceTestOrderAsync(string symbol, OrderSide side, OrderType type, [Optional] decimal? quantity, [Optional] decimal? quoteQuantity, [Optional] string? newClientOrderId, [Optional] decimal? price, [Optional] TimeInForce? timeInForce, [Optional] decimal? stopPrice, [Optional] decimal? icebergQty, [Optional] OrderResponseType? orderResponseType, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol the order is for|
|`side`|The order side (buy/sell)|
|`type`|The order type (limit/market)|
|`quantity`|The quantity of the symbol|
|`quoteQuantity`|The quantity of the quote symbol. Only valid for market orders|
|`newClientOrderId`|Unique id for order|
|`price`|The price to use|
|`timeInForce`|Lifetime of the order (GoodTillCancel/ImmediateOrCancel)|
|`stopPrice`|Used for stop orders|
|`icebergQty`|User for iceberg orders|
|`orderResponseType`|Used for the response JSON|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Places a new test order. Test orders are not actually being executed and just test the functionality.*  

</p>
</details>

***

<details>
<summary>
<b>RedeemLeveragedTokenAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#redeem-blvt-user_data](https://binance-docs.github.io/apidocs/spot/en/#redeem-blvt-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceBlvtRedeemResult>> RedeemLeveragedTokenAsync(string tokenName, decimal quantity, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`tokenName`|Name of the token to redeem|
|`quantity`|Quantity to redeem|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Redeem a token*  

</p>
</details>

***

<details>
<summary>
<b>RemoveFromLiquidityPoolAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#remove-liquidity-trade](https://binance-docs.github.io/apidocs/spot/en/#remove-liquidity-trade)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceBSwapOperationResult>> RemoveFromLiquidityPoolAsync(int poolId, string asset, LiquidityType type, decimal shareQuantity, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`poolId`|The pool|
|`asset`|The asset|
|`type`|Remove type|
|`shareQuantity`|Quantity to remove|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Remove liquidity from a pool*  

</p>
</details>

***

<details>
<summary>
<b>RemoveFromLiquidityPoolPreviewAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#remove-liquidity-preview-user_data](https://binance-docs.github.io/apidocs/spot/en/#remove-liquidity-preview-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceBSwapPreviewResult>> RemoveFromLiquidityPoolPreviewAsync(int poolId, string asset, decimal quantity, LiquidityType type, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`poolId`|The pool|
|`asset`|The asset|
|`quantity`|Quantity to add|
|`type`|Add type|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Calculate expected share quantity for removing liquidity in single or dual token.*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeLeveragedTokenAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#subscribe-blvt-user_data](https://binance-docs.github.io/apidocs/spot/en/#subscribe-blvt-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceBlvtSubscribeResult>> SubscribeLeveragedTokenAsync(string tokenName, decimal cost, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`tokenName`|Name of the token to subscribe to|
|`cost`|Cost of the subscription|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Subscribe to a token*  

</p>
</details>
