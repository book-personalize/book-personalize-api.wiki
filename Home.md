Welcome to the book-personalize-api wiki!


### 신규 책 등록시 필요한 책 정보 검색 API
#### GET /book/search?query=

_input_

| Parameter | Type    | Required | Description                                 |
| --------- | ------- | -------- | ------------------------------------------- |
| start     | Integer |          | 리스트의 offset 입니다. `default: 1`            |
| count     | Integer |          | 응답받을 아이템의 갯수입니다. `default: 10`         |
| qeury     | String  |          | 책 제목                                       |