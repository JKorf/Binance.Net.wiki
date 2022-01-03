*[generated documentation]*  
`BinanceClient > SpotApi `  
*Binance Spot API endpoints*
  
***
*Get the ISpotClient for this client. This is a common interface which allows for some basic operations without knowing any details of the exchange.*  
**ISpotClient ComonSpotClient { get; }**  
***
*Endpoints related to account settings, info or actions*  
**[IBinanceClientSpotApiAccount](https://github.com/JKorf/Binance.Net/wiki/IBinanceClientSpotApiAccount) Account { get; }**  
***
*Endpoints related to retrieving market and system data*  
**[IBinanceClientSpotApiExchangeData](https://github.com/JKorf/Binance.Net/wiki/IBinanceClientSpotApiExchangeData) ExchangeData { get; }**  
***
*Endpoints related to orders and trades*  
**[IBinanceClientSpotApiTrading](https://github.com/JKorf/Binance.Net/wiki/IBinanceClientSpotApiTrading) Trading { get; }**  
