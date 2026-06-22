# TodoList 앱 스타일 가이드

## 스타일 방향

- 기준 레퍼런스는 첨부된 GitHub 웹 UI 스크린샷이다.
- TodoList 앱에는 이를 그대로 복제하지 않고, `밝은 배경`, `차분한 뉴트럴 컬러`, `낮은 채도의 블루 포인트`, `얇은 보더`, `작은 라운드`, `도구형 밀도`를 재해석해 적용한다.
- 핵심 톤은 “가볍고 정돈된 작업 도구”이며, 로그인/회원가입 화면은 과하게 장식하지 않고, 할 일 목록 화면은 정보 밀도와 가독성을 우선한다.

## 1. 색상 팔레트

### 컬러 방향

- Primary: 차분한 블루 계열. 링크, 포커스, 주요 액션 강조에 사용
- Secondary: 약한 슬레이트/회색 계열. 보조 버튼, 서브 텍스트, 구분 요소에 사용
- Neutral: 거의 흰색에 가까운 배경과 얇은 회색 보더 중심
- Success: 저장/완료/성공 상태에 쓰는 저채도 그린
- Error: 입력 오류, 삭제, 실패 상태에 쓰는 레드

### 추천 색상 팔레트

| 범주 | 용도 | HEX |
|---|---|---|
| Primary 50 | hover 배경, 선택 보조 | `#eff6ff` |
| Primary 500 | 링크/포커스/주요 포인트 | `#2563eb` |
| Primary 600 | Primary 버튼 기본 | `#1d4ed8` |
| Primary 700 | Primary 버튼 hover | `#1e40af` |
| Secondary 100 | 연한 배경 | `#f1f5f9` |
| Secondary 300 | 보더/구분선 | `#cbd5e1` |
| Secondary 600 | 서브 텍스트 | `#475569` |
| Neutral 0 | 페이지 메인 배경 | `#ffffff` |
| Neutral 50 | 페이지 보조 배경 | `#f8fafc` |
| Neutral 100 | 카드 내부 배경 | `#f6f8fa` |
| Neutral 200 | 기본 보더 | `#d0d7de` |
| Neutral 700 | 본문 텍스트 | `#24292f` |
| Neutral 900 | 강조 텍스트 | `#1f2328` |
| Success 50 | 성공 배경 | `#edfdf3` |
| Success 600 | 성공 텍스트/상태 | `#15803d` |
| Success 700 | 성공 버튼 | `#166534` |
| Error 50 | 에러 배경 | `#fef2f2` |
| Error 500 | 에러 포인트 | `#dc2626` |
| Error 700 | Danger 버튼 | `#b91c1c` |

### Tailwind 커스텀 색상 설정

```js
// tailwind.config.js
export default {
  darkMode: 'class',
  content: ['./index.html', './src/**/*.{js,ts,jsx,tsx}'],
  theme: {
    extend: {
      colors: {
        primary: {
          50: '#eff6ff',
          500: '#2563eb',
          600: '#1d4ed8',
          700: '#1e40af',
        },
        secondary: {
          100: '#f1f5f9',
          300: '#cbd5e1',
          600: '#475569',
        },
        neutral: {
          0: '#ffffff',
          50: '#f8fafc',
          100: '#f6f8fa',
          200: '#d0d7de',
          700: '#24292f',
          900: '#1f2328',
        },
        success: {
          50: '#edfdf3',
          600: '#15803d',
          700: '#166534',
        },
        error: {
          50: '#fef2f2',
          500: '#dc2626',
          700: '#b91c1c',
        },
      },
      boxShadow: {
        panel: '0 1px 0 rgba(27, 31, 36, 0.04)',
        focus: '0 0 0 3px rgba(37, 99, 235, 0.18)',
      },
      borderRadius: {
        panel: '6px',
      },
    },
  },
  plugins: [],
}
```

## 2. 타이포그래피

### 폰트 패밀리

- 기본 폰트: `font-sans`
- 추천 스택:

```text
ui-sans-serif, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif
```

- 이유: 기준 이미지처럼 운영체제 친화적인 도구형 인터페이스 인상을 유지하기 쉽다.

### 사이즈 스케일

| 용도 | Tailwind 클래스 | 비고 |
|---|---|---|
| 앱 타이틀 | `text-2xl` | 로그인/회원가입 카드 제목 |
| 섹션 타이틀 | `text-xl` | 할 일 목록 제목 |
| 헤더 브랜드 | `text-lg` | 상단 로고 텍스트 |
| 본문 기본 | `text-sm` | 기본 폼/리스트/설명 텍스트 |
| 보조 정보 | `text-xs` | 힌트, 상태 설명, 에러 디테일 |
| 큰 CTA 버튼 | `text-sm` | 버튼은 본문과 같은 크기로 유지 |

### 굵기

| 용도 | Tailwind 클래스 |
|---|---|
| 페이지 타이틀 | `font-semibold` |
| 섹션 타이틀 | `font-semibold` |
| 헤더 브랜드 | `font-semibold` |
| 본문 | `font-normal` |
| 라벨 | `font-medium` |
| 보조 링크 | `font-medium` |

### 줄간격

| 용도 | Tailwind 클래스 |
|---|---|
| 제목 | `leading-7` |
| 본문 | `leading-6` |
| 보조 문구 | `leading-5` |

## 3. 공통 컴포넌트 스타일

### 버튼

#### Primary 버튼

- 용도: 로그인, 회원가입, 할 일 추가
- 클래스:

```text
inline-flex items-center justify-center rounded-panel border border-primary-700
bg-primary-600 px-4 py-2 text-sm font-medium text-white
shadow-sm transition-colors hover:bg-primary-700
focus-visible:outline-none focus-visible:ring-4 focus-visible:ring-primary-500/20
disabled:cursor-not-allowed disabled:opacity-50
```

#### Secondary 버튼

- 용도: 보조 액션, 취소, 비활성 도구 버튼
- 클래스:

```text
inline-flex items-center justify-center rounded-panel border border-neutral-200
bg-neutral-0 px-4 py-2 text-sm font-medium text-neutral-700
shadow-sm transition-colors hover:bg-neutral-50
focus-visible:outline-none focus-visible:ring-4 focus-visible:ring-primary-500/15
disabled:cursor-not-allowed disabled:opacity-50
```

#### Danger 버튼

- 용도: 할 일 삭제
- 클래스:

```text
inline-flex items-center justify-center rounded-panel border border-error-700
bg-error-700 px-3 py-2 text-sm font-medium text-white
shadow-sm transition-colors hover:bg-error-500
focus-visible:outline-none focus-visible:ring-4 focus-visible:ring-error-500/20
disabled:cursor-not-allowed disabled:opacity-50
```

### 입력폼

#### 기본 상태

```text
w-full rounded-panel border border-neutral-200 bg-neutral-0
px-3 py-2 text-sm text-neutral-900 placeholder:text-secondary-600/70
shadow-sm outline-none transition-colors
```

#### 포커스 상태

```text
focus:border-primary-500 focus:ring-4 focus:ring-primary-500/15
```

#### 에러 상태

```text
border-error-500 bg-error-50 text-neutral-900
focus:border-error-500 focus:ring-4 focus:ring-error-500/15
```

#### 라벨 / 힌트 / 에러 메시지

- 라벨: `mb-1 block text-sm font-medium text-neutral-700`
- 힌트: `mt-1 text-xs text-secondary-600`
- 에러: `mt-1 text-xs text-error-500`

### 카드

- 용도: 로그인/회원가입 폼 컨테이너, 메인 목록 패널
- 클래스:

```text
rounded-panel border border-neutral-200 bg-neutral-0
shadow-panel
```

- 카드 내부 패딩:
  - 모바일: `p-4`
  - 태블릿 이상: `p-6`

### 리스트 아이템

- 용도: 할 일 항목
- 클래스:

```text
flex items-center gap-3 rounded-panel border border-neutral-200
bg-neutral-0 px-3 py-3 text-sm text-neutral-700
transition-colors hover:bg-neutral-50
```

- 완료된 항목 제목:

```text
text-secondary-600 line-through
```

- 체크박스 주변 정렬:

```text
flex items-start gap-3
```

### 헤더 / 네비게이션

- 용도: TodoList 메인 상단 바
- 기준 스타일: GitHub 상단 리포지토리 바처럼 얇은 보더와 밝은 배경, 조밀한 높이
- 헤더 컨테이너:

```text
sticky top-0 z-20 border-b border-neutral-200 bg-neutral-0/95 backdrop-blur
```

- 내부 레이아웃:

```text
mx-auto flex h-14 max-w-5xl items-center justify-between px-4 sm:px-6 lg:px-8
```

- 브랜드:

```text
text-lg font-semibold text-neutral-900
```

- 유저 정보:

```text
text-sm text-secondary-600
```

## 4. 반응형 브레이크포인트 적용 기준

### `sm` (`640px+`)

- 로그인/회원가입 카드 폭을 고정형으로 전환
- 폼 버튼을 100% 폭에서 `auto` 또는 적당한 고정 폭으로 축소 가능
- 할 일 입력창과 추가 버튼을 한 줄 정렬로 바꾸기 시작

### `md` (`768px+`)

- 메인 콘텐츠 최대 폭을 늘리고 좌우 패딩 확대
- 할 일 목록 화면 헤더를 한 줄 레이아웃으로 고정
- 리스트 아이템의 텍스트/삭제 버튼 정렬을 더 안정적으로 분리

### `lg` (`1024px+`)

- 전체 앱 콘텐츠를 `max-w-5xl` 또는 `max-w-6xl` 기준으로 중앙 정렬
- 로그인/회원가입 카드는 화면 중앙의 여유 있는 폭으로 유지
- 할 일 입력, 상태 메시지, 목록 패널 사이 간격을 넉넉하게 배치

### 적용 원칙

- 모바일 우선으로 작성하고 `sm → md → lg` 순으로 확장
- 구조 변화는 최소화하고, 여백/정렬/폭 중심으로 화면이 확장되게 설계
- 데스크톱에서도 과한 다중 컬럼 대신 단일 작업 흐름을 유지

## 5. 다크모드 지원 여부 및 기준 색상

### 지원 여부

- 1차 MVP에서는 `지원 가능 구조는 마련하되, 기본은 라이트 모드`로 한다.
- 이유: 첨부 이미지의 시각 방향이 라이트 기반이며, TodoList MVP는 빠른 구현과 명확한 가독성이 우선이다.

### 다크모드 적용 기준

- Tailwind `darkMode: 'class'` 사용
- 사용자 설정 또는 추후 토글 기능 추가 시 `html` 또는 `body`에 `dark` 클래스 적용

### 다크모드 기준 색상

| 범주 | HEX | 용도 |
|---|---|---|
| Dark Background | `#0d1117` | 전체 앱 배경 |
| Dark Surface | `#161b22` | 카드, 패널, 입력 배경 |
| Dark Border | `#30363d` | 보더, 구분선 |
| Dark Text Primary | `#e6edf3` | 주요 텍스트 |
| Dark Text Secondary | `#8b949e` | 보조 텍스트 |
| Dark Primary | `#2f81f7` | 링크, 포커스, 주요 액션 |
| Dark Success | `#238636` | 성공/완료 상태 |
| Dark Error | `#da3633` | 에러/삭제 상태 |

### 다크모드 공통 치환 예시

- 페이지 배경: `bg-neutral-50 dark:bg-[#0d1117]`
- 카드 배경: `bg-neutral-0 dark:bg-[#161b22]`
- 보더: `border-neutral-200 dark:border-[#30363d]`
- 본문 텍스트: `text-neutral-900 dark:text-[#e6edf3]`
- 보조 텍스트: `text-secondary-600 dark:text-[#8b949e]`
- Primary 버튼: 라이트와 동일 구조, 색상만 `dark`에서 더 밝은 블루로 조정

## 화면별 적용 메모

### 로그인 / 회원가입

- 화면 전체 배경은 `bg-neutral-50`
- 중앙 카드에 `border border-neutral-200 bg-neutral-0 shadow-panel`
- 제목은 `text-2xl font-semibold text-neutral-900`
- 보조 링크는 `text-primary-600 hover:text-primary-700`

### 할 일 목록

- 상단 헤더는 밝은 고정 바
- 메인 입력 패널과 목록 패널은 카드 분리
- 각 할 일은 얇은 보더와 약한 hover만 주고, 과한 그림자는 피한다
- 완료 항목은 취소선 + 보조 텍스트 색으로만 상태를 표현한다
