# [프로젝트 이름] <!-- 필수: 프로젝트 이름 -->

<!--
  CLAUDE.md는 Claude Code가 매 세션 시작 시 자동으로 읽는 파일입니다.
  여기에 적힌 내용은 Claude의 "장기 기억"처럼 작동합니다.
  
  작성 원칙:
  - 이 줄이 없으면 Claude가 실수할 것 같은 내용만 남긴다
  - Claude가 이미 아는 것(TypeScript 문법 등)은 쓰지 않는다
  - API 키, 비밀번호 등 민감한 정보는 절대 쓰지 않는다
  - 500줄 이하로 유지한다 (길수록 attention이 희석됨)
-->

<!-- 필수: 프로젝트를 한두 줄로 설명. Claude의 모든 추론의 출발점이 됨 -->
[프로젝트 설명 — 예: Next.js 14 기반 B2B SaaS. Stripe 결제, Prisma ORM, PostgreSQL 사용]


## 기술 스택
<!-- 필수: Claude가 코드 스타일, import 방식, 패턴을 결정하는 기준 -->

- **런타임/언어**: [예: Node.js 20, TypeScript 5.3 strict mode]
- **프레임워크**: [예: Next.js 14 App Router]
- **데이터베이스**: [예: PostgreSQL 15 + Prisma ORM]
- **상태관리**: [예: Zustand (클라이언트), React Query (서버 상태)]
- **스타일링**: [예: Tailwind CSS v3]
- **테스트**: [예: Vitest + Testing Library]
- **배포**: [예: Vercel (프론트), Railway (DB)]


## 프로젝트 구조
<!-- 권장: 디렉토리 역할을 모르면 Claude가 파일을 엉뚱한 곳에 생성함 -->

```
src/
├── app/          # Next.js App Router 페이지 및 레이아웃
├── components/
│   ├── ui/       # shadcn/ui 기반 공통 컴포넌트
│   └── [feature] # 기능별 컴포넌트
├── lib/          # 유틸리티, 헬퍼 함수
├── server/       # 서버 전용 코드 (DB 쿼리, 서드파티 API 호출)
├── hooks/        # 커스텀 React 훅
└── types/        # 전역 TypeScript 타입 정의
```

<!-- 선택: 모노레포라면 패키지 역할을 명시 -->
<!-- packages/
├── web/    # Next.js 프론트엔드
├── api/    # Express API 서버
└── shared/ # 공유 타입, 유틸리티 -->


## 코딩 규칙
<!-- 권장: 팀 컨벤션 또는 자주 어기는 패턴을 명시 -->

### 일반
- TypeScript `any` 타입 금지 — `unknown` 또는 명시적 타입 사용
- named export 사용, default export 지양 (단, 페이지 컴포넌트 제외)
- [예: 함수는 arrow function보다 function 선언문 선호]

### 컴포넌트
- Server Component 우선, 클라이언트 상태가 필요할 때만 `"use client"` 추가
- Client Component는 `components/client/` 하위에 위치
- Props 타입은 인라인 정의 대신 별도 `interface` 또는 `type`으로 분리

### API / 서버
- 모든 API 입력은 Zod로 검증
- DB 직접 쿼리는 `server/` 디렉토리에서만 허용
- 에러 응답 형식: `{ error: string, code?: string }`

### 금지 패턴
<!--
  "하지 마라"는 규칙이 가장 중요함.
  실제로 Claude가 자주 어기는 패턴을 여기에 추가한다.
-->
- `lib/core/` 내 파일은 명시적 승인 없이 수정 금지
- [예: `console.log` 커밋 금지 — logger 유틸리티 사용]
- [예: `.env` 파일 직접 수정 금지 — `.env.example` 업데이트 후 팀에 공유]


## 자주 사용하는 명령어
<!-- 필수: Claude가 테스트/빌드/lint를 실행할 때 이 명령어를 사용함 -->

```bash
# 개발 서버
npm run dev          # 포트 3000

# 테스트
npm test             # Vitest 단위 테스트
npm run test:e2e     # Playwright E2E 테스트
npm run test:watch   # watch 모드

# 빌드 / 배포
npm run build        # 프로덕션 빌드
npm run lint         # ESLint
npm run typecheck    # tsc --noEmit

# 데이터베이스
npm run db:migrate   # Prisma 마이그레이션 실행
npm run db:studio    # Prisma Studio (GUI) 실행
npm run db:seed      # 시드 데이터 삽입
```


## 주의사항 및 알려진 이슈
<!--
  권장: "왜 이렇게 했는지"를 설명하지 않으면 Claude가 되돌릴 수 있는 패턴
  → 실수를 반복하지 않으려면 여기에 기록한다
-->

- **[예: Stripe Webhook]**: `/app/api/webhooks/stripe` 핸들러는 반드시 서명 검증 후 처리
- **[예: 이미지 업로드]**: 로컬 저장 금지 — Cloudinary API 사용
- **[예: 인증 플로우]**: 자세한 내용은 `@docs/authentication.md` 참조
- **[예: 레거시 API]**: `v1/` 엔드포인트는 deprecated — `v2/` 사용


## 외부 문서 참조
<!-- 선택: 자주 참조하는 내부 문서를 @파일경로로 포함 가능 -->
<!-- Claude가 해당 파일을 읽어 컨텍스트로 활용함 -->

<!-- @docs/architecture.md -->
<!-- @docs/api-conventions.md -->
<!-- @~/shared/team-standards.md -->


## 팀 컨벤션
<!-- 선택: 코드리뷰, 브랜치, 커밋 규칙 등 -->

- 브랜치 전략: `feature/`, `fix/`, `chore/` 접두사 사용
- 커밋 메시지: Conventional Commits 형식 (`feat:`, `fix:`, `docs:` 등)
- PR: 최소 1명 리뷰 필수, 스크린샷 첨부 권장 (UI 변경 시)