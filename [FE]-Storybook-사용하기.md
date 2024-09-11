## ⚙ 설치하기
[Storybook docs-install](https://storybook.js.org/docs/get-started/install)
```shell
pnpm dlx storybook@latest init
```
## 📚 스토리 작성하기

```tsx
import { Meta, StoryFn } from '@storybook/react';

import FilteringButton from './FilteringButton';

// Meta 정보를 설정하여 스토리북에서 해당 스토리의 제목과 컴포넌트를 연결
export default {
  title: 'Components/FilteringButton', // 스토리북에서 보여질 경로
  component: FilteringButton, // 렌더링할 컴포넌트
} as Meta;

// 템플릿을 정의하여 스토리를 생성
const Template: StoryFn<typeof FilteringButton> = () => <FilteringButton />;

// 각 스토리 변형을 정의
export const Default = Template.bind({});
Default.args = {
  // 여기에서 props를 정의하여 기본 필터링 버튼의 상태를 설정
};

```


## ✨ 글로벌 스타일 지정
https://storybook.js.org/recipes/styled-components
```shell
$ pnpm add -D @storybook/addon-styling
```
```ts
// main.ts
import type { StorybookConfig } from '@storybook/react-vite';

const config: StorybookConfig = {
  stories: ['../src/**/*.mdx', '../src/**/*.stories.@(js|jsx|mjs|ts|tsx)'],
  addons: [
    ( ... 생략)
    '@storybook/addon-styling'
  ],
  ( ... 생략)
};
export default config;

```
```ts
// preview.ts
import { GlobalStyles } from './../src/styles/globalStyles';
import type { Preview } from '@storybook/react';
import { withThemeFromJSXProvider } from '@storybook/addon-styling';

const preview: Preview = {
  parameters: {
    controls: {
      matchers: {
        color: /(background|color)$/i,
        date: /Date$/i,
      },
    },
  },
};

export const decorators = [
  withThemeFromJSXProvider({
    GlobalStyles, //✨
  }),
];

export default preview;

```


## 🌙 다크모드 셋팅
[Storybook docs-toolbars-and-globals](https://storybook.js.org/docs/essentials/toolbars-and-globals?renderer=vue#global-types-and-the-toolbar-annotation)
