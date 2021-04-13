# TO-DO LIST 서비스

## 기능 목록
### 사용자 등록 ✔️
- User
  - name
  - password
  - url (사진)
  - cards (리스트)

### 카드 등록 ✔️
- card
  - title, contents, author(User 객체), status(to-do, doing done), postTime
- number of tasks
 
### 카드 삭제 ✔️

### 카드 수정 ✔️

### 카드 이동 ✔️

### 칼럼 별 최신순으로 정렬 ✔️

### 메뉴(활동 기록)


### API 구조

* category

``` Json
[
    {"todo": [
              { 
                  "title": "오늘의 할일",
                  "contents": "안녕하세요",
                  "user": {
                           "name": "min",
                           "profileUrl":"https:image-string-dfsd.jpg"
                  },
                  "postTime" : "2021-04-09 02:17:38" 
              },
              {
                  "title": "오늘의 할일2",
                  "contents": "안녕하세요2",
                  "user": {
                           "name": "jane",
                           "profileUrl":"https:image-string-dfsd.jpg"
                  },
                  "postTime" : "2021-04-09 02:17:38" 
              }
    ]}, 
    {"doing": [
              { 
                  "title": "오늘의 할일3",
                  "contents": "안녕하세요3",
                  "user": {
                           "name": "lia",
                           "profileUrl":"https:image-string-dfsd.jpg"
                  },
                  "postTime" : "2021-04-09 02:17" 
              }
    ]}, 
    {"done": [card]}
]
```

* history (이 부분은 고민을 해보기로~ 아직 결정이 되지 않음.)

``` Json
[{ 
          "card" :{              
                    "title": "오늘의 할일",
                    "contents": "안녕하세요",
                    "user": {
                                "name": "min",
                                "profileUrl":"https:image-string-dfsd.jpg"
                             },
                     "postTime" : "2021-04-09 02:17" 
                   },
          "action" : "update"
          "actionTime" : "2021-04-12 02:17" 
}]  
```