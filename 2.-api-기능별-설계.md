### rest api 설계 방법

- 리소스 식별, URI 계층 구조 활용



### 카드(To-Do-List)

| 기능           | HTTP 메서드 | URI         |
| -------------- | ----------- | ----------- |
| 카드 전체 조회 | GET         | /todos      |
| 카드 조회      | GET         | /todos/{id} |
| 카드 추가      | POST        | /todos      |
| 카드 수정      | PUT         | /todos/{id} |
| 카드 삭제      | DELETE      | /todos/{id} |



### 상태(To-Do-Status)

| 기능            | HTTP 메서드 | URI                |
| --------------- | ----------- | ------------------ |
| To Do 상태 수정 | PUT         | /status/{id}/todo  |
| Doing 상태 수정 | PUT         | /status/{id}/doing |
| Done 상태 수정  | PUT         | /status/{id}/done  |

- [ ] URI(todo/doing/done)을 어떻게 작성할지에 대해서 고민해보기