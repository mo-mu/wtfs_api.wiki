# Tables

## Questions

    | id | q | created_at
--- | --- | --- | ---
    | PK | 질문 텍스트 | 생성 시간
NULL | false | false | false
Auto_increment | true |

## Users

    | id | email | password
--- | --- | --- | ---
    | PK | 이메일 | 비밀번호
NULL | false | true | true
Auto_increment | true |

## Answer

    | id | question_id | user_id | a
--- | --- | --- | --- | ---
    | PK | Question id | User id | 답변 텍스트
NULL | false | false | false | false
Auto_increment | true |