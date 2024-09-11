## ⚙ 설치하기
[Storybook docs-install](https://storybook.js.org/docs/get-started/install)
```shell
pnpm dlx storybook@latest init
```
<br>

## 📚 스토리 작성하기

```tsx
import { Meta, StoryFn } from '@storybook/react';

import FilteringButton from './FilteringButton';

// Meta 정보를 설정하여 스토리북에서 해당 스토리의 제목과 컴포넌트를 연결
export default {
  title: 'Components/FilteringButton', // 스토리북에서 보여질 경로
  component: FilteringButton, // 렌더링할 컴포넌트
  argTypes: {
    // 여기에 컴포넌트의 props에 대한 컨트롤을 정의
    // 예: onClick: { action: 'clicked' }
  },
} as Meta<typeof FilteringButton>;

// 템플릿을 정의하여 스토리를 생성
// 이 템플릿은 FilteringButton 컴포넌트를 렌더링하며, 모든 props를 전달
const Template: StoryFn<typeof FilteringButton> = (args) => <FilteringButton {...args} />;

// 기본 스토리 변형을 정의
export const Default = Template.bind({});
Default.args = {
  // 여기에서 props를 정의하여 기본 필터링 버튼의 상태를 설정
  // 예:
  // label: '필터',
  // isActive: false,
};

// 추가적인 스토리 변형을 정의 (예: 활성화된 상태의 필터링 버튼)
export const Active = Template.bind({});
Active.args = {
  // 예:
  // label: '필터 적용됨',
  // isActive: true,
};

// 필요에 따라 더 많은 변형을 추가할 수 있다.
```
<br>

## ✨ 글로벌 스타일 지정
(1)[addon-styling 사용 방식](https://storybook.js.org/recipes/styled-components), (2)[custom decorators 사용 방식](https://storybook.js.org/docs/writing-stories/decorators) 등이 있는데,  

처음엔 (1)addon-styling 사용 방식을 사용했지만 다크모드적용으로 (2)custom decorators 사용 방식으로 변경하였습니다.

- (1) [addon-styling 사용 방식](https://storybook.js.org/recipes/styled-components)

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
- (2) [custom decorators 사용 방식](https://storybook.js.org/docs/writing-stories/decorators)
 
💥 주의할 점

`.storybook/preview.ts` ➡ `.storybook/preview.tsx` 변경해줘야 합니다.

`import React from 'react';` 해줍니다.


<br> 

## 🌙 다크모드 셋팅

### 🚨 Provider Error
다크모드+테마를 사용하려고 만든 [커스텀 ThemeProvider](https://github.com/myBuddyGuard/BuddyGuard/wiki/%5BFE%5D-%EB%8B%A4%ED%81%AC%EB%AA%A8%EB%93%9C-%EA%B5%AC%ED%98%84:-ThemeProvider-vs-Context-API)를 스토리북에도 동일하게 적용하고 싶어서
기존 애플리케이션의 main 과 동일하게 import하여 사용했는데 아래와 같은 에러가 발생했습니다.
```
Cannot read properties of undefined (reading 'colorValues')
The component failed to render properly, likely due to a configuration issue in Storybook. Here are some common causes and how you can address them:
1. Missing Context/Providers: You can use decorators to supply specific contexts or providers, which are sometimes necessary for components to render correctly. For detailed instructions on using decorators, please visit the Decorators documentation.
2. Misconfigured Webpack or Vite: Verify that Storybook picks up all necessary settings for loaders, plugins, and other relevant parameters. You can find step-by-step guides for configuring Webpack or Vite with Storybook.
3. Missing Environment Variables: Your Storybook may require specific environment variables to function as intended. You can set up custom environment variables as outlined in the Environment Variables documentation.
```

### 💡 Storybook 전용 프로바이더 생성
1) 스토리북 환경에서만 필요한 테마 설정을 제공하면서, 실제 애플리케이션의 ThemeProvider는 그대로 유지하기 위해서 `Storybook 전용 프로바이더`를 생성합니다.
(useState, useEffect 로직 제거)
```tsx
import React from 'react';
import { ThemeProvider } from 'styled-components';
import { theme as themeValues } from '../src/styles/theme';

const { lightTheme, darkTheme } = themeValues;

// ...

export const StorybookThemeProvider: React.FC<StorybookThemeWrapperProps> = ({ children, isDarkMode = false }) => {
  const currentTheme = isDarkMode ? darkTheme : lightTheme;

  const completeTheme = {
    currentTheme,
    isDarkMode,
    toggleDarkMode: () => {}, // NOTE: 스토리북에서는 실제로 토글할 필요가 없으므로 빈 함수로 둠
    themeValues,
  };

  return <ThemeProvider theme={completeTheme}>{children}</ThemeProvider>;
};

```
2) `preview.tsx`파일을 수정하여 해당 프로바이더를 사용합니다.
```tsx
import { StorybookThemeProvider } from './StorybookThemeProvider';

// ...
export const decorators = [
  (Story, context) => (
    <StorybookThemeProvider isDarkMode={context.globals.theme === 'dark'}>
      <GlobalStyles />
      <Story />
    </StorybookThemeProvider>
  ),
];
```

### 툴바 적용

![image](https://github.com/user-attachments/assets/94d00faf-efb6-4019-9c61-28bc54783c83)
이런 식으로 확인해볼 수 있는 툴바를 넣으면 간편하게 테스트 해볼 수 있습니다.
[Storybook docs-toolbars-and-globals](https://storybook.js.org/docs/essentials/toolbars-and-globals?renderer=vue#global-types-and-the-toolbar-annotation)
```tsx
// preview.tsx
// ...
export const globalTypes = {
  theme: {
    name: 'Theme',
    description: 'Global theme for components',
    defaultValue: 'light',
    toolbar: {
      title: 'Theme',
      icon: 'circlehollow',
      items: ['light', 'dark'],
      dynamicTitle: true,
    },
  },
};
```