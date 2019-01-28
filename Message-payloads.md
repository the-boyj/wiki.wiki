## Dial 이벤트의 FCM payload
```javascript
// FCM payload
{
  'message': {
    'token': <통화 상대의 device token>,
    'data': {
      ...
    }
  }
}
```
* 통화 상대의 정보는 FCM payload상의 message > token에 존재
* 통화 상대에게 전달되는 데이터는 FCM payload상의 message > data에 존재하며 그 구조는 다음과 같다.

| Property |      Type     | Length | Not Null | Description | Introduced at | Deprecated at |
|----------|---------------|--------|----------|-------------|---------------|---------------|
| room |  string |  | Yes | Awaken 이벤트 시 소켓이 연결되어야 할 room 이름 (UUID) | 1.x | |
| caller > tel | string | | Yes | 통화 송신자 번호 | 1.x | |


---
## awaken 이벤트의 payload
* FCM에 의해 깨어난 수신자가 시그널링 서버와 연결하면서 보내는 payload

| Property |      Type     | Length | Not Null | Description | Introduced at | Deprecated at |
|----------|---------------|--------|----------|-------------|---------------|---------------|
| room |  string |  | Yes | FCM에 의해 전달받은 room 이름 (UUID) | 1.x | |