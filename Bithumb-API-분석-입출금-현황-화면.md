### Bithumb public API - Assets status
- 코인 이름
- 코인 심볼
- 입금 가능 여부 : `withdrawal_status`
- 출금 가능 여부 : `deposit_status`
- URL : `https://api.bithumb.com/public/assetsstatus/ALL`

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