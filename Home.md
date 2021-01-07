# 개인 과제 설계

간단한 설문을 생성하고 조회하는 기능 구현 프로젝트

<br>

#### 최소 요구사항

- 로그인
- 설문 목록 조회
- 설문 생성(객관식, 주관식)
- 설문 조회

#### + 추가하고 싶은 기능

- 설문 생성 시 설문 대상자를 선택하여 해당 대상의 설문 목록에만 보여지도록
- 설문 생성 시 마감 기한 설정하기
- 중요 설문에 표시하여 따로 필터링 / 내가 생성한 설문 필터링
- 키워드로 설문 검색(설문 목록 화면 상단에 검색 창 추가)
- 내가 생성한 설문인 경우 삭제
- 설문 생성 시 추가했던 항목 삭제 가능하도록
- 내가 생성한 설문인 경우 수정하고 설문 대상자들에게 다시 설문 보내기

#### + Details

- 설문 목록 또는 설문 상세 조회 시, 작성자의 userIdx 대신 id 보여주기.
- 설문 목록에서 제목 뿐만 아니라 설문 번호를 눌러도 상세 화면으로 넘어가게 하기.
- 로그인 실패 시(해당 사용자 정보가 없을 경우), 알림창 띄워주기
- 회원가입에서 비밀번호, 비밀번호 확인에 들어온 String 비교하여 같을 때에만 회원가입 이루어지고 다르면 알림창 띄우기

#### STACK

- Spring Framework(+Mybatis+MySQL)
- React

---

### ERD

![image](https://user-images.githubusercontent.com/41534832/103852308-f4892800-50ee-11eb-881f-47081fae0471.png)

---

### 화면 설계

![image](https://user-images.githubusercontent.com/41534832/102565006-f2e7c800-411f-11eb-8bc4-729c35e1b46b.png)
![image](https://user-images.githubusercontent.com/41534832/102565036-fe3af380-411f-11eb-8b09-e6cc31772f01.png)
![image](https://user-images.githubusercontent.com/41534832/102565062-085cf200-4120-11eb-92e9-7b7235300ec0.png)
![image](https://user-images.githubusercontent.com/41534832/102596328-5e4f8b00-415c-11eb-92c5-188c39425eca.png)

![image](https://user-images.githubusercontent.com/41534832/102565107-24609380-4120-11eb-8963-b0d9da840ee6.png)
![image](https://user-images.githubusercontent.com/41534832/102565131-2de9fb80-4120-11eb-82f2-ee6cd46318c1.png)

---

### API

- [POST] ~/login (로그인)
- [POST] ~/signup (회원 가입)
- [GET] ~/formlist (설문 목록 조회)
- [POST] ~/logout (로그아웃)
- [POST] ~/form (설문 작성)
- [DELETE] ~/{contentIdx} (문항 삭제)
- [DELETE] ~/{contentIdx}?entry={entry} (객관식 항목 삭제)
- [POST] ~/form/{formIdx} (설문 응답)
- [GET] ~/form/{formIdx} (설문 결과 조회)

### Description

- `로그인`

  - 제일 먼저 뜨는 화면
  - id, password 입력하고 Enter 버튼을 눌러 사용자임이 확인되면 `설문 목록` 화면으로 넘어간다.
  - 등록되지 않은 사용자일 경우, 아래의 회원가입 버튼을 눌러 `회원가입` 화면으로 넘어간다.
  - 없는 id이거나, id에 맞지 않는 password일 경우 알림창으로 표시한다.

- `회원가입`

  - id, password, password again을 채우고 password와 password again이 같은 문자열이 아닐 경우 알림창으로 표시한다.
  - 아래의 Enroll 버튼을 눌러 DB에 회원을 등록하고 `로그인` 화면으로 넘어간다.

- `설문 목록`

  - 받은 설문 목록을 설문번호, 제목, 작성자, 작성 시간과 함께 보여준다.
  - 위쪽 FormList 컴포넌트에는 받은 설문 중 아직 응답하지 않은 설문이 보여지고, 제목을 클릭하면 `설문 응답`으로 넘어가서 사용자가 응답하도록 한다.
  - 아래쪽 FormResultList 컴포넌트에는 받은 설문 중 응답 완료한 설문이 보여지고, 제목을 클릭하면 `설문 조회`로 넘어가서 현재까지의 설문 결과를 보여준다.
  - FormList에 있는 설문을 눌러 응답을 완료하면 해당 설문은 FormList에서 FormResultList 컴포넌트로 옮겨진다.
  - 설문 작성 버튼을 누르면 `설문 작성` 화면으로 넘어간다.
  - logout 버튼을 누르면 로그아웃되고 맨 처음의 `로그인` 화면으로 넘어간다.

- `설문 작성`

  - CreateForm 컴포넌트의 설문 제목과 설문 내용을 채우고 아래의 Create 버튼을 누르면 DB에 설문을 등록하고 `설문 목록` 화면으로 넘어간다.
  - 설문 내용에 해당하는 questionList 컴포넌트에는 객관식 문항과 주관식 문항이 동적으로 들어가게 된다.

    - 항목 추가에 해당하는 AddQuestion (컴포넌트 또는 단순 버튼 태그)에서 객관식과 주관식 항목을 questionList 컴포넌트에 추가할 수 있다.
    - 객관식 문항 컴포넌트인 Objective에는 문항, 문항 설명, 항목, 항목 추가 버튼이 포함된다.

      - 항목은 2개의 entry를 기본으로 주고, 항목 추가 버튼을 누르면 항목 리스트에 해당하는 entryList에 동적으로 항목이 들어가게 된다.

    - 주관식 문항 컴포넌트인 Subjective에는 문항, 문항 설명이 포함된다.

  - X 버튼으로 문항 또는 항목을 삭제할 수 있다.
  - (추후 설문 대상자를 선택할 수 있는 기능을 넣게 된다면, 응답자 목록을 보여주고 선택할 수 있는 컴포넌트를 아래쪽에 생성할 것)
  - 상단의 목록으로 버튼을 누르면 `설문 목록` 화면으로 넘어간다.
  - 상단의 logout 버튼을 누르면 로그아웃되고 맨 처음의 `로그인` 화면으로 넘어간다.

- `설문 응답`

  - ReplyForm 컴포넌트에 설문 제목과 설문 내용이 보여지고, 응답을 마친 후 아래의 Submit 버튼을 누르면 DB에 반영된 후 `설문 목록` 화면으로 넘어간다.
  - 설문 내용에 해당하는 questionList 컴포넌트에는 Objective 컴포넌트와 Subjective 컴포넌트가 들어있고, 각각의 문항, 문항 설명, 항목들이 나타난다.
  - 객관식 문항 컴포넌트인 Objective의 entryList 컴포넌트에는 항목들이 들어있고 라디오 버튼을 눌러 응답하면 해당 항목의 count가 +1 된다.
  - 주관식 문항 컴포넌트인 Subjective에는 사용자 입력 텍스트창이 보여진다.
  - 상단의 목록으로 버튼을 누르면 `설문 목록` 화면으로 넘어간다.
  - 상단의 logout 버튼을 누르면 로그아웃되고 맨 처음의 `로그인` 화면으로 넘어간다.

- `설문 조회`

  - getFormList 컴포넌트에 설문 제목, 작성자, 작성 시간이 보여지고, 아래 questionList 컴포넌트에 설문 내용이 보여진다.
  - 설문 내용에 해당하는 questionList 컴포넌트에는 Objective 컴포넌트와 Subjective 컴포넌트가 들어있고, 각각의 문항, 문항 설명, 항목들, 결과가 나타난다.
  - 객관식 문항 컴포넌트인 Objective에는 entryList 안의 entry 값과 그 count 값이 결과로 보여진다.
  - 주관식 문항 컴포넌트인 Subjective에는 answerList에 사용자 입력으로 받았던 문자열들이 리스트 형태로 보여진다.
  - 상단의 목록으로 버튼을 누르면 `설문 목록` 화면으로 넘어간다.
  - 상단의 logout 버튼을 누르면 로그아웃되고 맨 처음의 `로그인` 화면으로 넘어간다.

