# Server 설명

## Web server
### 웹 서버 개발 라이브러리
node js express를 사용하였습니다.
### 웹 서버 기능
- user가 검색어를 요청합니다.
- 검색어에 알맞는 json 데이터를 가져옵니다.
- json 데이터를 렌더서버로 보냅니다.
- 렌더서버에서 온 결과를 유저에게 전달합니다.
### API 명세
GET http://localhost:3000/search?=keyword
query에 search로 키워드를 보내면 해당 키워드에 대한 값을 내려줌

## Render server
### 렌더 서버 개발 라이브러리
node js express를 사용하였습니다.
### 웹 서버 기능
- 웹 서버에서 보내준 json 데이터를 가공합니다
- react를 통해 컴포넌트로 변환해서 가져옵니다
- 이를 웹서버로 html 베이스로 다시 보내줍니다
### API 명세
POST http://localhost:3000/api
post method로 json을 받으며, 받은 제이슨을 react component로 이루어진 html로 변환하여 결과를 내려줍니다.