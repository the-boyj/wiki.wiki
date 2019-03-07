## PEER_TO_SERVER_DIAL
* PEER_TO_SERVER_DIAL 이벤트에서 Caller가 시그널링 서버로 전달하는 메시지 payload

| Property |      Type     | Length | Not Null | Description | Introduced at | Deprecated at |
|----------|---------------|--------|----------|-------------|---------------|---------------|
| deviceToken |  String |  | Yes | FCM 요청을 위한 통화 상대의 device token | 1.x | |


## PEER_TO_SERVER_DIAL 이벤트의 FCM payload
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
| room |  string |  | Yes | awaken 이벤트 시 소켓이 연결되어야 할 room 이름 (UUID) | 1.x | |
| caller > tel | string | | Yes | 통화 송신자 번호 | 1.x | |

## SERVER_TO_PEER_DIAL_ACK 
* 시그널링 서버가 caller에게 ACK

| Property |      Type     | Length | Not Null | Description | Introduced at | Deprecated at |
|----------|---------------|--------|----------|-------------|---------------|---------------|
| None | | | | | | |

## PEER_TO_SERVER_AWAKEN
* FCM에 의해 깨어난 Callee가 시그널링 서버와 연결하면서 보내는 payload

| Property |      Type     | Length | Not Null | Description | Introduced at | Deprecated at |
|----------|---------------|--------|----------|-------------|---------------|---------------|
| room |  string |  | Yes | FCM에 의해 전달받은 room 이름 (UUID) | 1.x | |


## SERVER_TO_PEER_AWAKEN_ACK 
* 서버가 callee에게 "awaken"을 받았음을 알림

| Property |      Type     | Length | Not Null | Description | Introduced at | Deprecated at |
|----------|---------------|--------|----------|-------------|---------------|---------------|
| None | | | | | | |



## PEER_TO_SERVER_ACCEPT
* Callee가 시그널링 서버에 통화 연결을 승인함을 알림.

| Property |      Type     | Length | Not Null | Description | Introduced at | Deprecated at |
|----------|---------------|--------|----------|-------------|---------------|---------------|
| None | | | | | | |


## PEER_TO_SERVER_REJECT 
* Callee가 시그널링 서버에 통화 연결을 거절함을 알림.

| Property |      Type     | Length | Not Null | Description | Introduced at | Deprecated at |
|----------|---------------|--------|----------|-------------|---------------|---------------|
| None | | | | | | |


## SERVER_TO_PEER_READY 
* 시그널링 서버가 Callee로 부터 accept이벤트를 받은 직후 Caller, Callee에게 통화를 위한 negotiation이 가능함을 알림.

| Property |      Type     | Length | Not Null | Description | Introduced at | Deprecated at |
|----------|---------------|--------|----------|-------------|---------------|---------------|
| None | | | | | | |


## PEER_TO_SERVER_SEND_SDP 
* 피어가 시그널링 서버로 SDP를 전달.
* Caller -> 시그널링 서버: 자신의 SDP를 Offer 형식으로 전달
* Callee -> 시그널링 서버: 자신의 SDP를 Answer 형식으로 전달

| Property |      Type     | Length | Not Null | Description | Introduced at | Deprecated at |
|----------|---------------|--------|----------|-------------|---------------|---------------|
| sdp | String | | Yes | SDP(Session Description Protocol) 참조 | 1.x | |


## SERVER_TO_PEER_BROADCAST_SDP 
* 시그널링 서버가 피어에서 받은 SDP를 상대에게 브로드캐스팅
* 시그널링 서버 -> Callee: Caller로 부터의 SDP(Offer)를 Callee에게 브로드캐스팅
* 시그널링 서버 -> Caller: Callee로 부터의 SDP(Answer)를 Caller에게 브로드캐스팅

| Property |      Type     | Length | Not Null | Description | Introduced at | Deprecated at |
|----------|---------------|--------|----------|-------------|---------------|---------------|
| sdp | String | | Yes | SDP(Session Description Protocol) 참조 | 1.x | |


## PEER_TO_SERVER_SEND_ICE_CANDIDATE 

* 피어의 ICECandidate 를  시그널링 서버로 전송.

| Property |      Type     | Length | Not Null | Description | Introduced at | Deprecated at |
|----------|---------------|--------|----------|-------------|---------------|---------------|
| iceCandidate | String | | Yes | IceCandidate 참조 | 1.x | |


## SERVER_TO_PEER_BROADCAST_ICE_CANDIDATE 
* 시그널링 서버가 피어에게서 전달받은 Candidate를 상대에게 브로드캐스팅

| Property |      Type     | Length | Not Null | Description | Introduced at | Deprecated at |
|----------|---------------|--------|----------|-------------|---------------|---------------|
| iceCandidate | String | | Yes | IceCandidate 참조 | 1.x | |


## PEER_TO_SERVER_BYE 
* 사용자의 통화 종료 요청 혹은 앱의 장애로 인한 종료를 요청한다.

| Property |      Type     | Length | Not Null | Description | Introduced at | Deprecated at |
|----------|---------------|--------|----------|-------------|---------------|---------------|
| None | | | | | | |


## SERVER_TO_PEER_BROADCAST_BYE

* 피어로 부터 bye이벤트를 받았을 때 해당 room의 모든 socket으로 bye를 브로드캐스팅 한다. 앱이 해당 이벤트를 받게 되면 즉시 통화가 종료된다.

| Property |      Type     | Length | Not Null | Description | Introduced at | Deprecated at |
|----------|---------------|--------|----------|-------------|---------------|---------------|
| None | | | | | | |


## PEER_TO_SERVER_ERROR 

* 피어(앱)가 catch한 에러로서 서버에 전송된다.

| Property |      Type     | Length | Not Null | Description | Introduced at | Deprecated at |
|----------|---------------|--------|----------|-------------|---------------|---------------|
| code | Integer | 3 | Yes | 에러 상태를 나타내는 3자리 정수 | 1.x | |
| description | String | | Yes | code에 1:1 매칭되는 문자열 | 1.x | |
| message | String | | No | 서버에서 보내는 별도의 메시지 | 1.x | |


## SERVER_TO_PEER_ERROR 

* 서버가 catch한 에러로서 앱에 브로드캐스팅 된다.

| Property |      Type     | Length | Not Null | Description | Introduced at | Deprecated at |
|----------|---------------|--------|----------|-------------|---------------|---------------|
| code | Integer | 3 | Yes | 에러 상태를 나타내는 3자리 정수 | 1.x | |
| description | String | | Yes | code에 1:1 매칭되는 문자열 | 1.x | |
| message | String | | No | 피어에서 보내는 별도의 메시지 | 1.x | |
