### IBinanceClientGeneralApiLending
`BinanceClient > GeneralApi > Lending`  
*[generated documentation]*  
*Binance Spot Lending/Savings endpoints*
  

***

<details>
<summary>
<b>ChangeToDailyPositionAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#change-fixed-activity-position-to-daily-position-user_data](https://binance-docs.github.io/apidocs/spot/en/#change-fixed-activity-position-to-daily-position-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceLendingChangeToDailyResult>> ChangeToDailyPositionAsync(string projectId, int lot, [Optional] long? positionId, [Optional] long? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`projectId`|Id of the project|
|`lot`|The lot|
|`positionId`|For fixed position|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Changed fixed/activity position to daily position*  

</p>
</details>

***

<details>
<summary>
<b>GetCryptoLoansIncomeHistoryAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#get-crypto-loans-income-history-user_data](https://binance-docs.github.io/apidocs/spot/en/#get-crypto-loans-income-history-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinanceCryptoLoanIncome>>> GetCryptoLoansIncomeHistoryAsync(string asset, [Optional] LoanIncomeType? type, [Optional] DateTime? startTime, [Optional] DateTime? endTime, [Optional] int? limit, [Optional] long? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`asset`|The asset|
|`type`|Filter by type of incoming|
|`startTime`|Filter by startTime from|
|`endTime`|Filter by endTime from|
|`limit`|Limit of the amount of results|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Get income history from crypto loans*  

</p>
</details>

***

<details>
<summary>
<b>GetCustomizedFixedProjectPositionsAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#get-fixed-activity-project-position-user_data](https://binance-docs.github.io/apidocs/spot/en/#get-fixed-activity-project-position-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinanceCustomizedFixedProjectPosition>>> GetCustomizedFixedProjectPositionsAsync(string asset, [Optional] string? projectId, [Optional] ProjectStatus? status, [Optional] long? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`asset`|Asset|
|`projectId`|The project id|
|`status`|Filter by status|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Get customized fixed project position*  

</p>
</details>

***

<details>
<summary>
<b>GetFixedAndCustomizedFixedProjectListAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#get-fixed-and-activity-project-list-user_data](https://binance-docs.github.io/apidocs/spot/en/#get-fixed-and-activity-project-list-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinanceProject>>> GetFixedAndCustomizedFixedProjectListAsync(ProjectType type, [Optional] string? asset, [Optional] ProductStatus? status, [Optional] bool? sortAscending, [Optional] string? sortBy, [Optional] int? currentPage, [Optional] int? size, [Optional] long? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`type`|Type of project|
|`asset`|Asset|
|`status`|Filter by status|
|`sortAscending`|If should sort ascending|
|`sortBy`|Sort by. Valid values: "START_TIME", "LOT_SIZE", "INTEREST_RATE", "DURATION"; default "START_TIME"|
|`currentPage`|Result page|
|`size`|Page size|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Get fixed and customized fixed project list*  

</p>
</details>

***

<details>
<summary>
<b>GetFlexibleProductListAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#get-flexible-product-list-user_data](https://binance-docs.github.io/apidocs/spot/en/#get-flexible-product-list-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinanceSavingsProduct>>> GetFlexibleProductListAsync([Optional] ProductStatus? status, [Optional] bool? featured, [Optional] int? page, [Optional] int? pageSize, [Optional] long? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`status`|Filter by status|
|`featured`|Filter by featured|
|`page`|Page to retrieve|
|`pageSize`|Page size to return|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Get product list*  

</p>
</details>

***

<details>
<summary>
<b>GetFlexibleProductPositionAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#get-flexible-product-position-user_data](https://binance-docs.github.io/apidocs/spot/en/#get-flexible-product-position-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinanceFlexibleProductPosition>>> GetFlexibleProductPositionAsync(string asset, [Optional] long? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`asset`|Asset|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Get flexible product position*  

</p>
</details>

***

<details>
<summary>
<b>GetLeftDailyPurchaseQuotaOfFlexableProductAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#get-left-daily-purchase-quota-of-flexible-product-user_data](https://binance-docs.github.io/apidocs/spot/en/#get-left-daily-purchase-quota-of-flexible-product-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<BinancePurchaseQuotaLeft>> GetLeftDailyPurchaseQuotaOfFlexableProductAsync(string productId, [Optional] long? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`productId`|Id of the product|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Get the purchase quota left for a product*  

</p>
</details>

***

<details>
<summary>
<b>GetLeftDailyRedemptionQuotaOfFlexibleProductAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#get-left-daily-redemption-quota-of-flexible-product-user_data](https://binance-docs.github.io/apidocs/spot/en/#get-left-daily-redemption-quota-of-flexible-product-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceRedemptionQuotaLeft>> GetLeftDailyRedemptionQuotaOfFlexibleProductAsync(string productId, RedeemType type, [Optional] long? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`productId`|Id of the product|
|`type`|Type|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Get the redemption quota left for a product*  

</p>
</details>

***

<details>
<summary>
<b>GetLendingAccountAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#lending-account-user_data](https://binance-docs.github.io/apidocs/spot/en/#lending-account-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceLendingAccount>> GetLendingAccountAsync([Optional] long? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Get lending account info*  

</p>
</details>

***

<details>
<summary>
<b>GetLendingInterestHistoryAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#get-interest-history-user_data-2](https://binance-docs.github.io/apidocs/spot/en/#get-interest-history-user_data-2)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinanceLendingInterestHistory>>> GetLendingInterestHistoryAsync(LendingType lendingType, [Optional] string? asset, [Optional] DateTime? startTime, [Optional] DateTime? endTime, int? page, int? limit, [Optional] long? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`lendingType`|Lending type|
|`asset`|Asset|
|`startTime`|Filter by startTime from|
|`endTime`|Filter by endTime from|
|`page`|Results page|
|`limit`|Limit of the amount of results|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Get interest history*  

</p>
</details>

***

<details>
<summary>
<b>GetPurchaseRecordsAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#get-purchase-record-user_data](https://binance-docs.github.io/apidocs/spot/en/#get-purchase-record-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinancePurchaseRecord>>> GetPurchaseRecordsAsync(LendingType lendingType, [Optional] string? asset, [Optional] DateTime? startTime, [Optional] DateTime? endTime, int? page, int? limit, [Optional] long? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`lendingType`|Lending type|
|`asset`|Asset|
|`startTime`|Filter by startTime from|
|`endTime`|Filter by endTime from|
|`page`|Results page|
|`limit`|Limit of the amount of results|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Get purchase records*  

</p>
</details>

***

<details>
<summary>
<b>GetRedemptionRecordsAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#get-redemption-record-user_data](https://binance-docs.github.io/apidocs/spot/en/#get-redemption-record-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinanceRedemptionRecord>>> GetRedemptionRecordsAsync(LendingType lendingType, [Optional] string? asset, [Optional] DateTime? startTime, [Optional] DateTime? endTime, int? page, int? limit, [Optional] long? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`lendingType`|Lending type|
|`asset`|Asset|
|`startTime`|Filter by startTime from|
|`endTime`|Filter by endTime from|
|`page`|Results page|
|`limit`|Limit of the amount of results|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Get redemption records*  

</p>
</details>

***

<details>
<summary>
<b>PurchaseCustomizedFixedProjectAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#purchase-fixed-activity-project-user_data](https://binance-docs.github.io/apidocs/spot/en/#purchase-fixed-activity-project-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceLendingPurchaseResult>> PurchaseCustomizedFixedProjectAsync(string projectId, int lot, [Optional] long? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`projectId`|Id of the project|
|`lot`|The lot|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Purchase customized fixed project*  

</p>
</details>

***

<details>
<summary>
<b>PurchaseFlexibleProductAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#purchase-flexible-product-user_data](https://binance-docs.github.io/apidocs/spot/en/#purchase-flexible-product-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceLendingPurchaseResult>> PurchaseFlexibleProductAsync(string productId, decimal quantity, [Optional] long? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`productId`|Id of the product|
|`quantity`|The quantity to purchase|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Purchase flexible product*  

</p>
</details>

***

<details>
<summary>
<b>RedeemFlexibleProductAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#redeem-flexible-product-user_data](https://binance-docs.github.io/apidocs/spot/en/#redeem-flexible-product-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<object>> RedeemFlexibleProductAsync(string productId, decimal quantity, RedeemType type, [Optional] long? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`productId`|Id of the product|
|`quantity`|The quantity to redeem|
|`type`|Redeem type|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Redeem flexible product*  

</p>
</details>
