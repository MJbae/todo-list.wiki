## 시나리오
첫 팀 프로젝트에 도전한 `TEAM 5`의 todo-list,

둘째주의 빅 이벤트 **치맥 todo** 관리하기!

<br>

## #1 앱을 실행하여 기존에 저장한 todo 목록을 불러온다
### 실행 화면
![1get](https://user-images.githubusercontent.com/72188416/114976598-30d3dd80-9ec1-11eb-85b2-3cb4b0b26c22.gif)

### 내부 구조 (GET)
<img width="750" alt="GET" src="https://user-images.githubusercontent.com/72188416/114978119-bfe1f500-9ec3-11eb-9ce9-9c653cba3f59.png">

- `Main View Controller`가 `Network Model`들을 통해 `Server`의 데이터를 받아서 `Card Manager`를 업데이트한다.
- 그리고 `Card Manager`의 `Notification`을 받은 `ToDo View Controller`들이 각 `Table View`를 업데이트한다.
- (이후 동작들의 Table View 업데이트 방식은 모두 이와 동일하다.)

<br>

## #2 새로운 todo `친목도모 치맥`을 추가한다 
### 실행 화면
![2post](https://user-images.githubusercontent.com/72188416/114976596-303b4700-9ec1-11eb-8fb9-d8e2409139da.gif)

### 내부 구조 (POST)
<img width="750" alt="POST" src="https://user-images.githubusercontent.com/72188416/114978131-c3757c00-9ec3-11eb-9490-2ad68e1cc4a9.png">

- `Add ToDo View Controller`가 `Card Addable`의 인터페이스를 통해 추가할 ToDo를 `Main View Controller`로 전달하면,
- `Main View Controller`는 `Server`에 request를 보내고, reponse를 받으면 `Card Manager`를 업데이트 한다. 

#### Notification
- input: `Card Protocol Object` -> `Main View Controller`
- output: `Card Manager Object` -> 각 `Todo View Controller`


<br>

## #3 `친목도모 치맥`의 카테고리를 이동한다
### 실행 화면
![3put](https://user-images.githubusercontent.com/72188416/114976593-2fa2b080-9ec1-11eb-8110-82951fbee2bd.gif)

### 내부 구조 (PUT)
<img width="750" alt="PUT 최종" src="https://user-images.githubusercontent.com/72188416/114991512-a006fd00-9ed4-11eb-9e4c-3475c5544d2c.png">

- 드롭하는 카테고리의 `Drop Delegate`가 `Main View Controller`에 `Notification`을 보내면 `Main View Controller`가 PUT request를 보낸다.
- response를 받으면 `Main View Controller`는 전체 `Table View`를 업데이트하도록 `Card Manager`의 메소드를 실행한다.

<br>

## #4 `친목도모 치맥`과 `어색한 스크럼` todo를 삭제한다
### 실행 화면
![4delete](https://user-images.githubusercontent.com/72188416/114976591-2f0a1a00-9ec1-11eb-92fb-b214e4afc73e.gif)

### 내부 구조 (DELETE)
<img width="750" alt="DELETE" src="https://user-images.githubusercontent.com/72188416/114979817-7cd55100-9ec6-11eb-9981-f0f162e8d2d4.png">

- 삭제하려는 카드의 `Delegate`가 `Main View Controller`에게 `Noticitation`을 보내면, `Main View Controller`는 DELETE request를 보낸다. 
- reponse가 오면 `Card Manager`의 삭제 메소드를 호출한다.

<br>

## #5 실행 후의 동작 history를 확인한다 
### 실행 화면
![5history](https://user-images.githubusercontent.com/72188416/114976578-29accf80-9ec1-11eb-9522-fed8cd3acd08.gif)

### 내부 구조
<img width="750" alt="Side Menu" src="https://user-images.githubusercontent.com/72188416/114980838-0afe0700-9ec8-11eb-9a6b-dd23b4fcf15e.png">

- Main View Controller에서 동작이 발생하면 Task Manager를 업데이트한다. 
- Side Menu는 TaskFindable 인터페이스를 통해 DataSource에게 Task 정보를 넘기고, View에 표시하게 된다. 

<br>


## 행복한 마무리 😁🍻😁🍗
<img width="750" alt="ㅋㅋㅋㅋ" src="https://user-images.githubusercontent.com/72188416/114982840-e5bec800-9eca-11eb-8b1b-da51344224c5.png">