### 각 클라이언트의 이벤트 리스너 목록
* caller
```
NOTIFY_REJECT
RELAY_ANSWER
RELAY_OFFER
RELAY_ICE_CANDIDATE
NOTIFY_END_OF_CALL
SERVER_TO_PEER_ERROR
```

* callee
```
NOTIFY_REJECT
RELAY_ANSWER
RELAY_OFFER
RELAY_ICE_CANDIDATE
NOTIFY_END_OF_CALL
SERVER_TO_PEER_ERROR
```

### 메시지 시퀀스
* caller
```
CREATE_ROOM
{
"callerId": "fake callerId",
"room": "fake room"
}
```

* caller
```
DIAL
{
"calleeId": "fake calleeId",
"skipNotification": true
}
```

* callee
```
AWAKEN
{
"callerId": "fake callerId",
"calleeId": "fake calleeId",
"room": "fake room"
}
```

* callee
```
ACCEPT
{
"sdp": "fake offer"
}
```

* caller
```
ANSWER
{
"sdp": "fake answer",
"receiver": "fake calleeId"
}
```

* caller
```
SEND_ICE_CANDIDATE
{
"iceCandidate": "fake ice from caller",
"receiver": "fake calleeId"
}
```

* callee
```
SEND_ICE_CANDIDATE
{
"iceCandidate": "fake ice from callee",
"receiver": "fake callerId"
}
```

* caller
```
END_OF_CALL
{
}
```

* callee
```
END_OF_CALL
{
}
```

## 결과 로그
```javascript
  // server initialization
  socket.io:server initializing namespace / +0ms
  socket.io:server creating http server and binding to 3000 +3ms
  socket.io-parser encoding packet {"type":0,"nsp":"/"} +0ms
  socket.io-parser encoded {"type":0,"nsp":"/"} as 0 +1ms
  socket.io:server creating engine.io instance with opts {"path":"/socket.io","initialPacket":["0"]} +6ms
  socket.io:server attaching client serving req handler +9ms
{"level":30,"time":1555758948002,"pid":21537,"hostname":"shooes-15UD480-KX70K","msg":"server started at port 3000","v":1}
  
  // caller connects to server
  engine intercepting request for path "/socket.io/" +0ms
  engine handling "GET" http request "/socket.io/?EIO=3&transport=polling&t=MewTa4J" +1ms
  engine handshaking client "mtRGsv-IVinegw08AAAA" +2ms
  socket.io:server incoming connection with id mtRGsv-IVinegw08AAAA +42s
  socket.io:client connecting to namespace / +0ms
  socket.io:namespace adding socket to nsp / +0ms
  socket.io:socket socket connected - writing packet +0ms
  socket.io:socket joining room mtRGsv-IVinegw08AAAA +0ms
  socket.io:socket packet already sent in initial handshake +0ms
  socket.io:socket joined room mtRGsv-IVinegw08AAAA +1ms
  engine upgrading existing transport +24ms
  engine intercepting request for path "/socket.io/" +4ms
  engine handling "GET" http request "/socket.io/?EIO=3&transport=polling&t=MewTa4r&sid=mtRGsv-IVinegw08AAAA" +0ms
  engine setting new request for existing client +0ms

  // callee connects to server
  engine intercepting request for path "/socket.io/" +2s
  engine handling "GET" http request "/socket.io/?EIO=3&transport=polling&t=MewTaUS" +0ms
  engine handshaking client "9Z5WlINmX9jMAqP1AAAB" +0ms
  socket.io:server incoming connection with id 9Z5WlINmX9jMAqP1AAAB +2s
  socket.io:client connecting to namespace / +2s
  socket.io:namespace adding socket to nsp / +2s
  socket.io:socket socket connected - writing packet +2s
  socket.io:socket joining room 9Z5WlINmX9jMAqP1AAAB +0ms
  socket.io:socket packet already sent in initial handshake +1ms
  socket.io:socket joined room 9Z5WlINmX9jMAqP1AAAB +0ms
  engine upgrading existing transport +35ms
  engine intercepting request for path "/socket.io/" +6ms
  engine handling "GET" http request "/socket.io/?EIO=3&transport=polling&t=MewTaV5&sid=9Z5WlINmX9jMAqP1AAAB" +0ms
  engine setting new request for existing client +1ms

  // [CREATE_ROOM] create room from caller
  socket.io-parser decoded 2["CREATE_ROOM",{"callerId":"fake callerId","room":"fake room"}] as {"type":2,"nsp":"/","data":["CREATE_ROOM",{"callerId":"fake callerId","room":"fake room"}]} +1m
  socket.io:socket got packet {"type":2,"nsp":"/","data":["CREATE_ROOM",{"callerId":"fake callerId","room":"fake room"}]} +39s
  socket.io:socket emitting event ["CREATE_ROOM",{"callerId":"fake callerId","room":"fake room"}] +0ms
  socket.io:socket dispatching an event ["CREATE_ROOM",{"callerId":"fake callerId","room":"fake room"}] +1ms
  socket.io:socket joining room fake room,user:fake callerId +5ms
  socket.io:socket joined room fake room,user:fake callerId +0ms
  socket.io-parser decoded 2["DIAL",{"calleeId":"fake calleeId","skipNotification":true}] as {"type":2,"nsp":"/","data":["DIAL",{"calleeId":"fake calleeId","skipNotification":true}]} +5s
  socket.io:socket got packet {"type":2,"nsp":"/","data":["DIAL",{"calleeId":"fake calleeId","skipNotification":true}]} +5s

  // [DIAL] dial from caller
  socket.io:socket emitting event ["DIAL",{"calleeId":"fake calleeId","skipNotification":true}] +0ms
  socket.io:socket dispatching an event ["DIAL",{"calleeId":"fake calleeId","skipNotification":true}] +0ms

  // [AWAKEN] awaken by caller
  socket.io-parser decoded 2["AWAKEN",{"callerId":"fake callerId","calleeId":"fake calleeId","room":"fake room"}] as {"type":2,"nsp":"/","data":["AWAKEN",{"callerId":"fake callerId","calleeId":"fake calleeId","room":"fake room"}]} +6s
  socket.io:socket got packet {"type":2,"nsp":"/","data":["AWAKEN",{"callerId":"fake callerId","calleeId":"fake calleeId","room":"fake room"}]} +6s
  socket.io:socket emitting event ["AWAKEN",{"callerId":"fake callerId","calleeId":"fake calleeId","room":"fake room"}] +0ms
  socket.io:socket dispatching an event ["AWAKEN",{"callerId":"fake callerId","calleeId":"fake calleeId","room":"fake room"}] +0ms

  // [ACCEPT] callee accepts to call -> [RELAY_OFFER]
  socket.io-parser decoded 2["ACCEPT",{"sdp":"fake offer"}] as {"type":2,"nsp":"/","data":["ACCEPT",{"sdp":"fake offer"}]} +9s
  socket.io:socket got packet {"type":2,"nsp":"/","data":["ACCEPT",{"sdp":"fake offer"}]} +9s
  socket.io:socket emitting event ["ACCEPT",{"sdp":"fake offer"}] +0ms
  socket.io:socket dispatching an event ["ACCEPT",{"sdp":"fake offer"}] +0ms
  socket.io:socket joining room fake room,user:fake calleeId +1ms
  socket.io-parser encoding packet {"type":2,"data":["RELAY_OFFER",{"sender":"fake calleeId","sdp":"fake offer"}],"nsp":"/"} +4ms
  socket.io-parser encoded {"type":2,"data":["RELAY_OFFER",{"sender":"fake calleeId","sdp":"fake offer"}],"nsp":"/"} as 2["RELAY_OFFER",{"sender":"fake calleeId","sdp":"fake offer"}] +1ms
  socket.io:client writing packet ["2[\"RELAY_OFFER\",{\"sender\":\"fake calleeId\",\"sdp\":\"fake offer\"}]"] +59s
  socket.io:socket joined room fake room,user:fake calleeId +6ms

  // [ANSWER] caller answers to callee -> [RELAY_ANSWER]
  socket.io-parser decoded 2["ANSWER",{"sdp":"fake answer","receiver":"fake calleeId"}] as {"type":2,"nsp":"/","data":["ANSWER",{"sdp":"fake answer","receiver":"fake calleeId"}]} +10s
  socket.io:socket got packet {"type":2,"nsp":"/","data":["ANSWER",{"sdp":"fake answer","receiver":"fake calleeId"}]} +10s
  socket.io:socket emitting event ["ANSWER",{"sdp":"fake answer","receiver":"fake calleeId"}] +1ms
  socket.io:socket dispatching an event ["ANSWER",{"sdp":"fake answer","receiver":"fake calleeId"}] +0ms
  socket.io-parser encoding packet {"type":2,"data":["RELAY_ANSWER",{"sdp":"fake answer","sender":"fake callerId"}],"nsp":"/"} +2ms
  socket.io-parser encoded {"type":2,"data":["RELAY_ANSWER",{"sdp":"fake answer","sender":"fake callerId"}],"nsp":"/"} as 2["RELAY_ANSWER",{"sdp":"fake answer","sender":"fake callerId"}] +1ms
  socket.io:client writing packet ["2[\"RELAY_ANSWER\",{\"sdp\":\"fake answer\",\"sender\":\"fake callerId\"}]"] +10s

  // [SEND_ICE_CANDIDATE] caller sends ice candidate to others -> [RELAY_ICE_CANDIDATE]
  socket.io-parser decoded 2["SEND_ICE_CANDIDATE",{"iceCandidate":"fake ice from caller","receiver":"fake calleeId"}] as {"type":2,"nsp":"/","data":["SEND_ICE_CANDIDATE",{"iceCandidate":"fake ice from caller","receiver":"fake calleeId"}]} +12s
  socket.io:socket got packet {"type":2,"nsp":"/","data":["SEND_ICE_CANDIDATE",{"iceCandidate":"fake ice from caller","receiver":"fake calleeId"}]} +12s
  socket.io:socket emitting event ["SEND_ICE_CANDIDATE",{"iceCandidate":"fake ice from caller","receiver":"fake calleeId"}] +0ms
  socket.io:socket dispatching an event ["SEND_ICE_CANDIDATE",{"iceCandidate":"fake ice from caller","receiver":"fake calleeId"}] +0ms
  socket.io-parser encoding packet {"type":2,"data":["RELAY_ICE_CANDIDATE",{"iceCandidate":"fake ice from caller","sender":"fake callerId"}],"nsp":"/"} +3ms
  socket.io-parser encoded {"type":2,"data":["RELAY_ICE_CANDIDATE",{"iceCandidate":"fake ice from caller","sender":"fake callerId"}],"nsp":"/"} as 2["RELAY_ICE_CANDIDATE",{"iceCandidate":"fake ice from caller","sender":"fake callerId"}] +0ms
  socket.io:client writing packet ["2[\"RELAY_ICE_CANDIDATE\",{\"iceCandidate\":\"fake ice from caller\",\"sender\":\"fake callerId\"}]"] +12s

  // [SEND_ICE_CANDIDATE] callee sends ice candidate to others -> [RELAY_ICE_CANDIDATE]
  socket.io-parser decoded 2["SEND_ICE_CANDIDATE",{"iceCandidate":"fake ice from callee","receiver":"fake callerId"}] as {"type":2,"nsp":"/","data":["SEND_ICE_CANDIDATE",{"iceCandidate":"fake ice from callee","receiver":"fake callerId"}]} +6s
  socket.io:socket got packet {"type":2,"nsp":"/","data":["SEND_ICE_CANDIDATE",{"iceCandidate":"fake ice from callee","receiver":"fake callerId"}]} +6s
  socket.io:socket emitting event ["SEND_ICE_CANDIDATE",{"iceCandidate":"fake ice from callee","receiver":"fake callerId"}] +0ms
  socket.io:socket dispatching an event ["SEND_ICE_CANDIDATE",{"iceCandidate":"fake ice from callee","receiver":"fake callerId"}] +0ms
  socket.io-parser encoding packet {"type":2,"data":["RELAY_ICE_CANDIDATE",{"iceCandidate":"fake ice from callee","sender":"fake calleeId"}],"nsp":"/"} +2ms
  socket.io-parser encoded {"type":2,"data":["RELAY_ICE_CANDIDATE",{"iceCandidate":"fake ice from callee","sender":"fake calleeId"}],"nsp":"/"} as 2["RELAY_ICE_CANDIDATE",{"iceCandidate":"fake ice from callee","sender":"fake calleeId"}] +0ms
  socket.io:client writing packet ["2[\"RELAY_ICE_CANDIDATE\",{\"iceCandidate\":\"fake ice from callee\",\"sender\":\"fake calleeId\"}]"] +6s

  // [END_OF_CALL] caller notifies the end of calling to others in the room -> [NOTIFY_END_OF_CALL]
  socket.io-parser decoded 2["END_OF_CALL",{}] as {"type":2,"nsp":"/","data":["END_OF_CALL",{}]} +10s
  socket.io:socket got packet {"type":2,"nsp":"/","data":["END_OF_CALL",{}]} +10s
  socket.io:socket emitting event ["END_OF_CALL",{}] +0ms
  socket.io:socket dispatching an event ["END_OF_CALL",{}] +0ms
  socket.io-parser encoding packet {"type":2,"data":["NOTIFY_END_OF_CALL",{"sender":"fake callerId"}],"nsp":"/"} +2ms
  socket.io-parser encoded {"type":2,"data":["NOTIFY_END_OF_CALL",{"sender":"fake callerId"}],"nsp":"/"} as 2["NOTIFY_END_OF_CALL",{"sender":"fake callerId"}] +0ms
  socket.io:client writing packet ["2[\"NOTIFY_END_OF_CALL\",{\"sender\":\"fake callerId\"}]"] +10s
  socket.io:socket leave room fake room,user:fake callerId +2ms
  socket.io:socket left room fake room,user:fake callerId +1ms

  // [END_OF_CALL] callee notifies the end of calling to others in the room -> [NOTIFY_END_OF_CALL]
  socket.io-parser decoded 2["END_OF_CALL",{}] as {"type":2,"nsp":"/","data":["END_OF_CALL",{}]} +9s
  socket.io:socket got packet {"type":2,"nsp":"/","data":["END_OF_CALL",{}]} +9s
  socket.io:socket emitting event ["END_OF_CALL",{}] +0ms
  socket.io:socket dispatching an event ["END_OF_CALL",{}] +0ms
  socket.io-parser encoding packet {"type":2,"data":["NOTIFY_END_OF_CALL",{"sender":"fake calleeId"}],"nsp":"/"} +2ms
  socket.io-parser encoded {"type":2,"data":["NOTIFY_END_OF_CALL",{"sender":"fake calleeId"}],"nsp":"/"} as 2["NOTIFY_END_OF_CALL",{"sender":"fake calleeId"}] +0ms
  socket.io:client writing packet ["2[\"NOTIFY_END_OF_CALL\",{\"sender\":\"fake calleeId\"}]"] +9s
  socket.io:socket leave room fake room,user:fake calleeId +1ms
  socket.io:socket left room fake room,user:fake calleeId +1ms

```