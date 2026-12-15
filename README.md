# BaekJi (백지) — Client

> 백지는 '백지 복습법'에서 시작된 자기주도 학습 서비스입니다.
> AI가 자동으로 채점해주고, 복습을 마친 후에는 궁금한 점을 챗봇에게 바로 물어볼 수 있습니다.

이 레포지토리는 백지 서비스의 **프론트엔드(React + Vite)** 입니다.

<br>

## 주요 기능

| 기능 | 설명 |
| --- | --- |
| 📅 **메인 대시보드** | 시험 D-day, 오늘의 학습률, 캘린더, 날짜별 시험·학습 일정 관리 |
| 🎙️ **음성 녹음 학습** | 학습 일정마다 최대 10분까지 녹음해 제출 |
| 📝 **학습 결과 피드백** | 제출한 학습에 대한 복습 피드백(누락 내용, 틀린 내용)을 회차별로 확인 |
| 💬 **학습 결과 질문** | 학습 결과 화면에서 바로 질문 입력 |
| 📂 **학습 기록 및 교안 관리** | 과목별 교안 업로드·조회, 학습 기록(최근 학습일·학습 결과) 확인 |
| 🤖 **챗봇** | 챗봇과 대화, 대화 히스토리 저장 및 불러오기 |

<br>

## 화면 구성 (사용 흐름 순)

### 1. 시작 화면
서비스 소개가 나오는 첫 화면입니다.

![시작 화면](images/1-slide.png)

### 2. 메인 대시보드
- **시험까지**: 등록한 시험의 D-day
- **오늘의 학습률**: 오늘 학습 일정 중 완료한 개수와 비율
- **캘린더**: 날짜별 시험·학습 일정 개수
- **일정 패널**: 선택한 날짜의 시험/학습 일정, `+ 일정추가`로 일정 등록
  - 완료하지 않은 학습은 `학습하기`, 완료한 학습은 `결과보기` 버튼 표시

![메인 대시보드](images/2-main.png)

### 3. 음성 녹음
`학습하기`를 누르면 녹음 창이 열립니다. 최대 10분까지 녹음할 수 있고, 일시정지·`다시 시작`·`제출하기`를 지원합니다.

![음성 녹음](images/3-record.png)

### 4. 학습 결과
교안별·회차별 학습 결과를 확인합니다. 복습 피드백에는 **누락 내용(Missing)** 과 **틀린 내용(Incorrect)** 이 정리됩니다.

![학습 결과](images/4-result.png)

### 5. 학습 결과 화면에서 질문
학습 결과 화면 하단 입력창에서 질문하고 답변을 받을 수 있습니다.

![학습 결과 채팅](images/5-result-chat.png)

### 6. 학습 기록 및 교안 관리
과목별 교안 목록에서 교안명, 최근 학습일, `교안 보기`, `결과 보기`를 확인합니다. 학습을 완료한 교안은 체크(✔) 표시, 학습 전 교안은 연필 아이콘으로 표시되며 검색할 수 있습니다.

![교안 관리](images/6-document.png)

### 7. 교안 보기
교안 내용과 최근 학습일을 확인하는 화면입니다.

![교안 보기](images/7-view-doc.png)

### 8. 과목 추가 / 교안 추가
`과목 추가`로 과목을 만들고, 과목을 선택한 뒤 `교안 추가`로 교안 파일을 올립니다. (`.pdf`, `.doc`, `.docx`, `.txt`) 과목명은 편집 아이콘으로 수정할 수 있습니다.

![과목 및 교안 추가](images/8-others.png)

### 9. 챗봇
상단 메뉴의 `챗봇에게 질문하기`에서 챗봇과 대화합니다. 대화 기록이 왼쪽 목록에 저장되고, `새로운 대화`로 새 대화를 시작합니다.

![챗봇](images/9-ai-chat.png)

<br>

## 기술 스택

| 분류 | 사용 기술 |
| --- | --- |
| Framework | React 19, Vite 6 |
| Routing | react-router-dom 7 |
| HTTP | axios (요청 시 Access Token을 헤더에 첨부하는 인터셉터) |
| 녹음 | MediaRecorder API (webm 녹음 → wav 변환) |
| 문서 | react-pdf, react-markdown, github-markdown-css |
| UI | react-icons, react-datepicker, react-switch, react-textarea-autosize, date-fns |
| Lint | ESLint 9 |

<br>

## 시작하기

백엔드 서버가 `http://localhost:8080` 에서 실행 중이어야 합니다. (API 기본 경로: `/api`)

```bash
git clone https://github.com/ryvvoo/baekji-client.git
cd baekji-client
npm install
npm run dev
```

### 스크립트

| 명령어 | 설명 |
| --- | --- |
| `npm run dev` | 개발 서버 실행 (`/api` 요청은 `localhost:8080`으로 프록시) |
| `npm run build` | 프로덕션 빌드 |
| `npm run preview` | 빌드 결과 미리보기 |
| `npm run lint` | ESLint 검사 |

<br>

## 라우트

| 경로 | 페이지 |
| --- | --- |
| `/` | `SlidePage` |
| `/signup` | `SignupPage` |
| `/login` | `LoginPage` |
| `/main` | `MainPage` |
| `/chat` | `ChatPage` |
| `/profile` | `Profile` |
| `/management` | `DocumentManagementPage` |
| `/feedback/:docId/:historyIndex` | `FeedbackPage` |
| `/subjects/:subjectId/files/:fileId` | `DocumentViewPage` |

<br>

## 프로젝트 구조

```
baekji-client
├── images/              # README용 화면 캡처
├── src/
│   ├── api/             # axios 인스턴스 및 API 함수
│   ├── assets/          # 이미지·아이콘
│   ├── components/      # 공통 컴포넌트
│   ├── data/            # 일정 관련 서비스 및 목(mock) 데이터
│   ├── hooks/           # 커스텀 훅
│   ├── pages/           # 라우트별 페이지
│   ├── services/        # 챗봇 API 서비스
│   ├── styles/          # 스타일
│   ├── App.jsx          # 라우터 설정
│   └── main.jsx
├── index.html
├── vite.config.js
└── package.json
```

<br>

## Commit Rules

| 타입 이름 | 내용 |
| -------- | -------------------------------- |
| feat     | 새로운 기능에 대한 커밋 |
| fix      | 버그 수정에 대한 커밋 |
| build    | 빌드 관련 파일 수정 / 모듈 설치 또는 삭제에 대한 커밋 |
| chore    | 그 외 자잘한 수정에 대한 커밋 |
| ci       | ci 관련 설정 수정에 대한 커밋 |
| docs     | 문서 수정에 대한 커밋 |
| style    | 코드 스타일 혹은 포맷 등에 관한 커밋 |
| refactor | 코드 리팩토링에 대한 커밋 |
| test     | 테스트 코드 수정에 대한 커밋 |
| perf     | 성능 개선에 대한 커밋 |
