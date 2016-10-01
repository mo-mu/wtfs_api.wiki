# Tables

## Questions

    | id | q | created_at
--- | --- | --- | ---
    | PK | 질문 텍스트 | 생성 시간
datatype | int | string | date
NULL | | | |
Auto_increment | true |
* unique key: (id)

## Users

    | id | email | password | uuid
--- | --- | --- | --- | ---
    | PK | 이메일 | 비밀번호 | uuid
datatype | int | string | string | string
NULL | | true | true | 
Auto_increment | true |
* unique key: (id), (email), (uuid)

## Answer

    | id | question_id | user_id | a | created_at
--- | --- | --- | --- | --- | ---
    | PK | Question id | User id | 답변 텍스트 | 답변 시간
datatype | int | int | int | string | date
NULL | | | | | |
Auto_increment | true |
* unique key: (id), (question_id, user_id, created_at)