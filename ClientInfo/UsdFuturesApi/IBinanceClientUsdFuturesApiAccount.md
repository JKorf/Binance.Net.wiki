### IBinanceClientUsdFuturesApiAccount
`BinanceClient > UsdFuturesApi > Account`  
*[generated documentation]*  
*Binance USD-M futures account endpoints. Account endpoints include balance info, withdraw/deposit info and requesting and account settings*
  

***

<details>
<summary>
<b>ChangeInitialLeverageAsync</b>  

[https://binance-docs.github.io/apidocs/futures/en/#change-initial-leverage-trade](https://binance-docs.github.io/apidocs/futures/en/#change-initial-leverage-trade)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceFuturesInitialLeverageChangeResult>> ChangeInitialLeverageAsync(string symbol, int leverage, [Optional] long? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|Symbol to change the initial leverage for|
|`leverage`|The amount of initial leverage to change to|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Requests to change the initial leverage of the given symbol*  

</p>
</details>

***

<details>
<summary>
<b>ChangeMarginTypeAsync</b>  

[https://binance-docs.github.io/apidocs/futures/en/#change-margin-type-trade](https://binance-docs.github.io/apidocs/futures/en/#change-margin-type-trade)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceFuturesChangeMarginTypeResult>> ChangeMarginTypeAsync(string symbol, FuturesMarginType marginType, [Optional] long? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|Symbol to change the position type for|
|`marginType`|The type of margin to use|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Change the margin type for an open position*  

</p>
</details>

***

<details>
<summary>
<b>GetAccountInfoAsync</b>  

[https://binance-docs.github.io/apidocs/futures/en/#account-information-v2-user_data](https://binance-docs.github.io/apidocs/futures/en/#account-information-v2-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceFuturesAccountInfo>> GetAccountInfoAsync([Optional] long? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Gets account information, including balances*  

</p>
</details>

***

<details>
<summary>
<b>GetBalancesAsync</b>  

[https://binance-docs.github.io/apidocs/futures/en/#futures-account-balance-v2-user_data](https://binance-docs.github.io/apidocs/futures/en/#futures-account-balance-v2-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinanceFuturesAccountBalance>>> GetBalancesAsync([Optional] long? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Gets account balances*  

</p>
</details>

***

<details>
<summary>
<b>GetBracketsAsync</b>  

[https://binance-docs.github.io/apidocs/futures/en/#notional-and-leverage-brackets-user_data](https://binance-docs.github.io/apidocs/futures/en/#notional-and-leverage-brackets-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinanceFuturesSymbolBracket>>> GetBracketsAsync([Optional] string? symbolOrPair, [Optional] long? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbolOrPair`|The symbol or pair to get the data for|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Gets Notional and Leverage Brackets.*  

</p>
</details>

***

<details>
<summary>
<b>GetIncomeHistoryAsync</b>  

[https://binance-docs.github.io/apidocs/futures/en/#get-income-history-user_data](https://binance-docs.github.io/apidocs/futures/en/#get-income-history-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinanceFuturesIncomeHistory>>> GetIncomeHistoryAsync([Optional] string? symbol, [Optional] string? incomeType, [Optional] DateTime? startTime, [Optional] DateTime? endTime, [Optional] int? limit, [Optional] long? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to get income history from|
|`incomeType`|The income type filter to apply to the request|
|`startTime`|Time to start getting income history from|
|`endTime`|Time to stop getting income history from|
|`limit`|Max number of results|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Gets the income history for the futures account*  

</p>
</details>

***

<details>
<summary>
<b>GetMarginChangeHistoryAsync</b>  

[https://binance-docs.github.io/apidocs/futures/en/#get-position-margin-change-history-trade](https://binance-docs.github.io/apidocs/futures/en/#get-position-margin-change-history-trade)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinanceFuturesMarginChangeHistoryResult>>> GetMarginChangeHistoryAsync(string symbol, [Optional] FuturesMarginChangeDirectionType? type, [Optional] DateTime? startTime, [Optional] DateTime? endTime, [Optional] int? limit, [Optional] long? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|Symbol to get margin history for|
|`type`|Filter the history by the direction of margin change|
|`startTime`|Margin changes newer than this date will be retrieved|
|`endTime`|Margin changes older than this date will be retrieved|
|`limit`|The max number of results|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Requests the margin change history for a specific symbol*  

</p>
</details>

***

<details>
<summary>
<b>GetMultiAssetsModeAsync</b>  

[https://binance-docs.github.io/apidocs/futures/en/#get-current-multi-assets-mode-user_data](https://binance-docs.github.io/apidocs/futures/en/#get-current-multi-assets-mode-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceFuturesMultiAssetMode>> GetMultiAssetsModeAsync([Optional] long? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Get user's Multi-Assets mode (Multi-Assets Mode or Single-Asset Mode) on Every symbol*  

</p>
</details>

***

<details>
<summary>
<b>GetPositionAdlQuantileEstimationAsync</b>  

[https://binance-docs.github.io/apidocs/futures/en/#position-adl-quantile-estimation-user_data](https://binance-docs.github.io/apidocs/futures/en/#position-adl-quantile-estimation-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinanceFuturesQuantileEstimation>>> GetPositionAdlQuantileEstimationAsync([Optional] string? symbol, [Optional] long? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|Only get for this symbol|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Get position ADL quantile estimations*  

</p>
</details>

***

<details>
<summary>
<b>GetPositionInformationAsync</b>  

[https://binance-docs.github.io/apidocs/futures/en/#position-information-v2-user_data](https://binance-docs.github.io/apidocs/futures/en/#position-information-v2-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinancePositionDetailsUsdt>>> GetPositionInformationAsync([Optional] string? symbol, [Optional] long? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|Symbol|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Gets account information*  

</p>
</details>

***

<details>
<summary>
<b>GetPositionModeAsync</b>  

[https://binance-docs.github.io/apidocs/futures/en/#get-current-position-mode-user_data](https://binance-docs.github.io/apidocs/futures/en/#get-current-position-mode-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceFuturesPositionMode>> GetPositionModeAsync([Optional] long? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Get user's position mode (Hedge Mode or One-way Mode ) on EVERY symbol*  

</p>
</details>

***

<details>
<summary>
<b>GetTradingStatusAsync</b>  

[https://binance-docs.github.io/apidocs/futures/en/#user-api-trading-quantitative-rules-indicators-user_data](https://binance-docs.github.io/apidocs/futures/en/#user-api-trading-quantitative-rules-indicators-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceFuturesTradingStatus>> GetTradingStatusAsync([Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Gets the current status of the trading rules for the account*  

</p>
</details>

***

<details>
<summary>
<b>GetUserCommissionRateAsync</b>  

[https://binance-docs.github.io/apidocs/futures/en/#user-commission-rate-user_data](https://binance-docs.github.io/apidocs/futures/en/#user-commission-rate-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceFuturesAccountUserCommissionRate>> GetUserCommissionRateAsync(string symbol, [Optional] long? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|Symbol|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Gets account commission rates*  

</p>
</details>

***

<details>
<summary>
<b>KeepAliveUserStreamAsync</b>  

[https://binance-docs.github.io/apidocs/futures/en/#keepalive-user-data-stream-user_stream](https://binance-docs.github.io/apidocs/futures/en/#keepalive-user-data-stream-user_stream)  
</summary>
<p>

```C#  
Task<WebCallResult<object>> KeepAliveUserStreamAsync(string listenKey, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`listenKey`|The listen key to keep alive|
|`ct`|Cancellation token|

*Keep alive the user stream. This should be called every 30 minutes to prevent the user stream being stopped*  

</p>
</details>

***

<details>
<summary>
<b>ModifyPositionMarginAsync</b>  

[https://binance-docs.github.io/apidocs/futures/en/#modify-isolated-position-margin-trade](https://binance-docs.github.io/apidocs/futures/en/#modify-isolated-position-margin-trade)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceFuturesPositionMarginResult>> ModifyPositionMarginAsync(string symbol, decimal amount, FuturesMarginChangeDirectionType type, [Optional] PositionSide? positionSide, [Optional] long? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|Symbol to adjust the position margin for|
|`amount`|The amount of margin to be used|
|`type`|Whether to reduce or add margin to the position|
|`positionSide`|Default BOTH for One-way Mode ; LONG or SHORT for Hedge Mode. It must be sent with Hedge Mode.|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Change the margin on an open position*  

</p>
</details>

***

<details>
<summary>
<b>ModifyPositionModeAsync</b>  

[https://binance-docs.github.io/apidocs/futures/en/#change-position-mode-trade](https://binance-docs.github.io/apidocs/futures/en/#change-position-mode-trade)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceResult>> ModifyPositionModeAsync(bool dualPositionSide, [Optional] long? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`dualPositionSide`|User position mode|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Change user's position mode (Hedge Mode or One-way Mode ) on EVERY symbol*  

</p>
</details>

***

<details>
<summary>
<b>SetMultiAssetsModeAsync</b>  

[https://binance-docs.github.io/apidocs/futures/en/#change-multi-assets-mode-trade](https://binance-docs.github.io/apidocs/futures/en/#change-multi-assets-mode-trade)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceResult>> SetMultiAssetsModeAsync(bool enabled, [Optional] long? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`enabled`|Enabled or not|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Set user's Multi-Assets mode (Multi-Assets Mode or Single-Asset Mode) on Every symbol*  

</p>
</details>

***

<details>
<summary>
<b>StartUserStreamAsync</b>  

[https://binance-docs.github.io/apidocs/futures/en/#start-user-data-stream-user_stream](https://binance-docs.github.io/apidocs/futures/en/#start-user-data-stream-user_stream)  
</summary>
<p>

```C#  
Task<WebCallResult<string>> StartUserStreamAsync([Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`ct`|Cancellation token|

*Start a user stream. The resulting listen key can be used to subscribe to the user stream using the socket client*  

</p>
</details>

***

<details>
<summary>
<b>StopUserStreamAsync</b>  

[https://binance-docs.github.io/apidocs/futures/en/#close-user-data-stream-user_stream](https://binance-docs.github.io/apidocs/futures/en/#close-user-data-stream-user_stream)  
</summary>
<p>

```C#  
Task<WebCallResult<object>> StopUserStreamAsync(string listenKey, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`listenKey`|The listen key to stop|
|`ct`|Cancellation token|

*Stop the user stream, no updates will be send anymore*  

</p>
</details>
