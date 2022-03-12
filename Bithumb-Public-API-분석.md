# 메인 화면
**Bithumb public API - Ticker**
- 코인 이름
- 코인 심볼
- 변동률 : `fluctate_rate_24H`
- 변동가 : `fluctate_24H`
- 거래 금액 : `acc_trade_value_24H`
    
    URL : `https://api.bithumb.com/public/ticker/ALL_KRW`
    
    ```json
    {
        "status": "0000",
        "data": {
            "BTC": { // 코인명을 딕셔너리의 키로 활용함
                "opening_price": "46471000",
                "closing_price": "46004000",
                "min_price": "45488000",
                "max_price": "46616000",
                "units_traded": "1878.61735371",
                "acc_trade_value": "86538451000.5928",
                "prev_closing_price": "46466000",
                "units_traded_24H": "3814.930979",
                "acc_trade_value_24H": "174575188232.8074",
                "fluctate_24H": "1176000",
                "fluctate_rate_24H": "2.62"
            },
    				...
            "date": "1645590822040"
        }
    }
    ```
    

**Bithumb Public API - Transaction history**

- 현재가 : `price`
    - URL: `https://api.bithumb.com/public/transaction_history/{symbol}_KRW?count=1`
    
    ```swift
    {
        "status": "0000",
        "data": [
            {
                "transaction_date": "2022-02-23 14:17:52",
                "type": "bid",
                "units_traded": "0.0117",
                "price": "45941000",
                "total": "537509"
            }
        ]
    }
    ```
    


# 코인 상세 화면

**Bithumb public API - Ticker**

- 코인 이름
- 코인 심볼
- 변동률 : `fluctate_rate_24H`
- 변동가 : `fluctate_24H`
    
    URL : `https://api.bithumb.com/public/ticker/{symbol}_KRW`
    
    ```json
    {
        "status": "0000",
        "data": {
            "BTC": { // 코인명을 딕셔너리의 키로 활용함
                "opening_price": "46471000",
                "closing_price": "46004000",
                "min_price": "45488000",
                "max_price": "46616000",
                "units_traded": "1878.61735371",
                "acc_trade_value": "86538451000.5928",
                "prev_closing_price": "46466000",
                "units_traded_24H": "3814.930979",
                "acc_trade_value_24H": "174575188232.8074",
                "fluctate_24H": "1176000",
                "fluctate_rate_24H": "2.62"
            },
    				...
            "date": "1645590822040"
        }
    }
    ```
    

**Bithumb Websocket API - Transaction history** 

- 현재가 : `price`
    - URL: `https://api.bithumb.com/public/transaction_history/{symbol}_KRW?count=1`
    
    ```json
    {
        "status": "0000",
        "data": [
            {
                "transaction_date": "2022-02-23 14:17:52",
                "type": "bid",
                "units_traded": "0.0117",
                "price": "45941000",
                "total": "537509"
            }
        ]
    }
    ```
    

**Bithumb Websocket API - Ticker**

변동률, 변동가

### 그래프 화면

사용 용도 : 메인 화면 코인 리스트 업

**Bithumb Candlestick API**

- 기준 시간 : Int(String)
- 시가 : Number(String)
- 종가 : Number(String)
- 고가 : Number(String)
- 저가 : Number(String)
- 거래량 : Number(String)

```json
{
    “status”: “0000”,
    “data” : [
        [
            1576823400000, // 기준 시간
            “8284000”,// 시가
            “8286000”,// 종가
            “8289000”,// 고가
            “8276000”,// 저가
            “15.41503692”// 거래량
        ],
        [
            1576824000000, // 기준 시간
            “8284000”,// 시가
            “8281000”,// 종가
            “8289000”,// 고가
            “8275000”,// 저가
            “6.19584467”// 거래량
        ]
    ]
}
```

URL : [https://api.bithumb.com/public/candlestick/{order_currency}_{payment_currency}/{chart_intervals}](https://api.bithumb.com/public/candlestick/%7Border_currency%7D_%7Bpayment_currency%7D/%7Bchart_intervals%7D)

**Bithumb WebSocket public API - Ticker**

- 시간 : `time`
- 시가 : `openPrice`
- 종가 : `closePrice`
- 고가 : `lowPrice`
- 저가 : `highPrice`

```json
{
	"type" : "ticker",
	"content" : {
		"symbol" : "BTC_KRW",			// 통화코드
		"tickType" : "24H",					// 변동 기준시간- 30M, 1H, 12H, 24H, MID
		"date" : "20200129",				// 일자
		"time" : "121844",					// 시간
		"openPrice" : "2302",				// 시가
		"closePrice" : "2317",				// 종가
		"lowPrice" : "2272",				// 저가
		"highPrice" : "2344",				// 고가
		"value" : "2831915078.07065789",	// 누적거래금액
		"volume" : "1222314.51355788",	// 누적거래량
		"sellVolume" : "760129.34079004",	// 매도누적거래량
		"buyVolume" : "462185.17276784",	// 매수누적거래량
		"prevClosePrice" : "2326",			// 전일종가
		"chgRate" : "0.65",					// 변동률
		"chgAmt" : "15",					// 변동금액
		"volumePower" : "60.80"			// 체결강도
	}
}
```

# 호가 화면

**Bithumb public API - Orderbook**

- 매수 요청 내역 : `bids`
    - Currency 수량 : `quantity`
    - Currency 거래가: `price`
- 매도 요청 내역 : `asks`
    - Currency 수량 : `quantity`
    - Currency 거래가: `price`
    
    URL:[`https://api.bithumb.com/public/orderbook/{order_currency}_{payment_currency}`](https://api.bithumb.com/public/orderbook/%7Border_currency%7D_%7Bpayment_currency%7D)
    
    ```json
    {
    	"status" : "0000",
    	"data" : {
    		"timestamp" : 1417142049868,
    		"order_currency" : "BTC",
    		"payment_currency" : "KRW",
    		"bids": [
    			{
    				"quantity" : "6.1189306",
    				"price" : "504000"
    			},
    			{
    				"quantity" : "10.35117828",
    				"price" : "503000"
    			}
    		],
    		"asks": [
    			{
    				"quantity" : "2.67575",
    				"price" : "506000"
    			},
    			{
    				"quantity" : "3.54343",
    				"price" : "507000"
    			}
    		]
    	}
    }
    ```
    

**WebSocket public API - orderbookdepth**

- 주문 타입: `orderType`
- 호가 : `price`
- 잔량: `quantity`
    
    URL: wss://pubwss.bithumb.com/pub/ws
    
    구독 요청 형식:
    
    - type: orderbookdepth
    - symbols: 심볼_통화 (BTC_KRW 등...)
    
    ```json
    {
    	"type" : "orderbookdepth",
    		"content" : {
    		"list" : [
    			{
    				"symbol" : "BTC_KRW",
    				"orderType" : "ask",		// 주문타입 – bid / ask
    				"price" : "10593000",		// 호가
    				"quantity" : "1.11223318",	// 잔량
    				"total" : "3"				// 건수
    			},
    			{"symbol" : "BTC_KRW", "orderType" : "ask", "price" : "10596000", "quantity" : "0.5495", "total" : "8"},
    			{"symbol" : "BTC_KRW", "orderType" : "ask", "price" : "10598000", "quantity" : "18.2085", "total" : "10"},
    			{"symbol" : "BTC_KRW", "orderType" : "bid", "price" : "10532000", "quantity" : "0", "total" : "0"},
    			{"symbol" : "BTC_KRW", "orderType" : "bid", "price" : "10572000", "quantity" : "2.3324", "total" : "4"},
    			{"symbol" : "BTC_KRW", "orderType" : "bid", "price" : "10571000", "quantity" : "1.469", "total" : "3"},
    			{"symbol" : "BTC_KRW", "orderType" : "bid", "price" : "10569000", "quantity" : "0.5152", "total" : "2"}
    		],
    		"datetime":1580268255864325		// 일시
    	}
    }
    ```
    

# 체결 내역 화면

**Bithumb WebSocket public API - Transaction history**

- 체결 종류 : `buySellGb`
- 체결 가격 :  `contPrice`
- 체결 수량 : `contQty`
- 체결 시각 : `contDtm`

```json
{
	"type" : "transaction",
	"content" : {
		"list" : [
			{
				"symbol" : "BTC_KRW",					// 통화코드
				"buySellGb" : "1",							// 체결종류(1:매도체결, 2:매수체결)
				"contPrice" : "10579000",					// 체결가격
				"contQty" : "0.01",							// 체결수량
				"contAmt" : "105790.00",					// 체결금액
				"contDtm" : "2020-01-29 12:24:18.830039",	// 체결시각
				"updn" : "dn"								// 직전 시세와 비교 : up-상승, dn-하락
			}
		]
	}
}
```

# 입출금 현황 화면
**Bithumb public API - Assets status**

- 코인 이름
- 코인 심볼
- 입금 가능 여부 : `withdrawal_status`
- 출금 가능 여부 : `deposit_status`

    URL : `https://api.bithumb.com/public/assetsstatus/ALL`
```json
{
    "status": "0000",
    "data": {
        "BTC": {
            "withdrawal_status": 1, // 0 불가, 1 가능
            "deposit_status": 1 // 0 불가, 1 가능
        },
				...
    }
}
```