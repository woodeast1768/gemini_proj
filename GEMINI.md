# GEMINI.md - gemini_proj Context

이 파일은 Gemini CLI가 `gemini_proj` 프로젝트에서 작업을 수행할 때 반드시 지켜야 할 지침과 프로젝트에 대한 이해를 돕기 위한 문서입니다.

## 🚀 Project Overview
- **기술 스택:** React 19, TypeScript, Vite 7
- **목적:** 현대적인 웹 애플리케이션 개발을 위한 템플릿 프로젝트
- **아키텍처:** Vite 기반의 빠른 번들링과 HMR(Hot Module Replacement)을 활용한 프론트엔드 구조

## 🛠 Building and Running
이 프로젝트를 관리하기 위한 주요 명령어는 다음과 같습니다.

- **개발 서버 실행:** `npm run dev` (기본 포트: 5173)
- **프로젝트 빌드:** `npm run build` (TypeScript 체크 후 `dist` 폴더 생성)
- **린트 체크:** `npm run lint` (ESLint 기반 코드 품질 검사)
- **빌드 결과물 미리보기:** `npm run preview`

## 📜 Development Conventions

### 1. 코딩 스타일 및 기술 스택
- **TypeScript 우선:** 모든 신규 코드는 `.ts` 또는 `.tsx` 확장자를 사용하며, 명시적인 타입 정의를 지향합니다.
- **React Hooks:** 함수형 컴포넌트와 최신 React Hooks를 사용하여 로직을 구성합니다.
- **ESLint 및 Prettier:** 프로젝트에 설정된 ESLint 규칙(`eslint.config.js`)을 준수하여 코드 일관성을 유지합니다.

### 2. 파일 구조
- `src/`: 모든 소스 코드가 위치합니다.
- `public/`: 정적 자산(Static Assets)이 위치합니다.
- `index.html`: 애플리케이션의 진입점(Entry point)입니다.

### 3. 작업 가이드 (For Gemini)
- 새로운 기능을 추가할 때는 `src/components/` 등 적절한 위치에 파일을 생성하십시오.
- 코드를 수정하기 전에는 항상 `npm run lint`를 통해 기존 규칙을 확인하는 것이 좋습니다.
- 의존성 추가가 필요한 경우 사용자의 승인을 받은 후 `npm install`을 실행하십시오.

---
*이 문서는 프로젝트의 진행 상황에 따라 지속적으로 업데이트될 수 있습니다.*
