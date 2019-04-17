본 문서는 WebRTC-Android 2.0 다자간 통화를 위한 스펙 초안입니다.

편의를 위해 3자 통화를 가정하며 

3개의 클라이언트를 각각 A1, A2, A3로

Payload상의 3개의 클라이언트 uuid를 a1, a2, a3으로 작성합니다.

a1, a2, a3은 device token에 매핑된 서비스 유니크한 아이디값을 의미하며 별도의 데이터베이스에 의해 관리됩니다.

최초의 통화 발신자를 A1으로 하며 A1이 A2에 최초 통화 연결을 시도합니다.

이후 임의의 통화 참여자(A1 혹은 A2)가 A3에 통화 연결 시도를 하는것을 가정합니다.


## CREATE_ROOM
* A1이 A2에 통화 연결을 시도하기 전(dial 이벤트 직전) 시그널링 서버에 본인의 정보와 함께 특정 이름의 room을 생성 요청
* 이후 room 및 a1정보는 시그널링 서버 상의 A1객체에 매핑되며 별도의 payload를 필요로 하지 않는다.

| Property |      Type     | Length | Not Null | Description | Introduced at | Deprecated at |
|----------|---------------|--------|----------|-------------|---------------|---------------|
| room |  String |  | Yes | 통화를 위한 room정보를 담고있는 uuid포멧의 문자열 | 2.0 | |
| callerId |  String |  | Yes | 최초 통화 발신자의 uuid포멧의 문자열(=a1) | 2.0 | |

## DIAL
* dial 이벤트에서 Caller가 시그널링 서버로 전달하는 메시지 payload
* 이벤트 루프에 의해 이미 room이 만들어진 상태에서 통화 상대(A2 혹은 A3)에 통화 연결 요청
* 상대방에 대한 정보는 REST로 제공되어 앱에서 연락처 형태로 보관되고있는 사용자 uuid이다.
* create room이벤트에서 만들어진 room이 추가적으로 상대방에 전달된다.

| Property |      Type     | Length | Not Null | Description | Introduced at | Deprecated at |
|----------|---------------|--------|----------|-------------|---------------|---------------|
| deviceToken |  String |  | Yes | FCM 요청을 위한 통화 상대의 device token | 1.x | 2.0 |
| calleeId |  String |  | Yes | 통화 수신자의 uuid포멧의 문자열(=a2 or a3) | 2.0 | |


## DIAL 이벤트의 FCM payload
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
* 상대 device token은 dial이벤트의 calleeId를 이용하여 데이터베이스에서 가져온다.

| Property |      Type     | Length | Not Null | Description | Introduced at | Deprecated at |
|----------|---------------|--------|----------|-------------|---------------|---------------|
| room |  String |  | Yes | 통화를 위한 room 정보를 담고있는 uuid포멧의 문자열 | 1.x | |
| caller > tel | string | | Yes | 통화 수신자의 uuid포멧의 문자열(=a1 or a2) | 1.x | |


## AWAKEN
* FCM에 의해 깨어난 Callee가 시그널링 서버와 연결하면서 보내는 payload

| Property |      Type     | Length | Not Null | Description | Introduced at | Deprecated at |
|----------|---------------|--------|----------|-------------|---------------|---------------|
| room |  string |  | Yes | FCM에 의해 전달받은 room 이름 (UUID) | 1.x | |
| calleeId |  String |  | Yes | 통화 송신자의 uuid포멧의 문자열(=a2 or a3) | 2.0 | |

## CREATED 
* 시그널링 서버가 caller에게 ACK
* 상대가 성공적으로 푸시 알림을 받았음을 알 수 있다.
* 대상 callee를 제외한 기존 통화자에게 브로드캐스팅

| Property |      Type     | Length | Not Null | Description | Introduced at | Deprecated at |
|----------|---------------|--------|----------|-------------|---------------|---------------|
| calleeId |  String |  | Yes | 통화 수신자의 uuid포멧의 문자열(=a2 or a3) | 2.0 | |


## ACCEPT
* Callee(a2 or a3)가 시그널링 서버에 통화 연결을 승인함을 알림.
* callee의 SDP정보를 함께 전송(Offer)

| Property |      Type     | Length | Not Null | Description | Introduced at | Deprecated at |
|----------|---------------|--------|----------|-------------|---------------|---------------|
| sdp | String | | Yes | SDP(Session Description Protocol) 참조 | 2.0 | |
| (sender) | String | | No | 시그널링 서버에서 해당 값 추가 | 2.0 | |
| (receiver) | String | | No | 브로드캐스팅으로 인해 무시 | 2.0 | |

## REJECT
* Callee가 시그널링 서버에 통화 연결을 거절함을 알림.

| Property |      Type     | Length | Not Null | Description | Introduced at | Deprecated at |
|----------|---------------|--------|----------|-------------|---------------|---------------|
| receiver | String | | Yes | 통화를 요청한 유저의 uuid포멧의 문자열(=a1 or a2) | 2.0 | |

## NOTIFY_REJECT
* 시그널링 서버가 송신자에게 통화 연결이 거절됨을 알림.
* 통화 송신자에게 유니캐스트

| Property |      Type     | Length | Not Null | Description | Introduced at | Deprecated at |
|----------|---------------|--------|----------|-------------|---------------|---------------|
| sender | String | | Yes | 통화를 거절한 유저의 uuid포멧의 문자열(=a2 or a3) | 2.0 | |
| receiver | String | | Yes | 통화를 요청한 유저의 uuid포멧의 문자열(=a1 or a2) | 2.0 | |


## RELAY_OFFER
* accept에 의해 전달받은 sdp를 sender를 제외한 상대에 브로드캐스팅
* Offer에 대해 callee로 보내는 페이로드는 다음과 같다.

| Property |      Type     | Length | Not Null | Description | Introduced at | Deprecated at |
|----------|---------------|--------|----------|-------------|---------------|---------------|
| sdp | String | | Yes | SDP(Session Description Protocol) 참조 | 1.x | |
| sender |  String | | Yes | 통화 수신자의 uuid포멧의 문자열(=a2 or a3) | 2.0 | |
| (receiver) | String | | No | 브로드캐스팅으로 인해 무시된다. | 2.0 | |


## SEND_ANSWER
* sdp를 받은 통화 당사자가 sdp에 대한 answer를 시그널링 서버에 전송

| Property |      Type     | Length | Not Null | Description | Introduced at | Deprecated at |
|----------|---------------|--------|----------|-------------|---------------|---------------|
| sdp | String | | Yes | SDP(Session Description Protocol) 참조 | 1.x | |
| (sender) | String | | No | 클라이언트에서 null값으로 전송한다. | 2.0 | |
| receiver | String | | No | 통화 수신자의 uuid포멧의 문자열(=a2 or a3) | 2.0 | |

## RELAY_ANSWER
* answer를 offer 전송자에 유니캐스트
* RELAY_OFFER에 대해 클라이언트에서 처리하는 과정이 같기 때문에 동일한 이벤트로 처리한다.

| Property |      Type     | Length | Not Null | Description | Introduced at | Deprecated at |
|----------|---------------|--------|----------|-------------|---------------|---------------|
| sdp | String | | Yes | SDP(Session Description Protocol) 참조 | 1.x | |
| sender |  String |  | Yes | 통화 송신자의 uuid포멧의 문자열(=a1 or a2) | 2.0 | |
| receiver |  String |  | Yes | 통화 수신자의 uuid포멧의 문자열(=a2 or a3) | 2.0 | |

## SEND_ICE_CANDIDATE
* 피어의 ICECandidate 를  시그널링 서버로 전송.

| Property |      Type     | Length | Not Null | Description | Introduced at | Deprecated at |
|----------|---------------|--------|----------|-------------|---------------|---------------|
| iceCandidate | String | | Yes | IceCandidate 참조 | 1.x | |
| (sender) | String | | No | 시그널링 서버에서 해당 값 추가 | 2.0 | |
| receiver |  String |  | Yes | 통화 수신자의 uuid 포멧의 문자열 | 2.0 | |


## RELAY_ICE_CANDIDATE
* 시그널링 서버가 피어에게서 전달받은 Candidate를 상대에게 브로드캐스팅

| Property |      Type     | Length | Not Null | Description | Introduced at | Deprecated at |
|----------|---------------|--------|----------|-------------|---------------|---------------|
| iceCandidate | String | | Yes | IceCandidate 참조 | 1.x | |
| sender |  String |  | Yes | 통화 송신자의 uuid 포멧의 문자열 | 2.0 | |
| receiver |  String |  | Yes | 통화 수신자의 uuid 포멧의 문자열 | 2.0 | |


## END_OF_CALL
* 사용자의 통화 종료 요청 혹은 앱의 장애로 인한 종료를 요청한다.

| Property |      Type     | Length | Not Null | Description | Introduced at | Deprecated at |
|----------|---------------|--------|----------|-------------|---------------|---------------|
| None | | | | | | |


## NOTIFY_END_OF_CALL
* 피어로 부터 bye이벤트를 받았을 때 해당 room의 모든 socket으로 bye를 브로드캐스팅 한다.
* sender는 브로드캐스팅에서 제외한다.

| Property |      Type     | Length | Not Null | Description | Introduced at | Deprecated at |
|----------|---------------|--------|----------|-------------|---------------|---------------|
| sender |  String |  | Yes | bye 이벤트 송신자의 uuid 포멧의 문자열 | 2.0 | |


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
