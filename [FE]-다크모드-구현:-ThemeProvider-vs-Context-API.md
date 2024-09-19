React 애플리케이션에서 다크모드를 구현하는 두 가지 주요 방법인 `Context API`와 `styled-components의 ThemeProvider`를 비교하여 정리해보겠습니다.


## `ThemeProvider` 선택 이유

기존에는 다크모드를 사용하기 위해서 ContextAPI와 ContextProvider를 사용하여 다크모드를 전역적으로 관리해주는 식으로 사용하였습니다.

하지만 이번 프로젝트에서 `styled-components의 ThemeProvider`를 선택한 주요 이유는 아래와 같습니다.

1. **기존 코드와의 일관성**: `main.tsx`와 Storybook의 `preview.tsx`에서 이미 사용 중이었기 때문에 별도의 다크모드 프로바이더를 만들기보다는, 
사용하고 있던 `ThemeProvider`를 확장하여 사용하는 것이 더 적합하다고 판단
2. **코드 중복 방지**: 기존 `ThemeProvider`를 확장하여 사용 가능
3. **중앙화된 테마 관리**: 컴포넌트들이 테마 정보에 쉽게 접근 가능
4. **일관된 디자인 시스템**: 전체 애플리케이션에 걸쳐 일관된 디자인 시스템 구축 용이
5. **성능 최적화**: styled-components와의 최적화로 불필요한 리렌더링 최소화

<br/>

## `ThemeProvider` vs `Context API` 비교

### **1. 목적과 특화성**

- `💄ThemeProvider` 
  - styled-components에서 제공하는 라이브러리의 일부
  - 스타일링을 위한 테마 관리에 특화
  - 디자인 시스템 구현에 최적화

- `💎Context API`
  - React의 내장 기능 중 일반적인 상태 관리 도구
  - 다양한 종류의 데이터를 공유하는 데 사용

### **2. 사용 편의성과 통합**

- `💄ThemeProvider`
  - styled-components와 추가 설정 없이 즉시 사용 가능
  - `useTheme` 훅으로 쉬운 테마 접근
  - CSS-in-JS 스타일링과 자연스럽게 통합

- `💎Context API`
  - 컨텍스트 직접 생성 및 Provider 설정 필요

### **3. 성능 최적화**

- `💄ThemeProvider`
  - 테마 변경 시 필요한 컴포넼트만 효율적으로 리렌더링
  - 내부적으로 메모이제이션 사용

- `💎Context API`
  - 컨텍스트 값 변경 시 모든 하위 컴포넌트가 리렌더링 될 수 있음
  - 추가적인 최적화 작업 필요(`useMemo`, `useCallback` 등)

## 코드 예시: ThemeProvider vs Context API

### ThemeProvider 사용
```jsx
import { ThemeProvider } from 'styled-components';

const App = () => (
  <ThemeProvider theme={currentTheme}>
    <YourComponents />
  </ThemeProvider>
);

const StyledComponent = styled.div`
  background-color: ${props => props.theme.backgroundColor};
`;
```

### Context API 사용
```jsx
import React, { createContext, useContext, useState } from 'react';

const ThemeContext = createContext();

const ThemeProvider = ({ children }) => {
  const [theme, setTheme] = useState(lightTheme);
  return (
    <ThemeContext.Provider value={{ theme, setTheme }}>
      {children}
    </ThemeContext.Provider>
  );
};

const YourComponent = () => {
  const { theme } = useContext(ThemeContext);
  return <div style={{ backgroundColor: theme.backgroundColor }}></div>;
};
```

## useTheme 훅
styled-components는 useTheme 훅을 제공하여 어느 컴포넌트에서든 현재 테마 정보에 쉽게 접근할 수 있게 합니다. 
Context API의 useContext 훅과 유사한 기능을 합니다.

styled-components의 `useTheme` 훅 사용 예시:

```jsx
import { useTheme } from 'styled-components';

const MyComponent = () => {
  const theme = useTheme();
  return <div style={{ color: theme.textColor }}>테마 색상 적용</div>;
};
```

## 결론
- **ThemeProvider**는 styled-components 프로젝트에서 테마 관리와 다크모드 구현에 더 특화되어 있으며, 사용이 간편하고 성능 최적화가 잘 되어 있습니다.
- **Context API**는 더 범용적이고 유연한 상태 관리를 제공하지만, 테마 관리를 위해 추가적인 구현과 최적화 작업이 필요할 수 있습니다.
- 현재 프로젝트 상황에서는 복잡한 상태 관리가 필요하지 않으며,`ThemeProvider`가 코드의 일관성, 성능, 유지보수 측면에서 더 적합하다고 판단했습니다!

![view-color-issue](https://github.com/user-attachments/assets/c12bceb7-375d-43f9-aa40-d72107e8d3d0)
