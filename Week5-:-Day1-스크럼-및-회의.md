## 2021-11-23 월

### 참석 여부
|O|O|O|O|
|:-----:|:-----:|:-----:|:-----:|
|J081_박가연|J125_오석호|J200_조현정|J212_표석훈|


### 0. 오늘의 한마디

- J081_박가연 : 석호 어디니.....
- J125_오석호 :  💥0<-<.. 🥕🥕🥕🥕🥕🥕🥕 살려줘,,,
- J200_조현정 : 왜 2주 남은 거지...,.,.,.,,.,.,. ?
- J212_표석훈 : 오늘 기상송이 머리에서 사라지지 않음... 빙~빙~ 돌아가는~ 회전 목~ 마처럼


### 1. 오늘 할 일

- 석호 드레스코드 정하기
- 지난주 돌아보기
- 버그 해결하기
- 일주일 스프린트 정하기
    - 시간 정하기
    - **[QA 모집합니다](https://www.notion.so/QA-e3b6b45190cf4091b12f81196635c641)** 참고하기
- 테크톡


### 2. 회의 **내용**

- [x]  석호 드레스코드 정하기
    - 크리스마스 느낌
        
        [https://www2.hm.com/ko_kr/productpage.0881345007.html](https://www2.hm.com/ko_kr/productpage.0881345007.html)
        
        [https://www2.hm.com/ko_kr/productpage.0998092003.html](https://www2.hm.com/ko_kr/productpage.0998092003.html)
        
        ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/448373da-b2cc-4082-9efd-e348f2eaf0b9/Untitled.png)
        
        ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/9ad7fe62-46c0-437a-8be8-7211f31e9e1b/Untitled.png)
        
        ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/ed1f4577-c7be-4bb2-97ae-84532fb3f302/Untitled.png)
        
        ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/16cd23f1-8beb-4205-b9e7-8b4c748904ff/Untitled.png)
        
        ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/02a85d15-dae4-4f5e-912e-e987d7880b91/Untitled.png)
        
- [x]  일주일 스프린트 정하기
    - 시간 정하기
        - 임무 부여 (**석훈 = 리팩토링 기계**)
        
        ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/e9c29f47-2710-4c6e-8231-3e02ba91ce6f/Untitled.png)
        
    - **[QA 모집합니다](https://www.notion.so/QA-e3b6b45190cf4091b12f81196635c641)** 참고하기
- [x]  테크톡
- [ ]  ✨모 각 코💨
    - [x]  `석훈`
        - [x]  화상 채팅 방에서 마이크 변경 시 소리 안 나오는 버그 수정
        - [x]  화상 채팅 방의 유연한 URL 접근
        - [x]  화상 채팅 방 들어가기 전 설정에서부터 방장이 방을 닫는 것 적용
        - [x]  시크릿 모드에서 로고가 파란색인 버그 수정
        - [x]  화상 채팅 방의 메뉴 라우팅 최적화
        - [x]  라우팅 컴포넌트를 분리하여 가독성 증가
        - [x]  채팅 메뉴를 켜고 있지 않으면 사용자에게 읽지 않은 채팅 수 제공
        - [x]  프론트 전반적인 코드에서 렌더링을 결정하는 상태들을 최대한 의존성 적게 만듬
        - [x]  물음표 렌더링 `React.memo` 적용
        - [x]  채팅 내역 렌더링 `React.memo` 적용
    - [ ]  `석호`
        - [x]  지난주 사용자 정보창 리팩토링
            - [x]  API 별도분리
            - [x]  모달창 별도분리
        - [ ]  프로필 사진 변경 CSS 및 API 연결
            - [ ]  **TASK** [1-3] 프로필 수정 모달에서 프로필 사진을 변경 할 수 있다.
    - [ ]  `현정`
        - [x]  지난주 사용자 정보창 리팩토링
            - [x]  API 별도분리
            - [x]  모달창 별도분리
        - [ ]  친구 목록 및 친구 요청 CSS 및 API 연결
        - [ ]  **TASK** [4-2] 사용자는 전달 받은 친구 신청을 거절 할 수 있다.
        - [ ]  **TASK** [4-3] 친구신청을 수락하면 해당 유저들은 친구가 된다.
        - [ ]  친구 목록 마이페이지에 출력
            - friendList : 현재친구목록
            - sendFriendList: 보낸 친구목록
            - receiveFriendList: 받은 친구 목록 >> 그대로 전역에서 갖다쓰면됨~~ 👍
    - [ ]  `가연`
        - [x]  친구 디비 api 수정 (transaction 적용)
        - [x]  **TASK** [1-1] 사용자는 게임 탭에서 게임리스트와 설명을 볼 수 있다.
        - 업다운 게임 (1순위)
            - [x]  **TASK** [4-1] 게임을 주최한 사용자에게 1~50까지의 수가 하나 주어지고, 주최자가 아닌 사람들에겐 게임이 시작되었음을 알린다.
            - [x]  **TASK** [4-2] 주최자가 게임 종료를 하면 모두에게서 닫힌다.
            
            >> css 안함
            
- [ ]  버그 해결하기


### 3. 다음 안건

- 이어서 하기


### 4. 소감

- J081_박가연 :  월요일부터 매운맛...........
- J125_오석호 : 와ㅏㅏㅏ 아직 2시가 안됐다구?
- J200_조현정 : 난,,,,,,, 바보야,.,.,.,,.,.,.,.,., 0< - < ,.,.,
- J212_표석훈 : 첫 날 맞아..? 야근 맞아...?

