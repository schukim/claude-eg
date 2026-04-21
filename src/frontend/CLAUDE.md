# Frontend 규칙
<!--
  src/frontend/CLAUDE.md — 하위 디렉토리용 CLAUDE.md
  
  Claude가 src/frontend/ 내 파일을 작업할 때 자동으로 로드됩니다.
  루트 CLAUDE.md를 상속하며, 이 파일의 내용이 추가/덮어씌워집니다.
  
  용도: 모노레포, 프론트/백엔드 분리 구조에서 패키지별 규칙 명시
-->

## 이 디렉토리의 역할
[예: React 기반 웹 클라이언트. Next.js App Router 사용. 디자인 시스템은 shadcn/ui 기반]

## 프론트엔드 특화 규칙

### 컴포넌트 작성
- 페이지 컴포넌트: `app/` 디렉토리 (Server Component 기본)
- 공통 UI: `components/ui/` (shadcn/ui 컴포넌트 또는 래퍼)
- 기능별 컴포넌트: `components/[feature]/`
- `"use client"` 는 실제로 브라우저 API / 상태가 필요할 때만 사용

### 스타일링
- Tailwind utility class 우선, 커스텀 CSS 파일 지양
- 반응형: mobile-first (`sm:`, `md:`, `lg:` 순서)
- 다크모드: `dark:` variant 함께 작성

### 데이터 페칭
- 서버 컴포넌트에서는 직접 `fetch` 또는 Prisma 쿼리
- 클라이언트 컴포넌트에서는 React Query (`useQuery`, `useMutation`)
- API 호출은 `lib/api/` 의 함수를 통해 추상화

### 금지 사항
- `useEffect` 내 데이터 페칭 금지 — React Query 사용
- inline style 금지 — Tailwind 클래스 사용
- `components/ui/` 파일 직접 수정 금지 — 래퍼 컴포넌트 생성

## 자주 쓰는 명령어
```bash
npm run dev:web      # 웹 개발 서버만 실행
npm run storybook    # Storybook 컴포넌트 문서
npm run test:ui      # 컴포넌트 단위 테스트
```