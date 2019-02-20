## user
* 서비스에 등록된 유저들의 정보를 담고있는 json규격의 문서로 다음과 같은 구조를 갖는다.

```javascript
{
  user: {
    <tel 1>: {
      deviceToken: ...,
      name: ...,
      tel: <tel 1>,
    },
    <tel 2>: {
      deviceToken: ...,
      name: ...,
      tel: <tel 2>,
    },
  }
}
```
* 아래의 property는 user 문서 내의 프로퍼티들의 상대적인 위치를 나타낸다.\
ex) 
```
<tel> > deviceToken - user.<tel>.deviceToken
```

| Property |      Type     | Length | Not Null | Description | Introduced at | Deprecated at |
|----------|---------------|--------|----------|-------------|---------------|---------------|
| \<tel\> |  String |  | Yes | 유저에게 부여된 고유 번호 | 1.x | |
| \<tel\> > deviceToken |  String |  | Yes | FCM 요청을 위한 device token | 1.x | |
| \<tel\> > name |  String |  | Yes | 유저명 | 1.x | |
| \<tel\> > tel |  String |  | Yes | \<tel\>과 동일 | 1.x | |


