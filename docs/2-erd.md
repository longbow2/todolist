## 1. Mermaid erDiagram 코드

```mermaid
erDiagram
    USERS ||--o{ TODOS : "소유한다"

    USERS {
        uuid id PK
        citext email UK
        text password_hash
        timestamptz created_at
    }

    TODOS {
        uuid id PK
        uuid user_id FK
        varchar title
        boolean is_completed
        timestamptz created_at
    }
```

## 2. 각 테이블의 역할 설명

- `users`: 자체 JWT 인증에 사용되는 사용자 계정과 비밀번호 해시를 저장한다.
- `todos`: 사용자별 할 일 제목과 완료 상태를 저장한다.

세션 또는 토큰 저장 테이블은 포함하지 않는다. 현재 MVP는 만료 시간이 있는 서명 JWT를 사용하는 무상태 인증으로 충분하며, 로그아웃은 클라이언트 측 토큰 폐기 방식으로 처리할 수 있다. 이후 토큰 강제 폐기, 리프레시 토큰 회전, 다중 기기 세션 관리가 필요해지면 별도 테이블을 추가한다.

## 3. 각 컬럼의 타입·제약조건·역할 설명

### `users`

| 컬럼 | PostgreSQL 타입 | 제약조건 | 역할 |
|---|---|---|---|
| `id` | `uuid` | `PRIMARY KEY`, `DEFAULT gen_random_uuid()` | 사용자 식별자이자 JWT의 `sub` 클레임 값 |
| `email` | `citext` | `NOT NULL`, `UNIQUE`, 공백 금지, 최대 254자 검사 | 로그인 ID. 대소문자만 다른 중복 이메일도 차단 |
| `password_hash` | `text` | `NOT NULL`, 빈 문자열 금지 | Argon2id 또는 bcrypt로 생성한 비밀번호 해시 저장 |
| `created_at` | `timestamptz` | `NOT NULL`, `DEFAULT now()` | 계정 생성 시각 |

권장 검사 제약조건:

```sql
CHECK (email !~ '[[:space:]]')
CHECK (char_length(email) BETWEEN 3 AND 254)
CHECK (char_length(password_hash) > 0)
```

`citext` 사용을 위해 `CREATE EXTENSION IF NOT EXISTS citext`가 필요하다. 이메일 형식과 비밀번호 최소 길이 8자 이상 조건은 애플리케이션에서도 함께 검증해야 하며, 원문 비밀번호는 저장하지 않는다.

### `todos`

| 컬럼 | PostgreSQL 타입 | 제약조건 | 역할 |
|---|---|---|---|
| `id` | `uuid` | `PRIMARY KEY`, `DEFAULT gen_random_uuid()` | 할 일 식별자 |
| `user_id` | `uuid` | `NOT NULL`, `FOREIGN KEY` | 할 일을 소유한 사용자 |
| `title` | `varchar(255)` | `NOT NULL`, 공백 문자열 금지 | 할 일 제목 |
| `is_completed` | `boolean` | `NOT NULL`, `DEFAULT false` | 완료 여부 |
| `created_at` | `timestamptz` | `NOT NULL`, `DEFAULT now()` | 생성 시각 및 최신순 정렬 기준 |

권장 검사 제약조건:

```sql
CHECK (
    char_length(title) BETWEEN 1 AND 255
    AND title !~ '^[[:space:]]*$'
)
```

제목은 저장 전에 애플리케이션에서 앞뒤 공백을 제거한다. 마감일, 우선순위, 태그, 카테고리, 수정 이력은 현재 PRD의 MVP 범위에 없으므로 포함하지 않는다.

## 4. 테이블 간 관계 설명

`users`와 `todos`는 1:N 관계다. 한 사용자는 여러 개의 할 일을 가질 수 있지만, 각 할 일은 반드시 한 사용자에게만 속해야 한다. 이 관계는 사용자별 목록 격리와 조회, 완료 처리, 삭제 시 소유권 검증을 위해 필요하다.

외래 키는 다음과 같이 설정한다.

```sql
FOREIGN KEY (user_id)
REFERENCES users(id)
ON DELETE CASCADE
```

사용자가 삭제될 경우 소유자를 잃은 할 일이 남지 않도록 함께 삭제한다. 다만 계정 삭제 기능 자체는 현재 MVP API 범위에 포함되지 않는다.

필수 인덱스는 다음과 같다.

```sql
CREATE INDEX todos_user_created_idx
    ON todos (user_id, created_at DESC, id DESC);
```

`todos_user_created_idx`는 사용자 본인의 할 일을 최신 생성순으로 조회하는 핵심 쿼리를 지원한다. `id`는 생성 시각이 같은 행의 정렬을 안정적으로 유지하고, 향후 커서 기반 페이지네이션으로 확장할 때도 활용할 수 있다.

모든 할 일 조회, 수정, 삭제 쿼리는 JWT의 사용자 ID를 이용해 반드시 소유권을 함께 검사해야 한다.

```sql
WHERE id = $1
  AND user_id = $2
```

자체 JWT는 Supabase Auth와 자동 연동되지 않으므로, MVP에서는 백엔드가 JWT를 검증한 뒤 `user_id` 조건을 강제하는 방식으로 데이터 격리를 보장한다. SQL은 모두 파라미터 바인딩으로 실행해야 한다.
