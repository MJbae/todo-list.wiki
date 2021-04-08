## [rest api 설계 가이드](https://sanghaklee.tistory.com/57)

### 2. URL Rule
- 리소스 식별, URI 계층 구조 활용
- _(underbar) 대신 -(dash) 사용하기
- 소문자 사용하기
- 행위(method)는 URL에 포함하지 않는다.
- 컨트롤 자원을 의미하는 UR 예외적으로 동사를 허용한다.


### 카드(To-Do-List)

| 기능           | HTTP 메서드 | URI             |
| -------------- | ----------- | --------------- |
| 카드 전체 조회 | GET         | /todo/cards     |
| 카드 추가      | POST         | /todo/card      |
| 카드 수정      | UPDATE      | /todo/card/{id} |
| 카드 삭제      | DELETE      | /todo/card/{id} |



### 상태(To-Do-Status)

| 기능            | HTTP 메서드 | URI                |
| --------------- | ----------- | ------------------ |
| To Do 상태 수정 | UPDATE      | /status/todo/{id}  |
| Doing 상태 수정 | UPDATE      | /status/doing/{id} |
| Done 상태 수정  | UPDATE      | /status/done/{id}  |

