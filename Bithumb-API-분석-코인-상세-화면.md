### Bithumb public API - Ticker
- 코인 이름
- 코인 심볼
- 변동률 : `fluctate_rate_24H`
- 변동가 : `fluctate_24H`
    - URL : `https://api.bithumb.com/public/ticker/{symbol}_KRW`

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

### Bithumb Websocket API - Transaction history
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

### Bithumb Websocket API - Ticker
변동률, 변동가
