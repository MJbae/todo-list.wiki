## API 설계 
### 1) 필요한 API에 대한 URL 설계

[To-Do-List CRUD API](https://www.notion.so/f96a05390fd54c6f9fd71bc54e833cca)

- 각각의 Todo의 상태에 대해 어떻게 수정할 것인지?
- 상태 변화를 API 호출 방식으로 어떻게 처리할 것인지?

### 2) Response 설계

- 카드 전체 조회(GET, /todos)

    → 정상(상태코드, 200 OK)

    ```json
    {
        "status" : "success",
        "data" : {
            "todos" : [
                { "id" : 1 },
                { "id" : 2 },
                { "id" : 3 },
    				]
    		}
    }
    ```

    → 에러

    ```json
    {
        "status" : "error",
        "message" : "Data Not Found",
    }
    ```

- 특정 카드 조회(GET, /todos/{id})

    → 정상(상태코드, 200 OK)

    ```json
    {
        "status" : "success",
        "data" : {
            "todo": { "id" : 1 }
    		}
    }
    ```

- 카드 추가(POST, /todos)

    → 정상(상태코드, 201 Created)

    ```json
    {
        "status" : "success",
        "data" : {
            "todo": { "id" : 4 }
    		}
    }
    ```

    → fail

    ```json
    {
        "status" : "fail",
        "message" : "Invalid ",
        "data" : {
            "todo": { "title" : "A title is required" }
    		}
    }
    ```

- 카드 수정(PUT, /todos/{id})

    → 정상(상태코드, 200 OK)

    ```json
    {
        "status" : "success",
        "data" : {
            "todo": { "id" : 4 }
    		}
    }
    ```

    → 에러

- 카드 삭제(DELETE, /todos/{id})

    → 정상(상태코드, 204 No Content)

    ```json
    {
        "status" : "success",
        "data" : {}
    }
    ```

### 출처
- URL 설계, [https://docs.microsoft.com/ko-kr/azure/architecture/best-practices/api-design](https://docs.microsoft.com/ko-kr/azure/architecture/best-practices/api-design)
- Response Format, [https://github.com/omniti-labs/jsend](https://github.com/omniti-labs/jsend), [https://medium.com/@bojanmajed/standard-json-api-response-format-c6c1aabcaa6d](https://medium.com/@bojanmajed/standard-json-api-response-format-c6c1aabcaa6d)