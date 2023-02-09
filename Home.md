<br>

# 해야 할 것

## BOARD

## USER

## ADMIN

## CHAT


# 진행 된 것.

* 팀 회의

    - DB schema 설계
    - BE Model 구현
    - Table 생성
    - Rest API router path 설계

<br><br><br><br>
## DB Schema
![image](https://user-images.githubusercontent.com/112533540/215982683-7de918b5-2259-4241-b749-83b6c2d3f5cc.png)

## ROUTING PATH

###  - Front -

**Index**
```
path : "GET /"          MainPage
path : "GET /socket"    채팅방 입장
path : "USE /user"      유저 관련 요청 라우터 실행 라우터
path : "USE /board"     보드 관련 요청 라우터 실행 라우터
```
<br><br>
**User**
```
path: "GET /signup"     회원가입 페이지 렌더 라우터
path: "POST /signup"    회원가입 요청/ 완료후 welcome page redirect
path: "GET /welcome"    회원가입 후 웰컴 페이지 렌더 라우터. 회원(아이디 닉네임 이름 등) 표시
path: "GET /signin"     로그인 페이지 렌더 라우터
path: "GET /profile"    회원프로필 페이지 렌더 라우터
path: "GET /modify"     회원정보 수정 페이지 렌더 라우터
path: "POST /modify"    회원정보 수정 요청
```
<br><br>

**Board**
```
path: "GET /:id"        블로그 메인 페이지 렌더/ id는 내 블로그 이름
path: "GET /:id/:idx"   블로그 글 불러오기 / idx는 글의 번호
path: "POST /"          글 작성 라우터
path: "PUT /:id/:idx"   글 수정 라우터
path: "DELETE /:id/:idx 글 삭제 라우터

path: "POST /:id/:idx/comment"        댓글 작성 라우터
path: "PUT /:id/:idx/comment/:cid"    댓글 수정 라우터/ cid: 댓글 번호
path: "DELETE /:id/:idx/comment/:cid" 댓글 삭제 라우터

path: "POST /:id/:idx/liked"           좋아요 증감 라우터/ 한번더 클릭시 좋아요 취소
```
<br><br><br>

### - BACK -

**Index**
```
path: "USE /users"    user라우터 실행 라우터
path: "USE /auths"    auth라우터 실행 라우터
path: "USE /boards"   board라우터 실행 라우터
```

<br><br>

**User**
```
path: "POST /"                유저 회원가입 
path: "POST /usercheck"       유저 가입시 중복가입 확인 
path: "GET /me"               유저 프로필 정보 조회
path: "PUT /"                 유저 회원정보 수정
path: "/single"               프로필 사진 업로드 라우터
```
<br><br>

**Board**
```
path: "GET /"                      전체 게시글 GET 라우터
path: "GET /:id"                   하나 게시글 GET 라우터/ id는 게시글id
path: "POST /"                     게시글 작성 POST 라우터
path: "POST /array"                게시글 사진 업로드 라우터

path: "PUT /:id"                   하나 게시글 수정 라우터
path: "DELETE /:id"                게시글 삭제 라우터

path: "POST /:id/comment"          댓글 작성 라우터
path: "PUT /:id/comment/:idx"      댓글 수정 라우터
path: "DELETE /:id/comment/:idx"   댓글 삭제 라우터

path: "POST /:id/likes"            좋아요 증가 라우터
path: "DELETE /:id/likes"          좋아요 감소 라우터 ( 좋아요 다시 누를시 취소/ 좋아요가 이미 있다면 Delete로 요청이 옴. )
```
<br><br>

**auth**
```
path: "POST /"     로그인 요청 라우터
```

## 현재 진행 단계
**김주형**

    - 유저 & 보드 백엔드 완료
    - index, signin, signup 페이지 html & css 초안 완성
    - 유저 백엔드 연결 완료
    - 현재 소셜 로그인 작업 중


**박경철**
* 작업 내용
    - board 게시판 write , modify , view 페이지 구상
    - write 페이지  에디터 쓰려다가 오류, 실패 > 비슷하게 다시 구현
    - hashtag 하나씩 div 만들어주는것, 잘못 입력시 클릭 하면 사라지게 만드는 것 
    - 글쓰기 post 요청 까지 
    - img 파일 넣기 > 미리보기까지 완료
* 해야 할 것 
    - commet front 구현 (js)
    - kakao api 공부
    - 


**이세욱**
* 작업 내용
    - profile, profile 수정 page 제작 > 중단
    - socket.io를 사용한 채팅 기능 구현 전체 채팅 구현
    - chat html에 현재 참여중 유저, 유저수, 귓속말 하기위한 유저 선택, 값 넘기기

* 구현 중인 것.
    - 귓속말할 유저의 소켓id를 활용하여 emit하기.
    - kakao login API 구현.

--------------------------------------------------------------
2/8 (수)

**김주형**
  - 메인페이지 정렬 기능 추가, 유저에 관한 작업은 거의 끝마쳤습니다
  - 현재 블로그 라우터 & 프론트 작업중, 블로그 보관함과 카테고리 기능도 다시 구상중입니다

**박경철**
  - 게시판 CRU 까지 완료 // view page 댓글 부분 Component 방식 구상중
  - 업데이트 시 해시태그 미적용 부분 해결중
  - 게시글 최신순, 조회순, 좋아요순 불러오기 구상중

**이세욱**
 - kakao login, 주소 API 구현완료
 - 게시글 검색 기능 구현 ( 작성자, 제목, 태그 ) 완료
 - 전체 채팅 귓속말 기능 구현 중. 
 - 어드민 구상중
