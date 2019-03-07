PEER_TO_SERVER_DIAL : 1번 피어가 시그널링 서버한테 통화 요청

SERVER_TO_PEER_DIAL_ACK : 시그널링 서버가 다이얼을 보낸 피어에게 ACK

-- Waiting -- 

-- FCM : TimeOUT --

-- FCM 이후 --

PEER_TO_SERVER_AWAKEN : 2번 피어가 서버에 연결할 때 보내는 요청(FCM 받아서 꺰)

SERVER_TO_PEER_AWAKEN_ACK : 2번 피어가 서버에게 "awaken"을 받았음을 알림

PEER_TO_SERVER_ACCEPT: 2번 피어가 전화를 허락

PEER_TO_SERVER_REJECT : 2번 피어가 전화를 거부


---

SERVER_TO_PEER_READY : 시그널링 서버가 피어들에게 브로드캐스팅

PEER_TO_SERVER_SEND_SDP : 피어가 서버로 SDP 전송

SERVER_TO_PEER_BROADCAST_SDP : 서버가 (브로드캐스팅) SDP 돌려줌

* 이 경우 socket.io의 broadcast가 아닌 in을 사용한다면 자기 자신에게 보내는 것을 막을 수 있습니다.

---
PEER_TO_SERVER_SEND_ICE_CANDIDATE : 피어가 서버에게 IceCandidate를 전송

SERVER_TO_PEER_BROADCAST_ICE_CANDIDATE : 서버가 (브로드캐스팅) IceCandidate 돌려줌

---
PEER_TO_SERVER_BYE : 피어가 시그널링 서버에게 통화 종료 요청

SERVER_TO_PEER_BROADCAST_BYE: 시그널링 서버가 피어들에게 통화 종료 알림

PEER_TO_SERVER_ERROR : 피어가 서버에게 에러 전송 //피어가 catch한 에러 (description은 json으로 전달)

SERVER_TO_PEER_ERROR : 서버가 (브로드캐스팅) 에러 전송 //서버가 catch한 에러 (description은 json으로 전달)