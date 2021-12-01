## 2021-12-01 수

### 참석 여부
|O|O|O|O|
|:-----:|:-----:|:-----:|:-----:|
|J081_박가연|J125_오석호|J200_조현정|J212_표석훈|

### 0. 오늘의 한마디

- J081_박가연 : 진짜 거짓말,,,,,,,,,,,,,,이거 몰카지,,,,,,,,
- J125_오석호 : 이틀남았다~~~ 벌써 12월이라고???? 안돼ㅐㅐㅐㅐ
- J200_조현정 : 거짓말,,.,.,.,.,. ,.,. 오늘도 혹시 카....ㄹ....
- J212_표석훈 : 12월...


### 1. 오늘 할 일

- 리팩토링
- 리뷰투게더 리뷰 적용
- 멘토님 리뷰 적용
- 기타 수정사항 프로젝트에 반영하기


### 2. 회의 **내용**

- 리뷰 적용
    - [x]  On/Off `track.stop` 으로
    - [x]  미아핑 Debouncing 처리해보기 (lodash 쓰거나, 아니면 직접..)
    - [x]  React Code Splitting 적용하기
        
        <img src="https://user-images.githubusercontent.com/55688122/144217043-038ffd6c-3a86-4c1d-a6de-3466ecf79541.png" width="400"/>
        <img src="https://user-images.githubusercontent.com/55688122/144217099-678fcc71-a666-422f-bd42-a2605cf89a93.png" width="400"/>
        
        - https://github.com/kesuskim/Front-End-Checklist 참고하기

        <img src="https://user-images.githubusercontent.com/55688122/144217147-33fd1756-9f6f-4df0-bda4-13585687fc7d.png" width="400"/>
        <img src="https://user-images.githubusercontent.com/55688122/144217206-02f76b2e-d828-4ad0-a6d6-3503c8ba8967.png" width="400"/>
        
    - [x]  p2p 과정에서 연결이 안되는 부분 해결

1. 리뷰투게더 리뷰 적용 - 내일 아침
    - [x]  client/src/api/index.ts의 `@src` 수정하기
    - [ ]  client/src/components/room/monitor/index.style.ts 119줄 매직넘버 제거하기
    - [ ]  client/src/components/user-information/modals/NickChangeModal.tsx의 `test` 변수명 변경하기
    - [x]  위와 같은 곳에서 91-93, 97-99, 103-105줄 중복되는 부분 제거하기
    - [ ]  client/src/components/room/monitor/index.tsx 여러 곳에서 구독하는 전역상태를 커스텀 훅으로 추상화하기
    - [x]  위와 같은 곳에서 myVideo, otherVideo 컴포넌트로 분리할 수 있으면 분리하기
    - [ ]  client/src/components/custom/ErrorToast.tsx 초기값으로 초기화 하는 액션 별도로 만들어보기
    - [x]  server/src/controller/user.ts 유효성 검사를 별도의 미들웨어나 함수로 분리해서 처리하기, 메시지들을 상수로 모아두기
    - [x]  server/src/controller/user.ts의 메시지도 상수로 빼서 모이두기
    - [ ]  client/src/utils/request.ts 문자열 비교하는 부분 다시 생각해보기 (별도의 변수로 빼는 것도 고려..!)
    

### 3. 다음 안건

- **발표준비**
- 시연 영상 준비
- [README.md](http://README.md) 수정하기

- CSS 최종 수정
    - [ ]  화상채팅방 참가자 닉네임 `...` 처리
    - [ ]  랭킹 페이지 스타일 개선
        - 등수 두자리 수 때문에 밀리는 거
        - 페이지 구조를 바꿔서 작아지면 다 작아짐...
    - [ ]  로고 사진 크기 변경
- [ ]  session 만료 처리
- [ ]  이미지 변경 시  object storage 내 이전 프로필 사진 삭제
- [ ]  캠 종료시 카메라 작동을 아예 끄는 구조 조금 더 생각해보기
- 리뷰투게더 리뷰 적용 - 내일 아침
    - [ ]  client/src/components/room/monitor/index.style.ts 119줄 매직넘버 제거하기
    - [ ]  client/src/components/user-information/modals/NickChangeModal.tsx의 `test` 변수명 변경하기
    - [ ]  client/src/components/room/monitor/index.tsx 여러 곳에서 구독하는 전역상태를 커스텀 훅으로 추상화하기
    - [ ]  client/src/components/custom/ErrorToast.tsx 초기값으로 초기화 하는 액션 별도로 만들어보기
    - [ ]  client/src/utils/request.ts 문자열 비교하는 부분 다시 생각해보기 (별도의 변수로 빼는 것도 고려..!)
    
- 완벽하지 않은 기능들 기능 점검 혹은 동작하도록 만들기
    - [ ]  로그아웃
    - [ ]  라이어게임
        - [ ]  장르도 같이 알려주기


### 4. 소감

- J081_박가연 :  내일을 위해,,, 일찍 잡니다,,,,
- J125_오석호 :  Cow is going to you
- J200_조현정 : 내일이 끝이네요!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
- J212_표석훈 : 고지가 눈앞에 보이네요... 휴~
