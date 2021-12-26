### IBinanceClientGeneralApiMining
`BinanceClient > GeneralApi > Mining`  
*[generated documentation]*  
*Binance Spot Mining endpoints*
  

***

<details>
<summary>
<b>CancelHashrateResaleRequestAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#cancel-hashrate-resale-configuration-user_data](https://binance-docs.github.io/apidocs/spot/en/#cancel-hashrate-resale-configuration-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<bool>> CancelHashrateResaleRequestAsync(int configId, string userName, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`configId`|Mining id|
|`userName`|Mining account|
|`ct`|Cancellation token|

*Cancel Hashrate Resale Configuration*  

</p>
</details>

***

<details>
<summary>
<b>GetHashrateResaleDetailsAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#hashrate-resale-detail-user_data](https://binance-docs.github.io/apidocs/spot/en/#hashrate-resale-detail-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceHashrateResaleDetails>> GetHashrateResaleDetailsAsync(int configId, string userName, [Optional] int? page, [Optional] int? pageSize, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`configId`|The mining id|
|`userName`|Mining account|
|`page`|Page|
|`pageSize`|Results per page|
|`ct`|Cancellation token|

*Gets hash rate resale details*  

</p>
</details>

***

<details>
<summary>
<b>GetHashrateResaleListAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#hashrate-resale-list-user_data](https://binance-docs.github.io/apidocs/spot/en/#hashrate-resale-list-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceHashrateResaleList>> GetHashrateResaleListAsync([Optional] int? page, [Optional] int? pageSize, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`page`|Page|
|`pageSize`|Results per page|
|`ct`|Cancellation token|

*Gets hash rate resale list*  

</p>
</details>

***

<details>
<summary>
<b>GetMinerDetailsAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#request-for-detail-miner-list-user_data](https://binance-docs.github.io/apidocs/spot/en/#request-for-detail-miner-list-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinanceMinerDetails>>> GetMinerDetailsAsync(string algorithm, string userName, string workerName, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`algorithm`|Algorithm|
|`userName`|Mining account|
|`workerName`|Miners name|
|`ct`|Cancellation token|

*Gets miner details*  

</p>
</details>

***

<details>
<summary>
<b>GetMinerListAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#request-for-miner-list-user_data](https://binance-docs.github.io/apidocs/spot/en/#request-for-miner-list-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceMinerList>> GetMinerListAsync(string algorithm, string userName, [Optional] int? page, [Optional] bool? sortAscending, [Optional] string? sortColumn, [Optional] MinerStatus? workerStatus, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`algorithm`|Algorithm|
|`userName`|Mining account|
|`page`|Result page|
|`sortAscending`|Sort in ascending order|
|`sortColumn`|Column to sort by|
|`workerStatus`|Filter by status|
|`ct`|Cancellation token|

*Gets miner list*  

</p>
</details>

***

<details>
<summary>
<b>GetMiningAccountListAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#account-list-user_data](https://binance-docs.github.io/apidocs/spot/en/#account-list-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinanceMiningAccount>>> GetMiningAccountListAsync(string algorithm, string userName, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`algorithm`|Algorithm|
|`userName`|Mining account user name|
|`ct`|Cancellation token|

*Gets mining account list*  

</p>
</details>

***

<details>
<summary>
<b>GetMiningAlgorithmListAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#acquiring-algorithm-market_data](https://binance-docs.github.io/apidocs/spot/en/#acquiring-algorithm-market_data)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinanceMiningAlgorithm>>> GetMiningAlgorithmListAsync([Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`ct`|Cancellation token|

*Gets mining algorithms info*  

</p>
</details>

***

<details>
<summary>
<b>GetMiningCoinListAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#acquiring-coinname-market_data](https://binance-docs.github.io/apidocs/spot/en/#acquiring-coinname-market_data)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<BinanceMiningCoin>>> GetMiningCoinListAsync([Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`ct`|Cancellation token|

*Gets mining coins info*  

</p>
</details>

***

<details>
<summary>
<b>GetMiningOtherRevenueListAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#extra-bonus-list-user_data](https://binance-docs.github.io/apidocs/spot/en/#extra-bonus-list-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceOtherRevenueList>> GetMiningOtherRevenueListAsync(string algorithm, string userName, [Optional] string? coin, [Optional] DateTime? startDate, [Optional] DateTime? endDate, [Optional] int? page, [Optional] int? pageSize, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`algorithm`|Algorithm|
|`userName`|Mining account|
|`coin`|Coin|
|`startDate`|Start date|
|`endDate`|End date|
|`page`|Result page|
|`pageSize`|Results per page|
|`ct`|Cancellation token|

*Get other revenue list*  

</p>
</details>

***

<details>
<summary>
<b>GetMiningRevenueListAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#earnings-list-user_data](https://binance-docs.github.io/apidocs/spot/en/#earnings-list-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceRevenueList>> GetMiningRevenueListAsync(string algorithm, string userName, [Optional] string? coin, [Optional] DateTime? startDate, [Optional] DateTime? endDate, [Optional] int? page, [Optional] int? pageSize, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`algorithm`|Algorithm|
|`userName`|Mining account|
|`coin`|Coin|
|`startDate`|Start date|
|`endDate`|End date|
|`page`|Result page|
|`pageSize`|Results per page|
|`ct`|Cancellation token|

*Gets revenue list*  

</p>
</details>

***

<details>
<summary>
<b>GetMiningStatisticsAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#statistic-list-user_data](https://binance-docs.github.io/apidocs/spot/en/#statistic-list-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<BinanceMiningStatistic>> GetMiningStatisticsAsync(string algorithm, string userName, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`algorithm`|Algorithm|
|`userName`|User name|
|`ct`|Cancellation token|

*Get mining statistics*  

</p>
</details>

***

<details>
<summary>
<b>PlaceHashrateResaleRequestAsync</b>  

[https://binance-docs.github.io/apidocs/spot/en/#hashrate-resale-request-user_data](https://binance-docs.github.io/apidocs/spot/en/#hashrate-resale-request-user_data)  
</summary>
<p>

```C#  
Task<WebCallResult<int>> PlaceHashrateResaleRequestAsync(string userName, string algorithm, DateTime startDate, DateTime endDate, string toUser, decimal hashRate, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`userName`|Mining account|
|`algorithm`|Transfer algorithm|
|`startDate`|Resale start time|
|`endDate`|Resale end time|
|`toUser`|To mining account|
|`hashRate`|Resale hashrate h/s must be transferred (BTC is greater than 500000000000 ETH is greater than 500000)|
|`ct`|Cancellation token|

*Hashrate resale request*  

</p>
</details>
