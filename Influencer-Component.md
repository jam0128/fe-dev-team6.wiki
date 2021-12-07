공식 Influencer가 올린 게시글을 보여주는 Components
### 컴포넌트 구성
- 작성자 정보
  - 아이콘
  - 작성자 닉네임
  - 작성자 분류 (펫 전문 블로거, 동물행동 전문가 등)
  - 작성자 분야 (강아지 전문 등)
- 팬하기 버튼
- 게시글 제목
- 게시글 내용 일부
- 게시글 사진
- 작성자의 다른 컨텐츠가 있다면 그 갯수가 하단에 표시

### 컴포넌트 기능
- 게시글 클릭 시 게시글 페이지로 이등
- 팬하기 버튼 클릭시 버튼 활성화, 다시 클릭해서 비활성화 가능 **([미완](https://github.com/jam0128/fe-dev-team6/wiki/Issue))**
- 하단에 Influencer 더보기 클릭시 해당 키워드 Influencer 검색 결과 페이지로 이동

### 컴포넌트 구현
[Posts Components](https://github.com/jam0128/fe-dev-team6/wiki/Posts-Component) Tool을 이용해서 구현됨.

기본적인 형태의 Posts Component 각 게시글 하단에 element (작성자의 다른 컨텐츠) 추가된 형태

다른 컨텐츠가 없다면 하단에 element는 구현되지 않음.
