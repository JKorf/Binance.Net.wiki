### IBinanceClientGeneralApiBrokerage
`BinanceClient > GeneralApi > Brokerage`  
*[generated documentation]*  
*Binance brokerage endpoints.*
  

***

<details>
<summary>
<b>AddIpRestrictionForSubAccountApiKeyAsync</b>  

</summary>
<p>

```C#  
Task<WebCallResult<BinanceBrokerageAddIpRestrictionResult>> AddIpRestrictionForSubAccountApiKeyAsync(string subAccountId, string apiKey, string ipAddress, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`subAccountId`|Sub account id|
|`apiKey`|Api key|
|`ipAddress`|IP address|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Add IP Restriction for Sub Account Api Key*  

</p>
</details>

***

<details>
<summary>
<b>ChangeBnbBurnForSubAccountMarginInterestAsync</b>  

</summary>
<p>

```C#  
Task<WebCallResult<BinanceBrokerageChangeBnbBurnMarginInterestResult>> ChangeBnbBurnForSubAccountMarginInterestAsync(string subAccountId, bool interestBnbBurn, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`subAccountId`|Sub account id|
|`interestBnbBurn`|"true" or "false", margin loan whether uses BNB to pay for margin interest or not|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Enable Or Disable BNB Burn for Sub Account Margin Interest*  
*<para>Sub account must be enabled margin before using this switch</para>*  

</p>
</details>

***

<details>
<summary>
<b>ChangeBnbBurnForSubAccountSpotAndMarginAsync</b>  

</summary>
<p>

```C#  
Task<WebCallResult<BinanceBrokerageChangeBnbBurnSpotAndMarginResult>> ChangeBnbBurnForSubAccountSpotAndMarginAsync(string subAccountId, bool spotBnbBurn, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`subAccountId`|Sub account id|
|`spotBnbBurn`|"true" or "false", spot and margin whether use BNB to pay for transaction fees or not|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Enable Or Disable BNB Burn for Sub Account SPOT and MARGIN*  

</p>
</details>

***

<details>
<summary>
<b>ChangeIpRestrictionForSubAccountApiKeyAsync</b>  

</summary>
<p>

```C#  
Task<WebCallResult<BinanceBrokerageIpRestriction>> ChangeIpRestrictionForSubAccountApiKeyAsync(string subAccountId, string apiKey, bool ipRestrict, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`subAccountId`|Sub account id|
|`apiKey`|Api key|
|`ipRestrict`|IP restrict|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Enable or Disable IP Restriction for Sub Account Api Key*  

</p>
</details>

***

<details>
<summary>
<b>ChangeSubAccountApiKeyPermissionAsync</b>  

</summary>
<p>

```C#  
Task<WebCallResult<BinanceBrokerageSubAccountApiKey>> ChangeSubAccountApiKeyPermissionAsync(string subAccountId, string apiKey, bool isSpotTradingEnabled, bool isMarginTradingEnabled, bool isFuturesTradingEnabled, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`subAccountId`|Sub account id|
|`apiKey`|Api key|
|`isSpotTradingEnabled`|Is spot trading enabled|
|`isMarginTradingEnabled`|Is margin trading enabled|
|`isFuturesTradingEnabled`|Is futures trading enabled|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Change Sub Account Api Permission*  
*<para>This request will change the api permission for a sub account</para>*  
*<para>You need to enable "trade" option for the api key which requests this endpoint</para>*  
*<para>Sub account should be enable margin before its api-key's marginTrade being enabled</para>*  
*<para>Sub account should be enable futures before its api-key's futuresTrade being enabled</para>*  

</p>
</details>

***

<details>
<summary>
<b>ChangeSubAccountCoinFuturesCommissionAdjustmentAsync</b>  

</summary>
<p>

```C#  
Task<WebCallResult<BinanceBrokerageSubAccountCoinFuturesCommission>> ChangeSubAccountCoinFuturesCommissionAdjustmentAsync(string subAccountId, string pair, int makerAdjustment, int takerAdjustment, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`subAccountId`|Sub account id|
|`pair`|Pair|
|`makerAdjustment`|Maker adjustment (100 for 0.01%)|
|`takerAdjustment`|Taker adjustment (100 for 0.01%)|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Change Sub Account COIN-Ⓜ Futures Commission Adjustment*  
*<para>This request will change the COIN-Ⓜ futures commission for a sub account</para>*  
*<para>You need to enable "trade" option for the api key which requests this endpoint</para>*  
*<para>The sub-account's COIN-Ⓜ futures commission of a symbol equals to the base commission of the symbol on the sub-account's fee tier plus the commission adjustment</para>*  
*<para>If futures disabled, it is not allowed to set subaccount's COIN-Ⓜ futures commission adjustment on any symbol</para>*  
*<para>Different symbols have the same commission for the same pair</para>*  

</p>
</details>

***

<details>
<summary>
<b>ChangeSubAccountCommissionAsync</b>  

</summary>
<p>

```C#  
Task<WebCallResult<BinanceBrokerageSubAccountCommission>> ChangeSubAccountCommissionAsync(string subAccountId, decimal makerCommission, decimal takerCommission, [Optional] decimal? marginMakerCommission, [Optional] decimal? marginTakerCommission, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`subAccountId`|Sub account id|
|`makerCommission`|Maker commission|
|`takerCommission`|Taker commission|
|`marginMakerCommission`|Margin maker commission|
|`marginTakerCommission`|Margin taker commission|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Change Sub Account Commission*  
*<para>This request will change the commission for a sub account</para>*  
*<para>You need to enable "trade" option for the api key which requests this endpoint</para>*  
*<para>If margin disabled, it is not allowed to send marginMakerCommission or marginTakerCommission</para>*  
*<para>If margin enabled, marginMakerCommission or marginTakerCommission has default value as spotMakerCommission or spotTakerCommission</para>*  

</p>
</details>

***

<details>
<summary>
<b>ChangeSubAccountFuturesCommissionAdjustmentAsync</b>  

</summary>
<p>

```C#  
Task<WebCallResult<BinanceBrokerageSubAccountFuturesCommission>> ChangeSubAccountFuturesCommissionAdjustmentAsync(string subAccountId, string symbol, int makerAdjustment, int takerAdjustment, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`subAccountId`|Sub account id|
|`symbol`|Symbol|
|`makerAdjustment`|Maker adjustment (100 for 0.01%)|
|`takerAdjustment`|Taker adjustment (100 for 0.01%)|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Change Sub Account USDT-Ⓜ Futures Commission Adjustment*  
*<para>This request will change the USDT-Ⓜ futures commission for a sub account</para>*  
*<para>You need to enable "trade" option for the api key which requests this endpoint</para>*  
*<para>The sub-account's USDT-Ⓜ futures commission of a symbol equals to the base commission of the symbol on the sub-account's fee tier plus the commission adjustment</para>*  
*<para>If futures disabled, it is not allowed to set subaccount's USDT-Ⓜ futures commission adjustment on any symbol</para>*  

</p>
</details>

***

<details>
<summary>
<b>CreateApiKeyForSubAccountAsync</b>  

</summary>
<p>

```C#  
Task<WebCallResult<BinanceBrokerageApiKeyCreateResult>> CreateApiKeyForSubAccountAsync(string subAccountId, bool isSpotTradingEnabled, [Optional] bool? isMarginTradingEnabled, [Optional] bool? isFuturesTradingEnabled, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`subAccountId`|Sub account id|
|`isSpotTradingEnabled`|Is spot trading enabled|
|`isMarginTradingEnabled`|Is margin trading enabled|
|`isFuturesTradingEnabled`|Is futures trading enabled|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Create Api Key for Sub Account*  
*<para>This request will generate a api key for a sub account</para>*  
*<para>You need to enable "trade" option for the api key which requests this endpoint</para>*  
*<para>Sub account should be enable margin before its api-key's marginTrade being enabled</para>*  
*<para>Sub account should be enable futures before its api-key's futuresTrade being enabled</para>*  

</p>
</details>

***

<details>
<summary>
<b>CreateSubAccountAsync</b>  

</summary>
<p>

```C#  
Task<WebCallResult<BinanceBrokerageSubAccountCreateResult>> CreateSubAccountAsync([Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Create a Sub Account*  
*<para>This request will generate a sub account under your brokerage master account</para>*  
*<para>You need to enable "trade" option for the api key which requests this endpoint</para>*  

</p>
</details>

***

<details>
<summary>
<b>DeleteIpRestrictionForSubAccountApiKeyAsync</b>  

</summary>
<p>

```C#  
Task<WebCallResult<BinanceBrokerageIpRestrictionBase>> DeleteIpRestrictionForSubAccountApiKeyAsync(string subAccountId, string apiKey, string ipAddress, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`subAccountId`|Sub account id|
|`apiKey`|Api key|
|`ipAddress`|IP address|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Delete IP Restriction for Sub Account Api Key*  

</p>
</details>

***

<details>
<summary>
<b>DeleteSubAccountApiKeyAsync</b>  

</summary>
<p>

```C#  
Task<object> DeleteSubAccountApiKeyAsync(string subAccountId, string apiKey, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`subAccountId`|Sub account id|
|`apiKey`||
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Delete Sub Account Api Key*  
*<para>This request will delete a api key for a sub account</para>*  
*<para>You need to enable "trade" option for the api key which requests this endpoint</para>*  

</p>
</details>

***

<details>
<summary>
<b>EnableFuturesForSubAccountAsync</b>  

</summary>
<p>

```C#  
Task<WebCallResult<BinanceBrokerageEnableFuturesResult>> EnableFuturesForSubAccountAsync(string subAccountId, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`subAccountId`|Sub account id|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Enable Futures for Sub Account*  

</p>
</details>

***

<details>
<summary>
<b>EnableLeverageTokenForSubAccountAsync</b>  

</summary>
<p>

```C#  
Task<WebCallResult<BinanceBrokerageEnableLeverageTokenResult>> EnableLeverageTokenForSubAccountAsync(string subAccountId, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`subAccountId`|Sub account id|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Enable Leverage Token for Sub Account*  

</p>
</details>

***

<details>
<summary>
<b>EnableMarginForSubAccountAsync</b>  

</summary>
<p>

```C#  
Task<WebCallResult<BinanceBrokerageEnableMarginResult>> EnableMarginForSubAccountAsync(string subAccountId, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`subAccountId`|Sub account id|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Enable Margin for Sub Account*  

</p>
</details>

***

<details>
<summary>
<b>GetBnbBurnStatusForSubAccountAsync</b>  

</summary>
<p>

```C#  
Task<WebCallResult<BinanceBrokerageBnbBurnStatus>> GetBnbBurnStatusForSubAccountAsync(string subAccountId, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`subAccountId`|Sub account id|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Get BNB Burn Status for Sub Account*  

</p>
</details>

***

<details>
<summary>
<b>GetBrokerAccountInfoAsync</b>  

</summary>
<p>

```C#  
Task<WebCallResult<BinanceBrokerageAccountInfo>> GetBrokerAccountInfoAsync([Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Broker Account Information*  

</p>
</details>

***

<details>
<summary>
<b>GetBrokerCommissionRebatesRecentAsync</b>  

</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinanceBrokerageRebate>>> GetBrokerCommissionRebatesRecentAsync(string subAccountId, [Optional] DateTime? startDate, [Optional] DateTime? endDate, [Optional] int? page, [Optional] int? size, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`subAccountId`|Sub account id|
|`startDate`|From date|
|`endDate`|To date|
|`page`|Page (default 1)|
|`size`|Size (default 500, max 500)|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Query Broker Commission Rebate Recent Record (Spot)*  
*<para>Only get the latest history of past 7 days</para>*  

</p>
</details>

***

<details>
<summary>
<b>GetBrokerFuturesCommissionRebatesHistoryAsync</b>  

</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinanceBrokerageFuturesRebate>>> GetBrokerFuturesCommissionRebatesHistoryAsync(BinanceBrokerageFuturesType futuresType, DateTime startDate, DateTime endDate, [Optional] int? page, [Optional] int? size, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`futuresType`|Futures type|
|`startDate`|Start date|
|`endDate`|End date|
|`page`|Page (default 1)|
|`size`|Size (default 10, max 100)|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Query Broker Futures Commission Rebate Record*  

</p>
</details>

***

<details>
<summary>
<b>GetIpRestrictionForSubAccountApiKeyAsync</b>  

</summary>
<p>

```C#  
Task<WebCallResult<BinanceBrokerageIpRestriction>> GetIpRestrictionForSubAccountApiKeyAsync(string subAccountId, string apiKey, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`subAccountId`|Sub account id|
|`apiKey`|Api key|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Get IP Restriction for Sub Account Api Key*  

</p>
</details>

***

<details>
<summary>
<b>GetSubAccountApiKeyAsync</b>  

</summary>
<p>

```C#  
Task<WebCallResult<BinanceBrokerageSubAccountApiKey>> GetSubAccountApiKeyAsync(string subAccountId, [Optional] string? apiKey, [Optional] int? page, [Optional] int? size, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`subAccountId`|Sub account id|
|`apiKey`|Api key|
|`page`|Page (default 1)|
|`size`|Size (default 500, max 500)|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Query Sub Account Api Key*  

</p>
</details>

***

<details>
<summary>
<b>GetSubAccountCoinFuturesCommissionAdjustmentAsync</b>  

</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinanceBrokerageSubAccountFuturesCommission>>> GetSubAccountCoinFuturesCommissionAdjustmentAsync(string subAccountId, [Optional] string? pair, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`subAccountId`|Sub account id|
|`pair`|Pair|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Query Sub Account COIN-Ⓜ Futures Commission Adjustment*  
*<para>The sub-account's COIN-Ⓜ futures commission of a symbol equals to the base commission of the symbol on the sub-account's fee tier plus the commission adjustment</para>*  
*<para>If pair not sent, commission adjustment of all symbols will be returned</para>*  
*<para>If futures disabled, it is not allowed to set subaccount's COIN-Ⓜ futures commission adjustment on any symbol</para>*  
*<para>Different symbols have the same commission for the same pair</para>*  

</p>
</details>

***

<details>
<summary>
<b>GetSubAccountDepositHistoryAsync</b>  

</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinanceBrokerageSubAccountDepositTransaction>>> GetSubAccountDepositHistoryAsync([Optional] string? subAccountId, [Optional] string? coin, [Optional] BinanceBrokerageSubAccountDepositStatus? status, [Optional] DateTime? startDate, [Optional] DateTime? endDate, [Optional] int? limit, [Optional] int? offset, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`subAccountId`|Sub account id|
|`coin`|Coin|
|`status`|Status|
|`startDate`|From date (default 7 days from current timestamp)|
|`endDate`|To date (default present timestamp)|
|`limit`|Limit (default 500)|
|`offset`|Offset (default 0)|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Get Sub Account Deposit History*  
*<para>Please notice the default startDate and endDate to make sure that time interval is within 0-7 days</para>*  
*<para>If both startDate and endDate are sent, time between startDate and endDate must be less than 7 days</para>*  

</p>
</details>

***

<details>
<summary>
<b>GetSubAccountFuturesAssetInfoAsync</b>  

</summary>
<p>

```C#  
Task<WebCallResult<BinanceBrokerageFuturesAssetInfo>> GetSubAccountFuturesAssetInfoAsync(BinanceBrokerageFuturesType futuresType, [Optional] string? subAccountId, [Optional] int? page, [Optional] int? size, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`futuresType`|Futures type|
|`subAccountId`|Sub account id|
|`page`|Page (default 1)|
|`size`|Size (default 10, max 20)|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Query Sub Account Futures Asset info*  
*<para>If subAccountId is not sent, the size must be sent</para>*  

</p>
</details>

***

<details>
<summary>
<b>GetSubAccountFuturesCommissionAdjustmentAsync</b>  

</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinanceBrokerageSubAccountFuturesCommission>>> GetSubAccountFuturesCommissionAdjustmentAsync(string subAccountId, [Optional] string? symbol, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`subAccountId`|Sub account id|
|`symbol`|Symbol|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Query Sub Account USDT-Ⓜ Futures Commission Adjustment*  
*<para>The sub-account's USDT-Ⓜ futures commission of a symbol equals to the base commission of the symbol on the sub-account's fee tier plus the commission adjustment</para>*  
*<para>If symbol not sent, commission adjustment of all symbols will be returned</para>*  
*<para>If futures disabled, it is not allowed to set subaccount's USDT-Ⓜ futures commission adjustment on any symbol</para>*  

</p>
</details>

***

<details>
<summary>
<b>GetSubAccountMarginAssetInfoAsync</b>  

</summary>
<p>

```C#  
Task<WebCallResult<BinanceBrokerageMarginAssetInfo>> GetSubAccountMarginAssetInfoAsync([Optional] string? subAccountId, [Optional] int? page, [Optional] int? size, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`subAccountId`|Sub account id|
|`page`|Page (default 1)|
|`size`|Size (default 10, max 20)|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Query Sub Account Margin Asset info*  
*<para>If subAccountId is not sent, the size must be sent</para>*  

</p>
</details>

***

<details>
<summary>
<b>GetSubAccountsAsync</b>  

</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinanceBrokerageSubAccount>>> GetSubAccountsAsync([Optional] string? subAccountId, [Optional] int? page, [Optional] int? size, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`subAccountId`|Sub account id|
|`page`|Page (default 1)|
|`size`|Size (default 500)|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Query Sub Account*  

</p>
</details>

***

<details>
<summary>
<b>GetSubAccountSpotAssetInfoAsync</b>  

</summary>
<p>

```C#  
Task<WebCallResult<BinanceBrokerageSpotAssetInfo>> GetSubAccountSpotAssetInfoAsync([Optional] string? subAccountId, [Optional] int? page, [Optional] int? size, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`subAccountId`|Sub account id|
|`page`|Page (default 1)|
|`size`|Size (default 10, max 20)|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Query Sub Account Spot Asset info*  
*<para>If subAccountId is not sent, the size must be sent</para>*  

</p>
</details>

***

<details>
<summary>
<b>GetTransferFuturesHistoryAsync</b>  

</summary>
<p>

```C#  
Task<WebCallResult<BinanceBrokerageTransferFuturesTransactions>> GetTransferFuturesHistoryAsync(string subAccountId, BinanceBrokerageFuturesType futuresType, [Optional] DateTime? startDate, [Optional] DateTime? endDate, [Optional] int? page, [Optional] int? limit, [Optional] string? clientTransferId, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`subAccountId`|Sub account id|
|`futuresType`|Futures type|
|`startDate`|From date (default 30 days records)|
|`endDate`|To date (default 30 days records)|
|`page`|Page (default 1)|
|`limit`|Limit (default 50, max 500)|
|`clientTransferId`|Client transfer id|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Query Sub Account Transfer History (Futures)*  

</p>
</details>

***

<details>
<summary>
<b>GetTransferHistoryAsync</b>  

</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinanceBrokerageTransferTransaction>>> GetTransferHistoryAsync([Optional] string? fromId, [Optional] string? toId, [Optional] string? clientTransferId, [Optional] DateTime? startDate, [Optional] DateTime? endDate, [Optional] int? page, [Optional] int? limit, bool showAllStatus, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`fromId`|From id|
|`toId`|To id|
|`clientTransferId`|Client transfer id|
|`startDate`|From date|
|`endDate`|To date|
|`page`|Page|
|`limit`|Limit (default 500, max 500)|
|`showAllStatus`|Show all status|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Query Sub Account Transfer History (Spot)*  
*<para>If showAllStatus is true, the status in response will show four types: INIT,PROCESS,SUCCESS,FAILURE</para>*  
*<para>If showAllStatus is false, the status in response will show three types: INIT,PROCESS,SUCCESS</para>*  

</p>
</details>

***

<details>
<summary>
<b>GetTransferHistoryUniversalAsync</b>  

</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinanceBrokerageTransferTransactionUniversal>>> GetTransferHistoryUniversalAsync([Optional] string? fromId, [Optional] string? toId, [Optional] string? clientTransferId, [Optional] DateTime? startDate, [Optional] DateTime? endDate, [Optional] int? page, [Optional] int? limit, bool showAllStatus, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`fromId`|From id|
|`toId`|To id|
|`clientTransferId`|Client transfer id|
|`startDate`|From date|
|`endDate`|To date|
|`page`|Page|
|`limit`|Limit (default 500, max 500)|
|`showAllStatus`|Show all status|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Query Sub Account Transfer History Universal*  
*<para>Either fromId or toId must be sent. Return fromId equal master account by default</para>*  
*<para>Only get the latest history of past 30 days</para>*  
*<para>If showAllStatus is true, the status in response will show four types: INIT,PROCESS,SUCCESS,FAILURE</para>*  

</p>
</details>

***

<details>
<summary>
<b>TransferAsync</b>  

</summary>
<p>

```C#  
Task<WebCallResult<BinanceBrokerageTransferResult>> TransferAsync(string asset, decimal quantity, string? fromId, string? toId, [Optional] string? clientTransferId, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`asset`|Asset|
|`quantity`|Quantity|
|`fromId`|From id|
|`toId`|To id|
|`clientTransferId`|Client transfer id, must be unique|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Sub Account Transfer (Spot)*  
*<para>You need to enable "internal transfer" option for the api key which requests this endpoint</para>*  
*<para>Transfer from master account if fromId not sent</para>*  
*<para>Transfer to master account if toId not sent</para>*  

</p>
</details>

***

<details>
<summary>
<b>TransferFuturesAsync</b>  

</summary>
<p>

```C#  
Task<WebCallResult<BinanceBrokerageTransferFuturesResult>> TransferFuturesAsync(string asset, decimal quantity, BinanceBrokerageFuturesType futuresType, string? fromId, string? toId, [Optional] string? clientTransferId, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`asset`|Asset|
|`quantity`|Quantity|
|`futuresType`|Futures type|
|`fromId`|From id|
|`toId`|To id|
|`clientTransferId`|Client transfer id|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Sub Account Transfer (Futures)*  
*<para>You need to enable "internal transfer" option for the api key which requests this endpoint</para>*  
*<para>Transfer from master account if fromId not sent</para>*  
*<para>Transfer to master account if toId not sent</para>*  
*<para>Each master account could transfer 5000 times/min</para>*  

</p>
</details>

***

<details>
<summary>
<b>TransferUniversalAsync</b>  

</summary>
<p>

```C#  
Task<WebCallResult<BinanceBrokerageTransferResult>> TransferUniversalAsync(string asset, decimal quantity, string? fromId, BrokerageAccountType fromAccountType, string? toId, BrokerageAccountType toAccountType, [Optional] string? clientTransferId, [Optional] int? receiveWindow, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`asset`|Asset|
|`quantity`|Quantity|
|`fromId`|From id|
|`fromAccountType`|From type|
|`toId`|To id|
|`toAccountType`|To type|
|`clientTransferId`|Client transfer id, must be unique|
|`receiveWindow`|The receive window for which this request is active. When the request takes longer than this to complete the server will reject the request|
|`ct`|Cancellation token|

*Sub Account Transfer Universal*  
*<para>You need to enable "internal transfer" option for the api key which requests this endpoint</para>*  
*<para>Transfer from master account if fromId not sent</para>*  
*<para>Transfer to master account if toId not sent</para>*  
*<para>Transfer between futures account is not supported</para>*  

</p>
</details>
