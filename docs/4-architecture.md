# TodoList 앱 시스템 아키텍처

## Mermaid 다이어그램

```mermaid
flowchart LR
    user["사용자\n브라우저"]

    subgraph vercel_fe["Vercel - Frontend"]
        fe["React + Vite + TypeScript\nTailwindCSS\nSPA UI"]
    end

    subgraph vercel_be["Vercel - Backend"]
        api["Node.js + Express + JavaScript\nREST API\nJWT 인증/인가"]
        auth["Auth Logic\n회원가입 / 로그인 / 로그아웃\n비밀번호 해시 검증"]
        todo["Todo Service\n목록 조회 / 생성 / 완료 상태 변경 / 삭제"]
        dbclient["pg Client\n파라미터 바인딩 SQL"]
    end

    subgraph supabase_db["Supabase PostgreSQL"]
        users["users\nid, email, password_hash, created_at"]
        todos["todos\nid, user_id, title, is_completed, created_at"]
    end

    user -->|"HTTPS\n브라우저 요청/응답"| fe
    fe -->|"HTTP REST / JSON\nAuthorization: Bearer <JWT>"| api
    api --> auth
    api --> todo
    auth -->|"SQL\nINSERT / SELECT users"| dbclient
    todo -->|"JWT userId 기반 소유권 검증"| dbclient
    dbclient -->|"SQL over PostgreSQL"| users
    dbclient -->|"SQL over PostgreSQL"| todos

    users -->|"1:N"| todos
```

## 구조 설명

- 사용자 계층은 브라우저에서 React 기반 SPA를 사용하며, 프론트엔드는 Vercel에 배포된다.
- 프론트엔드는 회원가입, 로그인, 할 일 CRUD 화면을 제공하고 백엔드 API와 HTTP REST + JSON으로 통신한다.
- 백엔드는 Vercel에 배포된 Node.js + Express API로 구성되며, JWT를 자체 발급하고 요청마다 인증과 소유권 검증을 수행한다.
- 데이터 접근은 `pg` 라이브러리를 통해 Supabase PostgreSQL에 SQL로 수행하며, Supabase는 DB 기능만 사용하고 Auth는 사용하지 않는다.
- 데이터 모델은 `users`와 `todos` 두 테이블로 구성되며, `users` 1 : N `todos` 관계를 가진다.

## 계층별 책임

- 사용자(브라우저): UI 렌더링 결과 확인, 입력 제출, 인증 토큰 보관 및 요청 전송
- 프론트엔드: 라우팅, 폼 처리, API 호출, 인증 상태 관리, 반응형 UI 렌더링
- 백엔드 API: 요청 검증, JWT 인증, 비밀번호 해시 처리, 비즈니스 로직 수행, SQL 실행
- 데이터베이스: 사용자 계정과 할 일 데이터 영속 저장, 제약조건과 관계 무결성 보장

## 통신 방식

- 브라우저 ↔ 프론트엔드: HTTPS
- 프론트엔드 ↔ 백엔드: HTTP REST API + JSON
- 백엔드 ↔ 데이터베이스: PostgreSQL SQL (`pg` 라이브러리)

## 할 일 추가 시퀀스

```mermaid
sequenceDiagram
    participant Browser as 브라우저
    participant React as React 컴포넌트
    participant API as Express API 서버
    participant DB as Supabase DB

    Browser->>React: 1. 제목 입력 후 "할 일 추가" 버튼 클릭
    React->>API: 2. POST /todos\nbody: { title }
    API->>API: JWT 인증 및 요청 본문 검증
    API->>DB: 3. INSERT INTO todos (...)\nRETURNING *
    DB-->>API: 4. 생성된 레코드 반환
    API-->>React: 5. 201 Created + JSON 응답
    React->>React: 6. 상태 업데이트 후 목록 리렌더링
    React-->>Browser: 7. 새 할 일 표시
```

- 사용자가 제목을 입력하고 제출하면 React 컴포넌트가 인증 토큰과 함께 `POST /todos` 요청을 전송한다.
- Express API 서버는 JWT와 입력값을 검증한 뒤 Supabase PostgreSQL에 `INSERT`를 수행하고, 생성된 Todo를 응답으로 반환한다.
- React는 응답 데이터를 상태에 반영하고 목록을 다시 렌더링하며, 브라우저에는 새 할 일이 즉시 표시된다.
