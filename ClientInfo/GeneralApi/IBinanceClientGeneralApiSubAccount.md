### IBinanceClientGeneralApiSubAccount
`BinanceClient > GeneralApi > SubAccount`  
*[generated documentation]*  
*Binance Spot Subaccount endpoints*
  

***

<details>
<summary>
<b>AddIpToWhitelistForApiKeyAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#add-ip-list-for-a-sub-account-api-key-for-master-account](https://binance-docs.github.io/apidocs/spot/en/#add-ip-list-for-a-sub-account-api-key-for-master-account)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceIpRestriction>> AddIpToWhitelistForApiKeyAsync(string apiKey, IEnumerable<string> ipAddresses, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`apiKey`|The api key|
|`ipAddresses`|Addresses to whitelist|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Add IP addresses to the ip whitelist for an API key*  

</p>
</details>

***

<details>
<summary>
<b>CreateVirtualSubAccountAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#create-a-virtual-sub-account-for-master-account](https://binance-docs.github.io/apidocs/spot/en/#create-a-virtual-sub-account-for-master-account)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceSubAccountEmail>> CreateVirtualSubAccountAsync(string subAccountString, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`subAccountString`|String based with which a subaccount email will be generated. Should not contain special characters|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Create a virtual sub account*  

</p>
</details>

***

<details>
<summary>
<b>EnableBlvtForSubAccountAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#enable-leverage-token-for-sub-account-for-master-account](https://binance-docs.github.io/apidocs/spot/en/#enable-leverage-token-for-sub-account-for-master-account)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceSubAccountBlvt>> EnableBlvtForSubAccountAsync(string email, bool enable, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`email`|Email of the sub account|
|`enable`|Enable or disable (only true for now)|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Enable or disable blvt*  

</p>
</details>

***

<details>
<summary>
<b>EnableFuturesForSubAccountAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#enable-futures-for-sub-account-for-master-account](https://binance-docs.github.io/apidocs/spot/en/#enable-futures-for-sub-account-for-master-account)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceSubAccountFuturesEnabled>> EnableFuturesForSubAccountAsync(string email, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`email`|The sub account email to enable futures for|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Enables futures for a sub account*  

</p>
</details>

***

<details>
<summary>
<b>EnableMarginForSubAccountAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#enable-margin-for-sub-account-for-master-account](https://binance-docs.github.io/apidocs/spot/en/#enable-margin-for-sub-account-for-master-account)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceSubAccountMarginEnabled>> EnableMarginForSubAccountAsync(string email, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`email`|The email of the account to enable margin for|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Enables margin for a sub account*  

</p>
</details>

***

<details>
<summary>
<b>GetIpWhitelistForApiKeyAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#get-ip-restriction-for-a-sub-account-api-key-for-master-account](https://binance-docs.github.io/apidocs/spot/en/#get-ip-restriction-for-a-sub-account-api-key-for-master-account)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceIpRestriction>> GetIpWhitelistForApiKeyAsync(string apiKey, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`apiKey`|The api key|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Get the current whitelisted ip addresses for an API key*  

</p>
</details>

***

<details>
<summary>
<b>GetSubAccountAssetsAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#query-sub-account-assets-for-master-account](https://binance-docs.github.io/apidocs/spot/en/#query-sub-account-assets-for-master-account)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinanceBalance>>> GetSubAccountAssetsAsync(string email, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`email`|For which account to get the assets|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Gets list of balances for a sub account*  

</p>
</details>

***

<details>
<summary>
<b>GetSubAccountBtcValuesAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#query-sub-account-spot-assets-summary-for-master-account](https://binance-docs.github.io/apidocs/spot/en/#query-sub-account-spot-assets-summary-for-master-account)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceSubAccountSpotAssetsSummary>> GetSubAccountBtcValuesAsync([Optional] string? email, [Optional] int? page, [Optional] int? limit, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`email`|Email of the sub account|
|`page`|The page|
|`limit`|The page size|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Get BTC valued asset summary of subaccounts.*  

</p>
</details>

***

<details>
<summary>
<b>GetSubAccountDepositAddressAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#get-sub-account-deposit-address-for-master-account](https://binance-docs.github.io/apidocs/spot/en/#get-sub-account-deposit-address-for-master-account)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceSubAccountDepositAddress>> GetSubAccountDepositAddressAsync(string email, string asset, [Optional] string? network, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`email`|The email of the account to deposit to|
|`asset`|The asset of the deposit|
|`network`|The coin network|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Gets the deposit address for an asset to a sub account*  

</p>
</details>

***

<details>
<summary>
<b>GetSubAccountDepositHistoryAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#get-sub-account-deposit-history-for-master-account](https://binance-docs.github.io/apidocs/spot/en/#get-sub-account-deposit-history-for-master-account)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinanceSubAccountDeposit>>> GetSubAccountDepositHistoryAsync(string email, [Optional] string? asset, [Optional] DateTime? startTime, [Optional] DateTime? endTime, [Optional] int? limit, [Optional] int? offset, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`email`|The email of the account to get history for|
|`asset`|Filter for an asset|
|`startTime`|Only return deposits placed later this|
|`endTime`|Only return deposits placed before this|
|`limit`|Max number of results|
|`offset`|Offset results by this|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Gets the deposit history for a sub account*  

</p>
</details>

***

<details>
<summary>
<b>GetSubAccountFuturesDetailsAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#get-detail-on-sub-account-39-s-futures-account-for-master-account](https://binance-docs.github.io/apidocs/spot/en/#get-detail-on-sub-account-39-s-futures-account-for-master-account)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceSubAccountFuturesDetails>> GetSubAccountFuturesDetailsAsync(string email, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`email`|The email of the account to get future details for|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Gets futures details for a sub account*  

</p>
</details>

***

<details>
<summary>
<b>GetSubAccountMarginDetailsAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#get-detail-on-sub-account-39-s-margin-account-for-master-account](https://binance-docs.github.io/apidocs/spot/en/#get-detail-on-sub-account-39-s-margin-account-for-master-account)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceSubAccountMarginDetails>> GetSubAccountMarginDetailsAsync(string email, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`email`|The email of the account to get margin details for|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Gets margin details for a sub account*  

</p>
</details>

***

<details>
<summary>
<b>GetSubAccountsAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#query-sub-account-list-for-master-account](https://binance-docs.github.io/apidocs/spot/en/#query-sub-account-list-for-master-account)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinanceSubAccount>>> GetSubAccountsAsync([Optional] string? email, [Optional] int? page, [Optional] int? limit, [Optional] int? receiveWindow, [Optional] bool? isFreeze, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`email`|Filter the list by email|
|`page`|The page of the results|
|`limit`|The max amount of results to return|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`isFreeze`|Is freezed|
|`ct`|Cancellation token|

*Gets a list of sub accounts associated with this master account*  

</p>
</details>

***

<details>
<summary>
<b>GetSubAccountsFuturesPositionRiskAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#get-futures-position-risk-of-sub-account-for-master-account](https://binance-docs.github.io/apidocs/spot/en/#get-futures-position-risk-of-sub-account-for-master-account)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinanceSubAccountFuturesPositionRisk>>> GetSubAccountsFuturesPositionRiskAsync(string email, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`email`|Email of the sub account|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Gets futures position risk for a sub account*  

</p>
</details>

***

<details>
<summary>
<b>GetSubAccountsFuturesSummaryAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#get-summary-of-sub-account-39-s-futures-account-for-master-account](https://binance-docs.github.io/apidocs/spot/en/#get-summary-of-sub-account-39-s-futures-account-for-master-account)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceSubAccountsFuturesSummary>> GetSubAccountsFuturesSummaryAsync([Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Gets futures summary for sub accounts*  

</p>
</details>

***

<details>
<summary>
<b>GetSubAccountsMarginSummaryAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#get-summary-of-sub-account-39-s-margin-account-for-master-account](https://binance-docs.github.io/apidocs/spot/en/#get-summary-of-sub-account-39-s-margin-account-for-master-account)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceSubAccountsMarginSummary>> GetSubAccountsMarginSummaryAsync([Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Gets margin summary for sub accounts*  

</p>
</details>

***

<details>
<summary>
<b>GetSubAccountStatusAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#get-sub-account-39-s-status-on-margin-futures-for-master-account](https://binance-docs.github.io/apidocs/spot/en/#get-sub-account-39-s-status-on-margin-futures-for-master-account)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinanceSubAccountStatus>>> GetSubAccountStatusAsync([Optional] string? email, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`email`|Filter the list by email|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Get Sub-account's Status on Margin/Futures(For Master Account)*  

</p>
</details>

***

<details>
<summary>
<b>GetSubAccountTransferHistoryForMasterAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#query-sub-account-spot-asset-transfer-history-for-master-account](https://binance-docs.github.io/apidocs/spot/en/#query-sub-account-spot-asset-transfer-history-for-master-account)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinanceSubAccountTransfer>>> GetSubAccountTransferHistoryForMasterAsync([Optional] string? fromEmail, [Optional] string? toEmail, [Optional] DateTime? startTime, [Optional] DateTime? endTime, [Optional] int? page, [Optional] int? limit, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`fromEmail`|Filter the history by from email|
|`toEmail`|Filter the history by to email|
|`startTime`|Filter the history by startTime|
|`endTime`|Filter the history by endTime|
|`page`|The page of the results|
|`limit`|The max amount of results to return|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Gets the transfer history of a sub account (from the master account)*  

</p>
</details>

***

<details>
<summary>
<b>GetSubAccountTransferHistoryForSubAccountAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#sub-account-transfer-history-for-sub-account](https://binance-docs.github.io/apidocs/spot/en/#sub-account-transfer-history-for-sub-account)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinanceSubAccountTransferSubAccount>>> GetSubAccountTransferHistoryForSubAccountAsync([Optional] string? asset, [Optional] SubAccountTransferSubAccountType? type, [Optional] DateTime? startTime, [Optional] DateTime? endTime, [Optional] int? limit, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`asset`|The asset|
|`type`|Filter by type of transfer|
|`startTime`|Only return transfers later than this|
|`endTime`|Only return transfers before this|
|`limit`|Max number of results|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Gets the transfer history of a sub account (from the sub account)*  

</p>
</details>

***

<details>
<summary>
<b>GetUniversalTransferHistoryAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#query-universal-transfer-history-for-master-account](https://binance-docs.github.io/apidocs/spot/en/#query-universal-transfer-history-for-master-account)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinanceSubAccountUniversalTransferTransaction>>> GetUniversalTransferHistoryAsync([Optional] string? fromEmail, [Optional] string? toEmail, [Optional] DateTime? startTime, [Optional] DateTime? endTime, [Optional] int? page, [Optional] int? limit, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`fromEmail`|Filter the list by from email (fromEmail and toEmail cannot be present at same time)|
|`toEmail`|Filter the list by to email (fromEmail and toEmail cannot be present at same time)|
|`startTime`|Filter by start time|
|`endTime`|Filter by end time|
|`page`|The page of the results|
|`limit`|The max amount of results to return (Default 500, max 500)|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Gets a list of universal transfers*  

</p>
</details>

***

<details>
<summary>
<b>RemoveIpFromWhitelistForApiKeyAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#delete-ip-list-for-a-sub-account-api-key-for-master-account](https://binance-docs.github.io/apidocs/spot/en/#delete-ip-list-for-a-sub-account-api-key-for-master-account)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceIpRestriction>> RemoveIpFromWhitelistForApiKeyAsync(string apiKey, IEnumerable<string> ipAddresses, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`apiKey`|The api key|
|`ipAddresses`|Addresses to remove from whitelist|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Remove IP addresses from the ip whitelist for an API key*  

</p>
</details>

***

<details>
<summary>
<b>ToggleIpRestrictionForApiKeyAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#enable-or-disable-ip-restriction-for-a-sub-account-api-key-for-master-account](https://binance-docs.github.io/apidocs/spot/en/#enable-or-disable-ip-restriction-for-a-sub-account-api-key-for-master-account)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceIpRestriction>> ToggleIpRestrictionForApiKeyAsync(string apiKey, bool enable, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`apiKey`|The api key|
|`enable`|Enable or disable|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Toggle IP restriction for an API key*  

</p>
</details>

***

<details>
<summary>
<b>TransferSubAccountAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#sub-account-futures-asset-transfer-for-master-account](https://binance-docs.github.io/apidocs/spot/en/#sub-account-futures-asset-transfer-for-master-account)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceTransaction>> TransferSubAccountAsync(TransferAccountType fromAccountType, TransferAccountType toAccountType, string asset, decimal quantity, [Optional] string? fromEmail, [Optional] string? toEmail, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`fromAccountType`|Account type to transfer from|
|`toAccountType`|Account type to transfer to|
|`asset`|The asset to transfer|
|`quantity`|The quantity to transfer|
|`fromEmail`|From which account to transfer|
|`toEmail`|To which account to transfer|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Transfers an asset form/to a sub account. If fromEmail or toEmail is not send it is interpreted as from/to the master account. Transfer between futures accounts is not supported*  

</p>
</details>

***

<details>
<summary>
<b>TransferSubAccountFuturesAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#futures-transfer-for-sub-account-for-master-account](https://binance-docs.github.io/apidocs/spot/en/#futures-transfer-for-sub-account-for-master-account)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceSubAccountTransaction>> TransferSubAccountFuturesAsync(string email, string asset, decimal quantity, SubAccountFuturesTransferType type, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`email`|Email of the sub account|
|`asset`|The asset to transfer|
|`quantity`|The quantity to transfer|
|`type`|The type of the transfer|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Transfers from or to a futures sub account*  

</p>
</details>

***

<details>
<summary>
<b>TransferSubAccountMarginAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#margin-transfer-for-sub-account-for-master-account](https://binance-docs.github.io/apidocs/spot/en/#margin-transfer-for-sub-account-for-master-account)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceSubAccountTransaction>> TransferSubAccountMarginAsync(string email, string asset, decimal quantity, SubAccountMarginTransferType type, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`email`|Email of the sub account|
|`asset`|The asset to transfer|
|`quantity`|The quantity to transfer|
|`type`|The type of the transfer|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Transfers from or to a margin sub account*  

</p>
</details>

***

<details>
<summary>
<b>TransferSubAccountToMasterAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#transfer-to-master-for-sub-account](https://binance-docs.github.io/apidocs/spot/en/#transfer-to-master-for-sub-account)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceSubAccountTransaction>> TransferSubAccountToMasterAsync(string asset, decimal quantity, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`asset`|The asset to transfer|
|`quantity`|The quantity to transfer|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Transfers to master account*  

</p>
</details>

***

<details>
<summary>
<b>TransferSubAccountToSubAccountAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#transfer-to-sub-account-of-same-master-for-sub-account](https://binance-docs.github.io/apidocs/spot/en/#transfer-to-sub-account-of-same-master-for-sub-account)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceSubAccountTransaction>> TransferSubAccountToSubAccountAsync(string email, string asset, decimal quantity, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`email`|Email of the sub account|
|`asset`|The asset to transfer|
|`quantity`|The quantity to transfer|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Transfers to another sub account of the same master*  

</p>
</details>
