[Toss Open API 그라운딩](https://corp.tossinvest.com/ko/open-api)

[API Docs](https://developers.tossinvest.com/docs)

# API

## Auth
### OAuth2 발급
```curl
curl https://openapi.tossinvest.com/oauth2/token \
  --request POST \
  --header 'Content-Type: application/x-www-form-urlencoded' \
  --data-urlencode 'grant_type=client_credentials' \
  --data-urlencode 'client_id=c_01HXYZABCDEFG123456789' \
  --data-urlencode 'client_secret=s_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx'
```

성공시 response
```json
{"access_token":"{토큰}","token_type":"Bearer","expires_in":86400}
```

## Account/Asset
### 유저 계좌 목록 조회
```curl
curl https://openapi.tossinvest.com/api/v1/accounts \
  --header 'Authorization: Bearer YOUR_SECRET_TOKEN'
```

성공시 responce
```json
{
  "result": [
    {
      "accountNo": "12345678901",
      "accountSeq": 1,
      "accountType": "BROKERAGE"
    }
  ]
}
```

accountSeq는 계좌 id로, 이외 모든 API의 X-Tossinvest-Account 헤더에 사용.