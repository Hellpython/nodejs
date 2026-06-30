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

## 파일별 메모

### `helloWorld.js`

기본 함수 선언과 함수 내부에서 다른 함수를 호출하는 흐름을 확인합니다.

### `this.js`

Node.js module scope에서의 `this`를 확인합니다.

- top-level `this`는 `module.exports`, `exports`와 같습니다.
- 일반 함수 호출에서의 `this`는 `global`을 가리킵니다.

### `commonJS/index.js`

`require`로 다른 파일에서 export한 값을 가져와 사용하는 예제입니다.

- `var.js`에서 `odd`, `even` 문자열을 export합니다.
- `func.js`에서 숫자가 홀수인지 짝수인지 판단하는 함수를 export합니다.
- `index.js`에서 숫자와 문자열 길이를 판별해 결과를 출력합니다.

### `commonJS/require.js`

CommonJS의 `require` 동작을 확인합니다.

- `require`는 파일 상단에만 위치할 필요가 없습니다.
- `require.cache`로 load된 module cache를 확인할 수 있습니다.
- `require.main`으로 현재 실행 entry file인지 확인할 수 있습니다.

### `commonJS/dep-run.js`, `dep1.js`, `dep2.js`

두 module이 서로를 `require`하는 circular dependency 예제입니다.

순환 참조 중에는 아직 export가 끝나지 않은 module이 빈 객체처럼 보일 수 있고, Node.js가 circular dependency warning을 출력할 수 있습니다.

### `es.js/var.mjs`

ES Module 학습을 위한 `.mjs` 파일입니다. 현재는 실행 환경 확인용 빈 파일입니다.

## 확인한 실행 결과

- `node helloWorld.js`: `Hello, World`, `Hello, Node` 출력
- `node this.js`: Node.js module scope의 `this` 관계 출력
- `node commonJS/index.js`: CommonJS export/import 결과 출력
- `node commonJS/dep-run.js`: circular dependency 흐름과 warning 확인
- `node es.js/var.mjs`: 오류 없이 실행
