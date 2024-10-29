## Vite 프로젝트 생성

- `pnpm`설치가 안되어있다면 설치 (v.9.9.0)*
    
    ```bash
    $ npm install -g pnpm@9.9.0
    ```
    
- 해당 경로에 하위폴더 생성없이 프로젝트 생성
    
    ```bash
    $ cd fe
    $ pnpm create vite .
    ```
    
- PWA 플러그인 설치
    
    ```bash
    $ pnpm add vite-plugin-pwa -D
    ```
    
- 종속성 설치 (v.9.9.0)
    
    ```bash
    $ pnpm install
    ```
    

## **ESLint 설정하기**

### ESLint Extension 확인
![image](https://github.com/user-attachments/assets/9dabc351-b7fd-4834-9352-c9063ce6abe6)

### 🚨 ESLint 버전 확인

[버전 8.x 사용](https://www.jadru.com/eslint-920-is-not-ready)  

❌ `eslint.config.js`
✅ `.eslintrc.cjs`

```bash
$ pnpm eslint src/App.tsx --fix

Oops! Something went wrong! :(

ESLint: 9.9.1

ESLint couldn't find an eslint.config.(js|mjs|cjs) file.

From ESLint v9.0.0, the default configuration file is now eslint.config.js.
If you are using a .eslintrc.* file, please follow the migration guide
to update your configuration file to the new format:

https://eslint.org/docs/latest/use/configure/migration-guide

If you still have problems after following the migration guide, please stop by
https://eslint.org/chat/help to chat with the team.
```

이 오류 메시지는 ESLint의 버전 9.0.0부터 기본 설정 파일이 `.eslintrc.*` 형식에서 `eslint.config.js`로 변경되었음을 나타냅니다. 

따라서, 기존의 `.eslintrc.cjs` 파일을 사용하려면, ESLint를 최신 방식에 맞게 설정 파일을 `eslint.config.js`로 변환해야 합니다.

**ESLint 9.x 버전, 특히 9.2.0 버전은 여러 가지 문제가 있어서 아직 사용하기에 안정적이지 않을 수 있습니다.** 

따라서, 문제가 계속 발생한다면 **ESLint를 8.x 버전으로 다운그레이드**하는 것이 좋습니다.


### 🚨 VSCode 셋팅

프로젝트 root경로에 `.vscode/settings.json` 생성하여 적용시킵니다.
```json
{
    "editor.codeActionsOnSave": {
        "source.fixAll.eslint": "explicit"
    },
    "eslint.workingDirectories": [{ "directory": "fe", "changeProcessCWD": true }],
    "eslint.validate": ["javascript", "javascriptreact", "typescript", "typescriptreact"]
}
```
`VSCode`의 설정에서 다음 항목들을 사용하는 이유는 **ESLint**를 올바르게 설정하고, 프로젝트의 코드 품질을 유지하며, **저장할 때 자동으로 코드를 수정**하기 위한 것입니다.

#### 1. **`editor.codeActionsOnSave`**

```json
"editor.codeActionsOnSave": {
    "source.fixAll.eslint": "explicit"
}
```
- **저장 시 자동 수정**: 이 설정은 **파일을 저장할 때 ESLint가 자동으로 코드를 수정**하도록 만듭니다. 코드 작성 후 저장 버튼을 누르기만 하면 ESLint에서 설정된 규칙에 따라 자동으로 문제를 해결합니다.
- **명시적 수정 (`"explicit"`)**: `"explicit"` 옵션을 사용하면 **명시적으로 ESLint에 설정된 규칙들만 자동으로 수정**합니다. 즉, 추가적인 규칙을 자동으로 적용하는 것이 아니라, 프로젝트에서 설정한 규칙에만 따라 자동 수정이 이루어집니다.

---

#### 2. **`eslint.workingDirectories`**

```json
"eslint.workingDirectories": [{ "directory": "fe", "changeProcessCWD": true }]
```
- **작업 디렉토리 지정**: 이 설정은 ESLint가 검사할 **작업 디렉토리(working directory)**를 지정합니다. 이 경우 `fe` 폴더가 프로젝트의 주요 작업 디렉토리로 설정됩니다.
- **CWD 변경 (`"changeProcessCWD": true`)**: `"changeProcessCWD": true`는 ESLint가 해당 디렉토리에서 **현재 작업 디렉토리(CWD)**를 변경하도록 하여, `fe` 폴더 내에서 ESLint가 제대로 동작하도록 합니다.(외부의 불필요한 파일은 건드리지 않도록 합니다.)

---

#### 3. **`eslint.validate`**

```json
"eslint.validate": ["javascript", "javascriptreact", "typescript", "typescriptreact"]
```

- **파일 형식 지정**: 이 설정은 ESLint가 검사를 적용할 파일 형식을 지정합니다. 즉, ESLint가 어떤 파일 형식에서 linting(검사)을 수행할지를 명확히 합니다.
- **지원되는 파일 형식**:
  - `javascript`: 자바스크립트 파일 (`.js`)
  - `javascriptreact`: 리액트의 자바스크립트 파일 (`.jsx`)
  - `typescript`: 타입스크립트 파일 (`.ts`)
  - `typescriptreact`: 리액트의 타입스크립트 파일 (`.tsx`)

---

![image](https://github.com/user-attachments/assets/e7b63ad9-97f5-4e55-9545-54292420db67)

### 🚨 특정 파일에서만 `import/default` 규칙 비활성화

`No default export found in imported module "@vitejs/plugin-react".eslintimport/default` 오류는 `@vitejs/plugin-react`가 default export를 지원하지 않지만 ESLint가 default export를 요구하기 때문에 발생합니다. 

이 문제는 `import/default` 규칙에서 default export를 올바르게 인식하지 못해서 발생하는 문제입니다.

해결 방법은 `import/default` 규칙을 특정 파일에서만 비활성화하거나, 이 규칙을 전역으로 비활성화하는 것입니다.

**파일별로 규칙을 다르게 적용**하려면 `.eslintrc.cjs` 파일에 `overrides`를 사용하여 `vite.config.js`에서만 `import/order` 규칙을 끕니다.

```
overrides: [
    {
      files: ['vite.config.ts', 'vite.config.js'],
      rules: {
        'import/default': 'off',
      },
    },
  ],
```

### 🚨 VSCode - `Delete CR eslint(prettier/prettier)` Error

https://guiyomi.tistory.com/134

```json
'prettier/prettier': ['error', { endOfLine: 'auto' }],
```

위 코드를 `.eslintrc.cjs` 의 rules 속성에 추가합니다.

### ✨ import 순서

```jsx
// 1. builtin 모듈 (Node.js 내장 모듈)
import path from 'path';
import fs from 'fs';

// 2. external 모듈 (외부 라이브러리)
import React from 'react';
import ReactDOM from 'react-dom';
import lodash from 'lodash';

// 3. internal 모듈 (프로젝트 내부 모듈, '@'로 시작)
import MyComponent from '@/components/MyComponent';
import apiService from '@/services/apiService';

// 4. parent 모듈 (상위 디렉토리에서 가져오는 모듈)
import utils from '../utils';
import config from '../config';

// 5. sibling 모듈 (같은 디렉토리에서 가져오는 모듈)
import styles from './styles.module.css';
import helper from './helper';

// 6. index 모듈 (현재 디렉토리의 index 파일)
import './';

// 각 그룹내에서는 알파벳 순으로 정렬
// 예를 들어, fs는 path보다 먼저 오고, React는 ReactDOM보다 먼저 옵니다.
```
```js
module.exports = {
  root: true,
  env: {
    browser: true,
    es2020: true,
    node: true,
  },
  extends: [
    'eslint:recommended',
    'plugin:@typescript-eslint/recommended',
    'plugin:react-hooks/recommended',
    'plugin:storybook/recommended',
    'plugin:import/recommended',
    'plugin:prettier/recommended',
  ],
  ignorePatterns: ['dist'],
  parser: '@typescript-eslint/parser',
  plugins: ['react-refresh', 'import'],
  rules: {
    'prettier/prettier': ['error', { endOfLine: 'auto' }],
    'react-refresh/only-export-components': ['warn', { allowConstantExport: true }],
    'import/order': [
      'warn',
      {
        groups: ['builtin', 'external', 'internal', ['parent', 'sibling', 'index']],
        pathGroups: [
          {
            pattern: 'react',
            group: 'builtin',
            position: 'before',
          },
          {
            pattern: '@*/**',
            group: 'internal',
            position: 'after',
          },
        ],
        alphabetize: { order: 'asc', caseInsensitive: true },
        'newlines-between': 'always',
      },
    ],
  },
  overrides: [
    {
      files: ['vite.config.ts', 'vite.config.js'],
      rules: {
        'import/default': 'off',
      },
    },
  ],
  settings: {
    'import/resolver': {
      alias: {
        map: [
          ['@', './'],
          ['@public', './public'],
        ],
        extensions: ['.js', '.jsx', '.ts', '.tsx', '.svg'],
      },
    },
  },
};

```

[참고 자료](https://www.jadru.com/eslint-920-is-not-ready)