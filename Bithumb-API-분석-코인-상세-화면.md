### Bithumb WebSocket public API - Ticker
- 변동가 : `chgAmt`
- 변동률 : `chgRate`
- URL: `wss://pubwss.bithumb.com/pub/ws`
- 구독 요청 형식
  + type : ticker
  + symbol : 
  + tick Types : 24H
```json
{
    "type" : "ticker",
    "content" : {
	"symbol" : "BTC_KRW",			// 통화코드
	"tickType" : "24H",			// 변동 기준시간- 30M, 1H, 12H, 24H, MID
	"date" : "20200129",			// 일자
	"time" : "121844",			// 시간
	"openPrice" : "2302",			// 시가
	"closePrice" : "2317",			// 종가
	"lowPrice" : "2272",			// 저가
	"highPrice" : "2344",			// 고가
	"value" : "2831915078.07065789",	// 누적거래금액
	"volume" : "1222314.51355788",	        // 누적거래량
	"sellVolume" : "760129.34079004",	// 매도누적거래량
	"buyVolume" : "462185.17276784",	// 매수누적거래량
	"prevClosePrice" : "2326",		// 전일종가
	"chgRate" : "0.65",			// 변동률
	"chgAmt" : "15",			// 변동금액
	"volumePower" : "60.80"			// 체결강도
    }
}
```

### Bithumb Websocket API - Transaction
- 현재가 : `price`
- URL: `wss://pubwss.bithumb.com/pub/ws`
- 구독 요청 형식
  + type : transaction
  + symbol : 
    
```json
{
    "type" : "transaction",
    "content" : {
    	"list" : [
	    {
		"symbol" : "BTC_KRW",			  // 통화코드
		"buySellGb" : "1",     			  // 체결종류(1:매도체결, 2:매수체결)		 
                "contPrice" : "10579000",		  // 체결가격
		"contQty" : "0.01",			  // 체결수량
		"contAmt" : "105790.00",		  // 체결금액
		"contDtm" : "2020-01-29 12:24:18.830039", // 체결시각
		"updn" : "dn"	                          // 직전 시세와 비교 : up-상승, dn-하락
		}
	]
    }
}
```

### Bithumb Candlestick API

- 시가 : String
- URL : `https://api.bithumb.com/public/candlestick/{order_currency}_{payment_currency}/{chart_intervals}`

```json
{
    “status”: “0000”,
    “data” : [
        [
            1576823400000,   // 기준 시간
            “8284000”,       // 시가
            “8286000”,       // 종가
            “8289000”,       // 고가
            “8276000”,       // 저가
            “15.41503692”    // 거래량
        ],
        [
            1576824000000,   // 기준 시간
            “8284000”,       // 시가
            “8281000”,       // 종가
            “8289000”,       // 고가
            “8275000”,       // 저가
            “6.19584467”.    // 거래량
        ]
    ]
}
```