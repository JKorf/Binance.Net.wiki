### IBinanceClientGeneralApiFutures
`BinanceClient > GeneralApi > Futures`  
*[generated documentation]*  
*Binance futures interaction endpoints*
  

***

<details>
<summary>
<b>AdjustCrossCollateralLoanToValueAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#adjust-cross-collateral-ltv-v2-trade](https://binance-docs.github.io/apidocs/spot/en/#adjust-cross-collateral-ltv-v2-trade)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceCrossCollateralAdjustLtvResult>> AdjustCrossCollateralLoanToValueAsync(string collateralAsset, string loanAsset, decimal quantity, AdjustRateDirection direction, [Optional] long? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`collateralAsset`|The collateral asset|
|`loanAsset`|The loan asset|
|`quantity`|The quantity|
|`direction`|The direction|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Adjust cross collateral LTV*  

</p>
</details>

***

<details>
<summary>
<b>BorrowForCrossCollateralAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#borrow-for-cross-collateral-trade](https://binance-docs.github.io/apidocs/spot/en/#borrow-for-cross-collateral-trade)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceCrossCollateralBorrowResult>> BorrowForCrossCollateralAsync(string asset, string collateralAsset, [Optional] decimal? quantity, [Optional] decimal? collateralQuantity, [Optional] long? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`asset`|The asset to borrow|
|`collateralAsset`|The asset to use as collateral|
|`quantity`|The quantity to borrow|
|`collateralQuantity`|The quantity of collateral asset to use|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Borrow for cross-collateral*  

</p>
</details>

***

<details>
<summary>
<b>GetAdjustCrossCollateralLoanToValueHistoryAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#adjust-cross-collateral-ltv-history-user_data](https://binance-docs.github.io/apidocs/spot/en/#adjust-cross-collateral-ltv-history-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceQueryRecords<BinanceCrossCollateralAdjustLtvHistory>>> GetAdjustCrossCollateralLoanToValueHistoryAsync([Optional] string? collateralAsset, [Optional] string? loanAsset, [Optional] DateTime? startTime, [Optional] DateTime? endTime, [Optional] int? limit, [Optional] long? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`collateralAsset`|The collateral asset|
|`loanAsset`|The loan asset|
|`startTime`|Filter by start time|
|`endTime`|Filter by end time|
|`limit`|The page size|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Get cross collateral LTV adjustment history*  

</p>
</details>

***

<details>
<summary>
<b>GetCrossCollateralBorrowHistoryAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#cross-collateral-borrow-history-user_data](https://binance-docs.github.io/apidocs/spot/en/#cross-collateral-borrow-history-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceQueryRecords<BinanceCrossCollateralBorrowHistory>>> GetCrossCollateralBorrowHistoryAsync([Optional] string? asset, [Optional] DateTime? startTime, [Optional] DateTime? endTime, [Optional] int? limit, [Optional] long? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`asset`|The asset to get history for|
|`startTime`|Filter by start time|
|`endTime`|Filter by end time|
|`limit`|The page size|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Get cross collateral borrow history*  

</p>
</details>

***

<details>
<summary>
<b>GetCrossCollateralInformationAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#cross-collateral-information-v2-user_data](https://binance-docs.github.io/apidocs/spot/en/#cross-collateral-information-v2-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinanceCrossCollateralInformation>>> GetCrossCollateralInformationAsync([Optional] long? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Get cross-collateral info*  

</p>
</details>

***

<details>
<summary>
<b>GetCrossCollateralLiquidationHistoryAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#cross-collateral-liquidation-history-user_data](https://binance-docs.github.io/apidocs/spot/en/#cross-collateral-liquidation-history-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceQueryRecords<BinanceCrossCollateralLiquidationHistory>>> GetCrossCollateralLiquidationHistoryAsync([Optional] string? collateralAsset, [Optional] string? loanAsset, [Optional] DateTime? startTime, [Optional] DateTime? endTime, [Optional] int? limit, [Optional] long? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`collateralAsset`|The collateral asset|
|`loanAsset`|The loan asset|
|`startTime`|Filter by start time|
|`endTime`|Filter by end time|
|`limit`|The page size|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Get cross collateral liquidation history*  

</p>
</details>

***

<details>
<summary>
<b>GetCrossCollateralRepayHistoryAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#cross-collateral-repayment-history-user_data](https://binance-docs.github.io/apidocs/spot/en/#cross-collateral-repayment-history-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceQueryRecords<BinanceCrossCollateralRepayHistory>>> GetCrossCollateralRepayHistoryAsync([Optional] string? asset, [Optional] DateTime? startTime, [Optional] DateTime? endTime, [Optional] int? limit, [Optional] long? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`asset`|The asset to get history for|
|`startTime`|Filter by start time|
|`endTime`|Filter by end time|
|`limit`|The page size|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Get cross collateral borrow history*  

</p>
</details>

***

<details>
<summary>
<b>GetCrossCollateralWalletAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#cross-collateral-wallet-v2-user_data](https://binance-docs.github.io/apidocs/spot/en/#cross-collateral-wallet-v2-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceCrossCollateralWallet>> GetCrossCollateralWalletAsync([Optional] long? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Get cross-collateral wallet info*  

</p>
</details>

***

<details>
<summary>
<b>GetFuturesTransferHistoryAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#get-future-account-transaction-history-list-user_data](https://binance-docs.github.io/apidocs/spot/en/#get-future-account-transaction-history-list-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceQueryRecords<BinanceSpotFuturesTransfer>>> GetFuturesTransferHistoryAsync(string asset, DateTime startTime, [Optional] DateTime? endTime, [Optional] int? page, [Optional] int? limit, [Optional] long? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`asset`|The asset to get history for|
|`startTime`|Filter by start time|
|`endTime`|Filter by end time|
|`page`|The page to return|
|`limit`|The page size|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Get history of transfers between spot and futures account*  

</p>
</details>

***

<details>
<summary>
<b>GetMaxAmountForAdjustCrossCollateralLoanToValueAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#get-max-amount-for-adjust-cross-collateral-ltv-v2-user_data](https://binance-docs.github.io/apidocs/spot/en/#get-max-amount-for-adjust-cross-collateral-ltv-v2-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceCrossCollateralAdjustMaxAmounts>> GetMaxAmountForAdjustCrossCollateralLoanToValueAsync(string collateralAsset, string loanAsset, [Optional] long? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`collateralAsset`|The collateral asset|
|`loanAsset`|The loan asset|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Get max quantity for adjust cross-collateral LTV*  

</p>
</details>

***

<details>
<summary>
<b>GetRateAfterAdjustLoanToValueAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#calculate-rate-after-adjust-cross-collateral-ltv-v2-user_data](https://binance-docs.github.io/apidocs/spot/en/#calculate-rate-after-adjust-cross-collateral-ltv-v2-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceCrossCollateralAfterAdjust>> GetRateAfterAdjustLoanToValueAsync(string collateralAsset, string loanAsset, decimal quantity, AdjustRateDirection direction, [Optional] long? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`collateralAsset`|The collateral asset|
|`loanAsset`|The loan asset|
|`quantity`|The quantity|
|`direction`|The direction|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Calculate rate after adjust cross-collateral loan to value*  

</p>
</details>

***

<details>
<summary>
<b>RepayForCrossCollateralAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#repay-for-cross-collateral-trade](https://binance-docs.github.io/apidocs/spot/en/#repay-for-cross-collateral-trade)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceCrossCollateralRepayResult>> RepayForCrossCollateralAsync(string asset, string collateralAsset, decimal quantity, [Optional] long? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`asset`|The asset|
|`collateralAsset`|The collateral asset to repay|
|`quantity`|The quantity to repay|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Repay for cross-collateral*  

</p>
</details>

***

<details>
<summary>
<b>TransferFuturesAccountAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#new-future-account-transfer-user_data](https://binance-docs.github.io/apidocs/spot/en/#new-future-account-transfer-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceTransaction>> TransferFuturesAccountAsync(string asset, decimal quantity, FuturesTransferType transferType, [Optional] long? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`asset`|The asset to transfer|
|`quantity`|Quantity to transfer|
|`transferType`|The transfer direction|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Execute a transfer between the spot account and a futures account*  

</p>
</details>
