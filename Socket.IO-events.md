EVENT_DIAL = "dial" : 1번 피어가 시그널링 서버한테 통화 요청

EVENT_CREATED="created" : 시그널링 서버가 다이얼을 보낸 피어에게 ACK

-- Waiting -- 

-- FCM : TimeOUT --

-- FCM 이후 --

EVENT_AWAKEN = "awaken" : 2번 피어가 서버에 연결할 때 보내는 요청(FCM 받아서 꺰)

EVENT_KNOCK = "knock" : 2번 피어가 서버에게 "awaken"을 받았음을 알림

EVENT_ACCEPT = "accept": 2번 피어가 전화를 허락

EVENT_REJECT = "reject" : 2번 피어가 전화를 거부

---

EVENT_READY = "ready" : (accept) : 시그널링 서버가 피어들에게 브로드캐스팅
 
EVENT_SEND_SDP = "ssdp" : 피어가 서버로 SDP 전송

EVENT_RECEIVE_SDP = "rsdp" : 서버가 (브로드캐스팅) SDP 돌려줌
* 이 경우 socket.io의 broadcast가 아닌 in을 사용한다면 자기 자신에게 보내는 것을 막을 수 있습니다.

---

EVENT_SEND_ICE = "sice" : 피어가 서버에게 IceCandidate를 전송

EVENT_RECEIVE_ICE = "rice" : 서버가 (브로드캐스팅) IceCandidate 돌려줌

---

EVENT_BYE ="bye" : 통화 종료 

EVENT_LOG = "log" : 로그

EVENT_SERVER_ERROR = "sever_error" : 서버가 (브로드캐스팅) 에러 전송 //서버가 catch한 에러 (description은 json으로 전달)

EVENT_PEER_ERROR : "peer_error" : 피어가 서버에게 에러 전송 //피어가 catch한 에러 (description은 json으로 전달)