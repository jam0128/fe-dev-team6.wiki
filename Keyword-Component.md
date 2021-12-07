## 키워드 컴포넌트 구성
- 키워드 이름
- 키워드 종류 (배우, 동물 등)
- 키워드 정보 종류 (프로필, 작품 활동, 수록곡 등)
- 키워드 종류에 따른 세부 컴포넌트
## 세부 컴포넌트
- [인물](https://github.com/jam0128/fe-dev-team6/wiki/keyword-person)
- [뮤직](https://github.com/jam0128/fe-dev-team6/wiki/keyword-music)
- [동물](https://github.com/jam0128/fe-dev-team6/wiki/keyword-animal)
### 인물
#### 프로필 컴포넌트
인물의 프로필을 보여주는 Components

컴포넌트 구성
- 인물 사진
- 인물 프로필
- 프로필 작성에 본인 참여 여부

컴포넌트 기능
- 프로필을 확인할 수 있음

컴포넌트 구현

table을 이용해서 구현

#### 최근영상 컴포넌트
인물의 최근 영상 리스트를 보여주는 Components

컴포넌트 구성
- 영상 썸네일
- 영상 제목
- 영상 게시일
- 영상 업로드 사이트

컴포넌트 기능
- 영상 클릭 시 영상 페이지로 이동
- 좌우 스크롤을 통해서 영상 리스트 확인

컴포넌트 구현

[Cards Components](https://github.com/jam0128/fe-dev-team6/wiki/Cards-Component) Tool을 이용해서 구현됨.

가장 기본적인 형태의 Cards Component로 관련 정보 종류가 많아 semantic UI grid를 이용해서 구현

#### 작품활동 컴포넌트
인물의 작품 활동 리스트를 보여주는 Components

컴포넌트 구성
- 작품활동 종류
- 작품활동 썸네일
- 작품 제목
- 역할 (존재시)
- 작품 상영 날짜

컴포넌트 기능
- 탭을 눌러서 다른 종류의 작품 활동 확인 가능 **([미완]())**
- 카드 클릭 시 해당 작품 페이지로 이동
- 좌우 스크롤을 통해서 영상 리스트 확인

컴포넌트 구현

[Cards Components](https://github.com/jam0128/fe-dev-team6/wiki/Cards-Component) Tool을 이용해서 구현됨.

가장 기본적인 형태의 Cards Component이다.

작품 활동 종류 별로 탭이 있어서 react state를 이용해서 현재 rendering되는 탭을 정하고 Cards Component로 render함.
### 뮤직
#### 곡정보 컴포넌트
#### 수록곡 컴포넌트
#### 관련 플레이리스트 컴포넌트
### 동물
#### 기본정보 컴포넌트
#### 함께 찾은 품종 컴포넌트