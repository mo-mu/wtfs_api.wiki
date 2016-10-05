# Tables

* **모든 테이블의 created_at과 updated_at 컬럼은 자동으로 값이 삽입되니까 레코드 추가시 값을 넣지 않아도 됨.**

### Questions

    | id | q | created_at | updated_at
--- | --- | --- | --- | ---
    | PK | 질문 텍스트 
datatype | int | string | datetime | datetime
NULL | | | |
Auto_increment | true |
* primary key: [id]

### Users

    | uuid | email | password | created_at | updated_at
--- | --- | --- | --- | --- | --- 
    | PK | 이메일 | 비밀번호 
datatype | uuid | string | string | datetime | datetime
NULL | | true | true | 
Auto_increment |  |
* primary key: [uuid]
* unique key: [email]

### Answer

    | question_id | user_id | a | created_at | updated_at
--- | --- | --- | --- | --- | ---
    | Question id | User id | 답변 텍스트 | 답변 시간
datatype | int | int | string | date | datetime
NULL | | | | |
Auto_increment |
* primary key: [question_id, user_id, created_at]