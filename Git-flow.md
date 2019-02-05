#### 해당 위키 페이지는 시그널링 서버에서 사용중인 깃플로우를 정리한 것으로,
#### 추후 팀원간의 협의를 통해 수정될 수 있음을 알립니다.

---

## 0. 용어 정리
* the-boyj: 해당 프로젝트에 대한 팀 레포지토리를 의미합니다.
* my: 해당 프로젝트에 대하여 팀원 개개인이 포크(fork)한 레포지토리를 의미합니다.
* local: 현재 작업중인 PC를 의미합니다.
* master: 즉시 배포 가능한 버전을 의미합니다.
* develop: 개발중인 버전을 의미합니다.
* feature: 이슈와 같이 개개인이 구현해야 할 최소 단위를 의미합니다.
* master, develop, feature의 경우 앞에 레포지토리를 prefix로 사용합니다.  
예를 들어 the-boyj/master는 팀 레포지토리의 즉시 배포 가능한 버전을 의미합니다.
* prefix를 붙이지 않는 경우 local을 의미합니다. (local/master == master)

---

## 1. 기본 설정
0. 팀 레포지토리의 master, develop, feature/* 3가지 규칙에 대하여 프로텍션 설정이 되어있다.  
master의 버전을 1.0.0, develop의 버전을 2.0.0-SNAPSHOT으로 가정한다.
1. 팀 레포지토리를 fork한다.
2. 레포지토리를 clone한 후 팀 레포지토리와 fork한 레포지토리를 remote에 추가한다.
```
git remote add the-boyj https://github.com/the-boyj/signaling-server.git
git remote add my https://github.com/my/signaling-server.git
```
3. (optional) 팀 레포지토리를 master로 머지한다.
```
git checkout master
git pull the-boyj/master
git merge the-boyj/master
```

---

## 2. feature branch 생성
1. zenhub등에서 본인이 개발해야 하는 feature를 확인한다. (issue번호와 제목)
2. 개발해야 할 feature의 기반이 되는 브랜치에서 새로운 feature branch를 만든다.  
(여기서는 master를 기반으로 하며, issue번호는 1, 제목은 helloWorld로 가정한다.)
```
git checkout master
git pull the-boyj/master
git merge the-boyj/master
git checkout -b feature/001-helloWorld
```
3. 새로 생긴 feature 브랜치에 임의의 commit을 추가한다.  
시그널링 서버의 경우 package.json의 버전 정보를 수정하여 커밋한다.
```
git commit -m '[Verbose]Change version to feature/001-helloWorld based on 1.0.0'
```
4. 새로운 커밋을 포함한 feature branch를 the-boyj와 my에 푸시한다.  
기존에 feature/001-helloWorld가 없었으므로 이 푸시는 프로텍션 설정으로부터 자유롭다.
```
git push the-boyj feature/001-helloWorld
git push my feature/001-helloWorld
```

---

## 3. 개발
1. 개개인이 판단하여 유의미한 단위로 commit을 진행하며, 백업의 용도로서 my 레포지토리를 사용할 수 있다.
2. (optional)기반으로 한 master에 새로운 기능이 추가되고, 진행중인 feature가 해당 기능을 필요로 할 경우 merge한다.
```
git checkout feature/001-heloWorld
git pull the-boyj master
git merge the-boyj/master
```

---

## 4. Pull Request
1. 기본적으로 서로 다른 레포지토리간의 pull request는 <b>동일한 이름</b>을 갖는 브랜치로 진행한다.
2. 코드 리뷰 도중 변경 사항이 생기게 되면 local에서 작업 후 my로 푸시하면 자동으로 pull request에 반영된다  
(pull request가 열려있다는 가정)
3. 새로운 변경사항을 my에 푸시하는 과정에 기존 커밋의 reset, amend 커밋이 포함될 경우 --force-with-lease를 사용한다.
```
git reset --hard HEAD^
git commit
git push my feature/001-helloWorld --force-with-lease
```

---

## 5. 이슈의 종료
1. 성공적으로 Pull request가 끝날 경우 the-boyj 레포지토리에는 master, develop, feature/001-helloWorld 브랜치가 존재하게 된다.
2. 깃헙의 파일 편집기능을 이용하여 the-boyj 레포지토리에서 feature/001-helloWorld 브랜치의 버전 변경 커밋을 만든다.  
시그널링 서버의 경우 package.json의 버전 정보를 변경한다.  
해당 feature가 merge되야 하는 버전 명으로 수정한다.  
feature가 develop으로 머지될 경우로 가정하여 다음과 같은 커밋 메시지를 작성한다.  
[Verbose]Change version from feature/001-helloWorld to 2.0.0-SNAPSHOT
3. 위와 같이 작성할 경우 프로텍션이 없는 새로운 임시 브랜치가 생성되고 임시브랜치->feature브랜치로 pull request가 생성된다.
4. 위의 pull request가 통과된 이후 해당 feature브랜치에서 develop 브랜치로의 pull request를 작성하고 merge를 진행한다.

---

## 6. Pull request의 종료와 관련하여.
1. 기본적으로 my -> the-boyj의 pull request의 경우 merge 혹은 rebase를 추천한다.  
(feature의 변경 사항이 생길 수 있기 때문에)
2. feature branch -> develop branch로의 pull request의 경우 rebase를 적극 권장하지만  
[3-2](https://github.com/the-boyj/wiki/wiki/Git-flow#3-%EA%B0%9C%EB%B0%9C)를 수행했을 경우 feature branch와 무관한 커밋들이 많이 추가되므로 Squash and Merge를 적극 추천한다.