### Bithumb public API - Ticker
- 코인 이름
- 코인 심볼
- 변동률 : `fluctate_rate_24H`
- 변동가 : `fluctate_24H`
- 거래 금액 : `acc_trade_value_24H`
- URL : `https://api.bithumb.com/public/ticker/ALL_KRW`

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

### Bithumb Public API - Transaction history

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

### Bithumb WebSocket public API - Transaction history

- 현재가: contPrice
- URL : wss://pubwss.bithumb.com/pub/ws
- {"type":"transaction", "symbols":["BTC_KRW" , "ETH_KRW", ...]}

```json
{
    "type" : "transaction",
    "content" : {
        "list" : [
            {
                "symbol" : "BTC_KRW",                    // 통화코드
                "buySellGb" : "1",                            // 체결종류(1:매도체결, 2:매수체결)
                "contPrice" : "10579000",                    // 체결가격
                "contQty" : "0.01",                            // 체결수량
                "contAmt" : "105790.00",                    // 체결금액
                "contDtm" : "2020-01-29 12:24:18.830039",    // 체결시각
                "updn" : "dn"                                // 직전 시세와 비교 : up-상승, dn-하락
            }
        ]
    }
}
```