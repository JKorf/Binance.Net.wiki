### IBinanceClientSpotApiAccount
`BinanceClient > SpotApi > Account`  
*[generated documentation]*  
*Binance Spot account endpoints. Account endpoints include balance info, withdraw/deposit info and requesting and account settings*
  

***

<details>
<summary>
<b>CloseIsolatedMarginUserStreamAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#listen-key-isolated-margin](https://binance-docs.github.io/apidocs/spot/en/#listen-key-isolated-margin)  
</summary>
<p>

```C#  
Task<WebCallResult<object>> CloseIsolatedMarginUserStreamAsync(string symbol, string listenKey, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The isolated symbol|
|`listenKey`|The listen key to keep alive|
|`ct`|Cancellation token|

*Close the user stream for margin account*  

</p>
</details>

***

<details>
<summary>
<b>CrossMarginTransferAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#margin-account-trade](https://binance-docs.github.io/apidocs/spot/en/#margin-account-trade)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceTransaction>> CrossMarginTransferAsync(string asset, decimal quantity, TransferDirectionType type, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`asset`|The asset being transferred, e.g., BTC|
|`quantity`|The quantity to be transferred|
|`type`|TransferDirection (MainToMargin/MarginToMain)|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Execute transfer between spot account and margin account.*  

</p>
</details>

***

<details>
<summary>
<b>DisableFastWithdrawSwitchAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#disable-fast-withdraw-switch-user_data](https://binance-docs.github.io/apidocs/spot/en/#disable-fast-withdraw-switch-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<object>> DisableFastWithdrawSwitchAsync([Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*This request will disable fastwithdraw switch under your account.*  
*You need to enable "trade" option for the api key which requests this endpoint.*  

</p>
</details>

***

<details>
<summary>
<b>DisableIsolatedMarginAccountAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#disable-isolated-margin-account-trade](https://binance-docs.github.io/apidocs/spot/en/#disable-isolated-margin-account-trade)  
</summary>
<p>

```C#  
Task<WebCallResult<CreateIsolatedMarginAccountResult>> DisableIsolatedMarginAccountAsync(string symbol, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|Symbol to enable isoldated margin account for|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Disabled an isolated margin account info*  

</p>
</details>

***

<details>
<summary>
<b>DustTransferAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#dust-transfer-user_data](https://binance-docs.github.io/apidocs/spot/en/#dust-transfer-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceDustTransferResult>> DustTransferAsync(IEnumerable<string> assets, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`assets`|The assets to convert to BNB|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Converts dust (small amounts of) assets to BNB*  

</p>
</details>

***

<details>
<summary>
<b>EnableFastWithdrawSwitchAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#enable-fast-withdraw-switch-user_data](https://binance-docs.github.io/apidocs/spot/en/#enable-fast-withdraw-switch-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<object>> EnableFastWithdrawSwitchAsync([Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*This request will enable fastwithdraw switch under your account.*  
*You need to enable "trade" option for the api key which requests this endpoint.*  
**  
*When Fast Withdraw Switch is on, transferring funds to a Binance account will be done instantly.*  
*There is no on-chain transaction, no transaction ID and no withdrawal fee.*  

</p>
</details>

***

<details>
<summary>
<b>EnableIsolatedMarginAccountAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#enable-isolated-margin-account-trade](https://binance-docs.github.io/apidocs/spot/en/#enable-isolated-margin-account-trade)  
</summary>
<p>

```C#  
Task<WebCallResult<CreateIsolatedMarginAccountResult>> EnableIsolatedMarginAccountAsync(string symbol, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|Symbol to enable isoldated margin account for|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Enable an isolated margin account*  

</p>
</details>

***

<details>
<summary>
<b>GetAccountInfoAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#account-information-user_data](https://binance-docs.github.io/apidocs/spot/en/#account-information-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceAccountInfo>> GetAccountInfoAsync([Optional] long? receiveWindow, [Optional] CancellationToken ct);  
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
<b>GetAccountStatusAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#account-status-user_data](https://binance-docs.github.io/apidocs/spot/en/#account-status-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceAccountStatus>> GetAccountStatusAsync([Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Gets the status of the account associated with the api key/secret*  

</p>
</details>

***

<details>
<summary>
<b>GetAPIKeyPermissionsAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#get-api-key-permission-user_data](https://binance-docs.github.io/apidocs/spot/en/#get-api-key-permission-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceAPIKeyPermissions>> GetAPIKeyPermissionsAsync([Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Get permission info for the current API key*  

</p>
</details>

***

<details>
<summary>
<b>GetAssetDividendRecordsAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#asset-dividend-record-user_data](https://binance-docs.github.io/apidocs/spot/en/#asset-dividend-record-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceQueryRecords<BinanceDividendRecord>>> GetAssetDividendRecordsAsync([Optional] string? asset, [Optional] DateTime? startTime, [Optional] DateTime? endTime, [Optional] int? limit, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`asset`|Filter by asset|
|`startTime`|Filter by start time from|
|`endTime`|Filter by end time till|
|`limit`|Page size|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Get asset dividend records*  

</p>
</details>

***

<details>
<summary>
<b>GetBnbBurnStatusAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#get-bnb-burn-status-user_data](https://binance-docs.github.io/apidocs/spot/en/#get-bnb-burn-status-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceBnbBurnStatus>> GetBnbBurnStatusAsync([Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Gets the status of the BNB burn switch for spot trading and margin interest*  

</p>
</details>

***

<details>
<summary>
<b>GetCrossMarginTransferHistoryAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#margin-account-cancel-all-open-orders-on-a-symbol-trade](https://binance-docs.github.io/apidocs/spot/en/#margin-account-cancel-all-open-orders-on-a-symbol-trade)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceQueryRecords<BinanceTransferHistory>>> GetCrossMarginTransferHistoryAsync(TransferDirection direction, [Optional] int? page, [Optional] DateTime? startTime, [Optional] DateTime? endTime, [Optional] int? limit, [Optional] long? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`direction`|The direction of the the transfers to retrieve|
|`page`|Results page|
|`startTime`|Filter by startTime from|
|`endTime`|Filter by endTime from|
|`limit`|Limit of the amount of results|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Get history of transfers*  

</p>
</details>

***

<details>
<summary>
<b>GetDailyFutureAccountSnapshotAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#daily-account-snapshot-user_data](https://binance-docs.github.io/apidocs/spot/en/#daily-account-snapshot-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinanceFuturesAccountSnapshot>>> GetDailyFutureAccountSnapshotAsync([Optional] DateTime? startTime, [Optional] DateTime? endTime, [Optional] int? limit, [Optional] long? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`startTime`|The start time|
|`endTime`|The end time|
|`limit`|The amount of days to retrieve|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Get a daily account snapshot (assets and positions)*  

</p>
</details>

***

<details>
<summary>
<b>GetDailyMarginAccountSnapshotAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#daily-account-snapshot-user_data](https://binance-docs.github.io/apidocs/spot/en/#daily-account-snapshot-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinanceMarginAccountSnapshot>>> GetDailyMarginAccountSnapshotAsync([Optional] DateTime? startTime, [Optional] DateTime? endTime, [Optional] int? limit, [Optional] long? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`startTime`|The start time|
|`endTime`|The end time|
|`limit`|The amount of days to retrieve|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Get a daily account snapshot (assets)*  

</p>
</details>

***

<details>
<summary>
<b>GetDailySpotAccountSnapshotAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#daily-account-snapshot-user_data](https://binance-docs.github.io/apidocs/spot/en/#daily-account-snapshot-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinanceSpotAccountSnapshot>>> GetDailySpotAccountSnapshotAsync([Optional] DateTime? startTime, [Optional] DateTime? endTime, [Optional] int? limit, [Optional] long? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`startTime`|The start time|
|`endTime`|The end time|
|`limit`|The amount of days to retrieve|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Get a daily account snapshot (balances)*  

</p>
</details>

***

<details>
<summary>
<b>GetDepositAddressAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#deposit-address-supporting-network-user_data](https://binance-docs.github.io/apidocs/spot/en/#deposit-address-supporting-network-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceDepositAddress>> GetDepositAddressAsync(string asset, [Optional] string? network, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`asset`|Asset to get address for|
|`network`|Network|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Gets the deposit address for an asset*  

</p>
</details>

***

<details>
<summary>
<b>GetDepositHistoryAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#deposit-history-supporting-network-user_data](https://binance-docs.github.io/apidocs/spot/en/#deposit-history-supporting-network-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinanceDeposit>>> GetDepositHistoryAsync([Optional] string? asset, [Optional] DepositStatus? status, [Optional] DateTime? startTime, [Optional] DateTime? endTime, [Optional] int? offset, [Optional] int? limit, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`asset`|Filter by asset|
|`status`|Filter by status|
|`startTime`|Filter start time from|
|`endTime`|Filter end time till|
|`offset`|Offset the results|
|`limit`|Amount of results|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Gets the deposit history*  

</p>
</details>

***

<details>
<summary>
<b>GetDustLogAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#dustlog-user_data](https://binance-docs.github.io/apidocs/spot/en/#dustlog-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceDustLogList>> GetDustLogAsync([Optional] DateTime? startTime, [Optional] DateTime? endTime, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`startTime`|The start time|
|`endTime`|The end time|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Gets the history of dust conversions*  

</p>
</details>

***

<details>
<summary>
<b>GetEnabledIsolatedMarginAccountLimitAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#query-enabled-isolated-margin-account-limit-user_data](https://binance-docs.github.io/apidocs/spot/en/#query-enabled-isolated-margin-account-limit-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<IsolatedMarginAccountLimit>> GetEnabledIsolatedMarginAccountLimitAsync([Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Get max number of enabled isolated margin accounts*  

</p>
</details>

***

<details>
<summary>
<b>GetFiatDepositWithdrawHistoryAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#fiat-endpoints](https://binance-docs.github.io/apidocs/spot/en/#fiat-endpoints)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinanceFiatWithdrawDeposit>>> GetFiatDepositWithdrawHistoryAsync(TransactionType side, [Optional] DateTime? startTime, [Optional] DateTime? endTime, [Optional] int? page, [Optional] int? limit, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`side`|Filter by side|
|`startTime`|Filter by start time|
|`endTime`|Filter by end time|
|`page`|Return a specific page|
|`limit`|The page size|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Get Fiat deposit/withdrawal history*  

</p>
</details>

***

<details>
<summary>
<b>GetFiatPaymentHistoryAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#get-fiat-payments-history-user_data](https://binance-docs.github.io/apidocs/spot/en/#get-fiat-payments-history-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinanceFiatPayment>>> GetFiatPaymentHistoryAsync(OrderSide side, [Optional] DateTime? startTime, [Optional] DateTime? endTime, [Optional] int? page, [Optional] int? limit, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`side`|Filter by side|
|`startTime`|Filter by start time|
|`endTime`|Filter by end time|
|`page`|Return a specific page|
|`limit`|The page size|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Get Fiat payment history*  

</p>
</details>

***

<details>
<summary>
<b>GetFundingWalletAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#funding-wallet-user_data](https://binance-docs.github.io/apidocs/spot/en/#funding-wallet-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinanceFundingAsset>>> GetFundingWalletAsync([Optional] string? asset, [Optional] bool? needBtcValuation, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`asset`|Filter by asset|
|`needBtcValuation`|Return BTC valuation|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Get funding wallet assets*  

</p>
</details>

***

<details>
<summary>
<b>GetIsolatedMarginAccountAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#query-isolated-margin-account-info-user_data](https://binance-docs.github.io/apidocs/spot/en/#query-isolated-margin-account-info-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceIsolatedMarginAccount>> GetIsolatedMarginAccountAsync([Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Isolated margin account info*  

</p>
</details>

***

<details>
<summary>
<b>GetIsolatedMarginAccountTransferHistoryAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#get-isolated-margin-transfer-history-user_data](https://binance-docs.github.io/apidocs/spot/en/#get-isolated-margin-transfer-history-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceQueryRecords<BinanceIsolatedMarginTransfer>>> GetIsolatedMarginAccountTransferHistoryAsync(string symbol, [Optional] string? asset, [Optional] IsolatedMarginTransferDirection? from, [Optional] IsolatedMarginTransferDirection? to, [Optional] DateTime? startTime, [Optional] DateTime? endTime, int? current, int? limit, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol|
|`asset`|Filter by asset|
|`from`|Filter by direction|
|`to`|Filter by direction|
|`startTime`|Filter by start time|
|`endTime`|Filter by end time|
|`current`|Current page|
|`limit`|Page size|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Get history of transfer to and from the isolated margin account*  

</p>
</details>

***

<details>
<summary>
<b>GetMarginAccountInfoAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#query-cross-margin-account-details-user_data](https://binance-docs.github.io/apidocs/spot/en/#query-cross-margin-account-details-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceMarginAccount>> GetMarginAccountInfoAsync([Optional] long? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Query margin account details*  

</p>
</details>

***

<details>
<summary>
<b>GetMarginForcedLiquidationHistoryAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#get-force-liquidation-record-user_data](https://binance-docs.github.io/apidocs/spot/en/#get-force-liquidation-record-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceQueryRecords<BinanceForcedLiquidation>>> GetMarginForcedLiquidationHistoryAsync([Optional] int? page, [Optional] DateTime? startTime, [Optional] DateTime? endTime, [Optional] int? limit, [Optional] string? isolatedSymbol, [Optional] long? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`page`|Results page|
|`startTime`|Filter by startTime from|
|`endTime`|Filter by endTime from|
|`limit`|Limit of the amount of results|
|`isolatedSymbol`|Filter by isolated symbol|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Get history of forced liquidations*  

</p>
</details>

***

<details>
<summary>
<b>GetMarginInterestHistoryAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#get-interest-history-user_data](https://binance-docs.github.io/apidocs/spot/en/#get-interest-history-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceQueryRecords<BinanceInterestHistory>>> GetMarginInterestHistoryAsync([Optional] string? asset, [Optional] int? page, [Optional] DateTime? startTime, [Optional] DateTime? endTime, [Optional] int? limit, [Optional] string? isolatedSymbol, [Optional] bool? archived, [Optional] long? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`asset`|Filter by asset|
|`page`|Results page|
|`startTime`|Filter by startTime from|
|`endTime`|Filter by endTime from|
|`limit`|Limit of the amount of results|
|`isolatedSymbol`|Filter by isolated symbol|
|`archived`|Set to true for archived data from 6 months ago|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Get history of interest*  

</p>
</details>

***

<details>
<summary>
<b>GetMarginInterestRateHistoryAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#query-margin-interest-rate-history-user_data](https://binance-docs.github.io/apidocs/spot/en/#query-margin-interest-rate-history-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinanceInterestRateHistory>>> GetMarginInterestRateHistoryAsync(string asset, [Optional] string? vipLevel, [Optional] DateTime? startTime, [Optional] DateTime? endTime, [Optional] int? limit, [Optional] long? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`asset`|Filter by asset|
|`vipLevel`|Vip level|
|`startTime`|Filter by startTime from|
|`endTime`|Filter by endTime from|
|`limit`|Limit of the amount of results|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Get history of interest rate*  

</p>
</details>

***

<details>
<summary>
<b>GetMarginLoansAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#query-loan-record-user_data](https://binance-docs.github.io/apidocs/spot/en/#query-loan-record-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceQueryRecords<BinanceLoan>>> GetMarginLoansAsync(string asset, [Optional] long? transactionId, [Optional] DateTime? startTime, [Optional] DateTime? endTime, int? current, int? limit, [Optional] string? isolatedSymbol, [Optional] bool? archived, [Optional] long? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`asset`|The records asset|
|`transactionId`|The id of loan transaction|
|`startTime`|Time to start getting records from|
|`endTime`|Time to stop getting records to|
|`current`|Number of page records|
|`limit`|The records count size need show|
|`isolatedSymbol`|Filter by isolated symbol|
|`archived`|Set to true for archived data from 6 months ago|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Query loan records*  

</p>
</details>

***

<details>
<summary>
<b>GetMarginMaxBorrowAmountAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#query-max-borrow-user_data](https://binance-docs.github.io/apidocs/spot/en/#query-max-borrow-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceMarginAmount>> GetMarginMaxBorrowAmountAsync(string asset, [Optional] string? isolatedSymbol, [Optional] long? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`asset`|The records asset|
|`isolatedSymbol`|The isolated symbol|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Query max borrow quantity*  

</p>
</details>

***

<details>
<summary>
<b>GetMarginMaxTransferAmountAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#query-max-transfer-out-amount-user_data](https://binance-docs.github.io/apidocs/spot/en/#query-max-transfer-out-amount-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<decimal>> GetMarginMaxTransferAmountAsync(string asset, [Optional] string? isolatedSymbol, [Optional] long? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`asset`|The records asset|
|`isolatedSymbol`|The isolated symbol|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Query max transfer-out quantity*  

</p>
</details>

***

<details>
<summary>
<b>GetMarginRepaysAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#query-repay-record-user_data](https://binance-docs.github.io/apidocs/spot/en/#query-repay-record-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceQueryRecords<BinanceRepay>>> GetMarginRepaysAsync(string asset, [Optional] long? transactionId, [Optional] DateTime? startTime, [Optional] DateTime? endTime, [Optional] int? current, [Optional] int? size, [Optional] string? isolatedSymbol, [Optional] bool? archived, [Optional] long? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`asset`|The records asset|
|`transactionId`|The id of repay transaction|
|`startTime`|Time to start getting records from|
|`endTime`|Time to stop getting records to|
|`current`|Filter by number|
|`size`|The records count size need show|
|`isolatedSymbol`|Filter by isolated symbol|
|`archived`|Set to true for archived data from 6 months ago|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Query repay records*  

</p>
</details>

***

<details>
<summary>
<b>GetOrderRateLimitStatusAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#query-current-order-count-usage-trade](https://binance-docs.github.io/apidocs/spot/en/#query-current-order-count-usage-trade)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinanceOrderRateLimit>>> GetOrderRateLimitStatusAsync([Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Get the current used order rate limits*  

</p>
</details>

***

<details>
<summary>
<b>GetTradingStatusAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#account-api-trading-status-user_data](https://binance-docs.github.io/apidocs/spot/en/#account-api-trading-status-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceTradingStatus>> GetTradingStatusAsync([Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Gets the trading status for the current account*  

</p>
</details>

***

<details>
<summary>
<b>GetTransfersAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#query-user-universal-transfer-history-user_data](https://binance-docs.github.io/apidocs/spot/en/#query-user-universal-transfer-history-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceQueryRecords<BinanceTransfer>>> GetTransfersAsync(UniversalTransferType type, [Optional] DateTime? startTime, [Optional] DateTime? endTime, [Optional] int? page, [Optional] int? pageSize, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`type`|The type of transfer|
|`startTime`|Filter by startTime|
|`endTime`|Filter by endTime|
|`page`|The page|
|`pageSize`|Results per page|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Get transfer history*  

</p>
</details>

***

<details>
<summary>
<b>GetUserAssetsAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#all-coins-39-information-user_data](https://binance-docs.github.io/apidocs/spot/en/#all-coins-39-information-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinanceUserAsset>>> GetUserAssetsAsync([Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Gets information of assets for a user*  

</p>
</details>

***

<details>
<summary>
<b>GetWithdrawalHistoryAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#withdraw-history-supporting-network-user_data](https://binance-docs.github.io/apidocs/spot/en/#withdraw-history-supporting-network-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinanceWithdrawal>>> GetWithdrawalHistoryAsync([Optional] string? asset, [Optional] string? withdrawOrderId, [Optional] WithdrawalStatus? status, [Optional] DateTime? startTime, [Optional] DateTime? endTime, [Optional] int? receiveWindow, [Optional] int? limit, [Optional] int? offset, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`asset`|Filter by asset|
|`withdrawOrderId`|Filter by withdraw order id|
|`status`|Filter by status|
|`startTime`|Filter start time from|
|`endTime`|Filter end time till|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`limit`|Add limit. Default: 1000, Max: 1000|
|`offset`|Add offset|
|`ct`|Cancellation token|

*Gets the withdrawal history*  

</p>
</details>

***

<details>
<summary>
<b>IsolatedMarginAccountTransferAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#isolated-margin-account-transfer-margin](https://binance-docs.github.io/apidocs/spot/en/#isolated-margin-account-transfer-margin)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceTransaction>> IsolatedMarginAccountTransferAsync(string asset, string symbol, IsolatedMarginTransferDirection from, IsolatedMarginTransferDirection to, decimal quantity, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`asset`|The asset|
|`symbol`|Isolated symbol|
|`from`|From|
|`to`|To|
|`quantity`|Quantity to transfer|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Transfer from or to isolated margin account*  

</p>
</details>

***

<details>
<summary>
<b>KeepAliveIsolatedMarginUserStreamAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#listen-key-isolated-margin](https://binance-docs.github.io/apidocs/spot/en/#listen-key-isolated-margin)  
</summary>
<p>

```C#  
Task<WebCallResult<object>> KeepAliveIsolatedMarginUserStreamAsync(string symbol, string listenKey, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The isolated symbol|
|`listenKey`|The listen key to keep alive|
|`ct`|Cancellation token|

*Sends a keep alive for the current user stream for margin account listen key to keep the stream from closing.*  
*Stream auto closes after 60 minutes if no keep alive is send. 30 minute interval for keep alive is recommended.*  

</p>
</details>

***

<details>
<summary>
<b>KeepAliveMarginUserStreamAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#listen-key-margin](https://binance-docs.github.io/apidocs/spot/en/#listen-key-margin)  
</summary>
<p>

```C#  
Task<WebCallResult<object>> KeepAliveMarginUserStreamAsync(string listenKey, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`listenKey`|The listen key to keep alive|
|`ct`|Cancellation token|

*Sends a keep alive for the current user stream listen key to keep the stream from closing. Stream auto closes after 60 minutes if no keep alive is send. 30 minute interval for keep alive is recommended.*  

</p>
</details>

***

<details>
<summary>
<b>KeepAliveUserStreamAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#listen-key-spot](https://binance-docs.github.io/apidocs/spot/en/#listen-key-spot)  
</summary>
<p>

```C#  
Task<WebCallResult<object>> KeepAliveUserStreamAsync(string listenKey, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`listenKey`|The listen key to keep alive|
|`ct`|Cancellation token|

*Sends a keep alive for the current user stream listen key to keep the stream from closing. Stream auto closes after 60 minutes if no keep alive is send. 30 minute interval for keep alive is recommended.*  

</p>
</details>

***

<details>
<summary>
<b>MarginBorrowAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#margin-account-borrow-margin](https://binance-docs.github.io/apidocs/spot/en/#margin-account-borrow-margin)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceTransaction>> MarginBorrowAsync(string asset, decimal quantity, [Optional] bool? isIsolated, [Optional] string? symbol, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`asset`|The asset being borrow, e.g., BTC|
|`quantity`|The quantity to be borrow|
|`isIsolated`|For isolated margin or not|
|`symbol`|The isolated symbol|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Borrow. Apply for a loan.*  

</p>
</details>

***

<details>
<summary>
<b>MarginRepayAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#margin-account-repay-margin](https://binance-docs.github.io/apidocs/spot/en/#margin-account-repay-margin)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceTransaction>> MarginRepayAsync(string asset, decimal quantity, [Optional] bool? isIsolated, [Optional] string? symbol, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`asset`|The asset being repay, e.g., BTC|
|`quantity`|The quantity to be borrow|
|`isIsolated`|For isolated margin or not|
|`symbol`|The isolated symbol|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Repay loan for margin account.*  

</p>
</details>

***

<details>
<summary>
<b>SetBnbBurnStatusAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#toggle-bnb-burn-on-spot-trade-and-margin-interest-user_data](https://binance-docs.github.io/apidocs/spot/en/#toggle-bnb-burn-on-spot-trade-and-margin-interest-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceBnbBurnStatus>> SetBnbBurnStatusAsync([Optional] bool? spotTrading, [Optional] bool? marginInterest, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`spotTrading`|If BNB burning should be enabled for spot trading|
|`marginInterest`|If BNB burning should be enabled for margin interest|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Sets the status of the BNB burn switch for spot trading and margin interest*  

</p>
</details>

***

<details>
<summary>
<b>StartIsolatedMarginUserStreamAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#listen-key-isolated-margin](https://binance-docs.github.io/apidocs/spot/en/#listen-key-isolated-margin)  
</summary>
<p>

```C#  
Task<WebCallResult<string>> StartIsolatedMarginUserStreamAsync(string symbol, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The isolated symbol|
|`ct`|Cancellation token|

*Starts a user stream  for margin account by requesting a listen key.*  
*This listen key can be used in subsequent requests to  BinanceSocketClient.Spot.SubscribeToUserDataUpdates*  
*The stream will close after 60 minutes unless a keep alive is send.*  

</p>
</details>

***

<details>
<summary>
<b>StartMarginUserStreamAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#listen-key-margin](https://binance-docs.github.io/apidocs/spot/en/#listen-key-margin)  
</summary>
<p>

```C#  
Task<WebCallResult<string>> StartMarginUserStreamAsync([Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`ct`|Cancellation token|

*Starts a user stream by requesting a listen key. This listen key can be used in subsequent requests to BinanceSocketClient.Futures.SubscribeToUserDataUpdates. The stream will close after 60 minutes unless a keep alive is send.*  

</p>
</details>

***

<details>
<summary>
<b>StartUserStreamAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#listen-key-spot](https://binance-docs.github.io/apidocs/spot/en/#listen-key-spot)  
</summary>
<p>

```C#  
Task<WebCallResult<string>> StartUserStreamAsync([Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`ct`|Cancellation token|

*Starts a user stream by requesting a listen key. This listen key can be used in subsequent requests to BinanceSocketClient.Futures.SubscribeToUserDataUpdates. The stream will close after 60 minutes unless a keep alive is send.*  

</p>
</details>

***

<details>
<summary>
<b>StopMarginUserStreamAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#listen-key-margin](https://binance-docs.github.io/apidocs/spot/en/#listen-key-margin)  
</summary>
<p>

```C#  
Task<WebCallResult<object>> StopMarginUserStreamAsync(string listenKey, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`listenKey`|The listen key to keep alive|
|`ct`|Cancellation token|

*Stops the current user stream*  

</p>
</details>

***

<details>
<summary>
<b>StopUserStreamAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#listen-key-spot](https://binance-docs.github.io/apidocs/spot/en/#listen-key-spot)  
</summary>
<p>

```C#  
Task<WebCallResult<object>> StopUserStreamAsync(string listenKey, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`listenKey`|The listen key to keep alive|
|`ct`|Cancellation token|

*Stops the current user stream*  

</p>
</details>

***

<details>
<summary>
<b>TransferAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#user-universal-transfer-user_data](https://binance-docs.github.io/apidocs/spot/en/#user-universal-transfer-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceTransaction>> TransferAsync(UniversalTransferType type, string asset, decimal quantity, [Optional] string? fromSymbol, [Optional] string? toSymbol, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`type`|The type of transfer|
|`asset`|The asset to transfer|
|`quantity`|The quantity to transfer|
|`fromSymbol`|From symbol when transfering from/to isolated margin|
|`toSymbol`|To symbol when transfering from/to isolated margin|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Transfers between accounts*  

</p>
</details>

***

<details>
<summary>
<b>WithdrawAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#withdraw-user_data](https://binance-docs.github.io/apidocs/spot/en/#withdraw-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceWithdrawalPlaced>> WithdrawAsync(string asset, string address, decimal quantity, [Optional] string? withdrawOrderId, [Optional] string? network, [Optional] string? addressTag, [Optional] string? name, [Optional] bool? transactionFeeFlag, [Optional] WalletType? walletType, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`asset`|The asset to withdraw|
|`address`|The address to send the funds to|
|`quantity`|The quantity to withdraw|
|`withdrawOrderId`|Custom client order id|
|`network`|The network to use|
|`addressTag`|Secondary address identifier for assets like XRP,XMR etc.|
|`name`|Description of the address|
|`transactionFeeFlag`|When making internal transfer, true for returning the fee to the destination account; false for returning the fee back to the departure account. Default false.|
|`walletType`|The wallet type for withdraw|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Withdraw assets from Binance to an address*  

</p>
</details>
