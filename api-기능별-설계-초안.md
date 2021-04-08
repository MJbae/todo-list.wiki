### rest api 설계 방법

- 리소스 식별, URI 계층 구조 활용



### 카드(To-Do-List)

| 기능           | HTTP 메서드 | URI             |
| -------------- | ----------- | --------------- |
| 카드 전체 조회 | GET         | /todo/cards     |
| 카드 추가      | GET         | /todo/card      |
| 카드 수정      | UPDATE      | /todo/card/{id} |
| 카드 삭제      | DELETE      | /todo/card/{id} |



### 상태(To-Do-Status)

| 기능            | HTTP 메서드 | URI                |
| --------------- | ----------- | ------------------ |
| To Do 상태 수정 | UPDATE      | /status/todo/{id}  |
| Doing 상태 수정 | UPDATE      | /status/doing/{id} |
| Done 상태 수정  | UPDATE      | /status/done/{id}  |

