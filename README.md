# Node.js Study

Node.js 기본 문법과 module system을 직접 실행하며 정리한 학습용 repository입니다.

## 학습 내용

- Node.js에서 JavaScript 파일 실행하기
- 함수 선언과 호출 흐름 확인하기
- Node.js의 top-level `this`, `exports`, `module.exports`, `global` 관계 확인하기
- CommonJS의 `require`, `exports`, `module.exports` 사용하기
- `require.cache`, `require.main` 동작 확인하기
- CommonJS circular dependency가 어떻게 평가되는지 확인하기
- ES Module `.mjs` 파일 실행 환경 확인하기

## 폴더 구조

```text
.
├── helloWorld.js
├── this.js
├── commonJS/
│   ├── dep-run.js
│   ├── dep1.js
│   ├── dep2.js
│   ├── func.js
│   ├── index.js
│   ├── require.js
│   └── var.js
└── es.js/
    └── var.mjs
```

## 실행 방법

별도 package 설치 없이 Node.js만 있으면 실행할 수 있습니다.

```bash
node helloWorld.js
node this.js
node commonJS/index.js
node commonJS/require.js
node commonJS/dep-run.js
node es.js/var.mjs
```

