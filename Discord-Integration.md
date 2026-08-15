# Concept
## Main Thought
봇으로 만들거임, not webhook

~~요즘 자주 쓰이는 버튼식의 인터페이스를 채용~~

~~버튼의 클릭은~~

버튼 방식은 유저의 봇 호출이 필요해 보여서 배제, 반응 다는 방식으로 할거임

반응 다는 방식으로 해도 반응을 어떤 유저가 눌렀나 판단이 가능하니, 반응 누른 유저가 누구인지 판단하는 로직을 달면 됨.

우리 디코섭에 추가할 예정인데, 전용 채널을 하나 줄 생각임.

### 목적
LLM에 의한 판단의 이행 여부 결정, 에이전트 통제와 관한 부가 기능 등 인터페이스 제공.

LLM과 오케스트레이터로 인한 판단에 사용자에게 손해를 입힐 기저 요소에 관한 최종 판단을 사용자에게 이양, 보고하여 생길 수 있는 손해를 보류 및 배제.

### Feature
#### main feature
LLM이 판단한 매매/매도 결정을 포맷팅된 메시지로 전송하여 최종결정권 이양.

#### concept feature
LLM 상태 확인

오케스트레이터 상태 확인

LLM이 요청한 뉴스 읽어오기

LLM으로 인한 주기적 실행 병목 발생시 알림

주기적 실행의 기동

주기적 실행의 중지

루프의 수동 실행

# API

## send message

POST
```
https://discord.com/api/v10/channels/{channel.id}/messages

# 아래는 서버 일반챗 id
https://discord.com/api/v10/channels/1486296018864836660/messages
```

Header에 
Authorization: Bot {봇 토큰}

Body에 json으로
"content":"{message}"

Responce
```json
{
    "type": 0,
    "content": "test",
    "mentions": [],
    "mention_roles": [],
    "attachments": [],
    "embeds": [],
    "timestamp": "2026-08-15T13:21:49.275000+00:00",
    "edited_timestamp": null,
    "flags": 0,
    "components": [],
    "id": "1538175886531239997",    # message id
    "channel_id": "1486296018864836660",
    "author": {
        "id": "1538166433425657898",    
        "username": "stockBot",
        "avatar": null,
        "discriminator": "1537",
        "public_flags": 0,
        "flags": 0,
        "bot": true,
        "banner": null,
        "accent_color": null,
        "global_name": null,
        "avatar_decoration_data": null,
        "collectibles": null,
        "display_name_styles": null,
        "banner_color": null,
        "clan": null,
        "primary_guild": null
    },
    "pinned": false,
    "mention_everyone": false,
    "tts": false
}
```

## Reactions
### attach reaction

PUT
```
https://discord.com/api/v10/channels/{channel.id}/messages/{message.id}/reactions/{유니코드인 경우엔 "😂", 커스텀 이모지인 경우엔 {이모지 이름}{customEmoji.id}}/@me

# 아래는 테스트
https://discord.com/api/v10/channels/1486296018864836660/messages/1538172776467271741/reactions/mollaMoeRayExposure:1518884079712338000/@me
```

서버측 응답 없음

### check if who attached curtain reaction on message

GET
```
https://discord.com/api/v10/channels/{channel.id}/messages/{message.id}/reactions/{유니코드인 경우엔 "😂", 커스텀 이모지인 경우엔 {이모지 이름}{customEmoji.id}}
https://discord.com/api/v10/channels/1486296018864836660/messages/1538172776467271741/reactions/mollaMoeRayExposure:1518884079712338000
```

```json
[
    {
        "id": "369811321736134656",    # user.id
        "username": "enadori_oishii",
        "avatar": "3e4b07c963857173aeaa2436ecc45833",
        "discriminator": "0",
        "public_flags": 64,
        "flags": 64,
        "banner": null,
        "accent_color": null,
        "global_name": "neworld",
        "avatar_decoration_data": {
            "asset": "a_9661cf3296ac236d8815e3f5b809a467",
            "sku_id": "1341506443567693824",
            "expires_at": null
        },
        "collectibles": null,
        "display_name_styles": null,
        "banner_color": null,
        "clan": {
            "identity_guild_id": "140933721929940992",
            "identity_enabled": true,
            "tag": "BF",
            "badge": "2d5531c7c57d71b34e58805ffc54a473"
        },
        "primary_guild": {
            "identity_guild_id": "140933721929940992",
            "identity_enabled": true,
            "tag": "BF",
            "badge": "2d5531c7c57d71b34e58805ffc54a473"
        }
    },
    {
        "id": "1538166433425657898",
        "username": "stockBot",
        "avatar": null,
        "discriminator": "1537",
        "public_flags": 0,
        "flags": 0,
        "bot": true,
        "banner": null,
        "accent_color": null,
        "global_name": null,
        "avatar_decoration_data": null,
        "collectibles": null,
        "display_name_styles": null,
        "banner_color": null,
        "clan": null,
        "primary_guild": null
    }
]
```
