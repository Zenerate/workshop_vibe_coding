# React Boilerplate Design — 바이브코딩 워크숍용

## 목적

비개발자가 바이브코딩(AI 기반 코딩)으로 1-2시간 안에 무언가를 만들어서 화면 공유로 발표하는 워크숍에서 사용할 React 보일러플레이트. 실제 배포용이 아님.

## 기술 스택

- **Vite** — 빌드 도구
- **React 19** + **TypeScript**
- **Tailwind CSS v4** — 스타일링
- **ESLint** — Vite 기본 제공 린팅

포함하지 않는 것: 라우팅, 상태관리 라이브러리, 테스트 프레임워크, CI/CD

## 프로젝트 구조

```
workshop_vibe_coding/
├── index.html
├── package.json
├── tsconfig.json
├── vite.config.ts
├── src/
│   ├── main.tsx          # 엔트리포인트
│   ├── App.tsx           # 메인 컴포넌트 (여기서 작업 시작)
│   └── index.css         # Tailwind 임포트
└── public/
    └── (정적 파일)
```

## App.tsx 초기 내용

```tsx
function App() {
  return (
    <div className="min-h-screen bg-gray-100 flex items-center justify-center">
      <h1 className="text-3xl font-bold text-gray-800">
        여기서부터 시작하세요!
      </h1>
    </div>
  )
}

export default App
```

- 화면 중앙에 시작 메시지 표시
- Tailwind 작동 확인 가능한 최소 스타일 포함
- 참가자가 AI에게 "이 화면을 OOO로 바꿔줘"라고 바로 시작 가능

## 설계 원칙

- **최소한의 파일** — AI가 프로젝트 구조를 빠르게 파악할 수 있도록
- **단일 시작점** — App.tsx 하나에서 모든 작업 시작
- **즉시 실행 가능** — `npm install && npm run dev`로 바로 개발 서버 시작
