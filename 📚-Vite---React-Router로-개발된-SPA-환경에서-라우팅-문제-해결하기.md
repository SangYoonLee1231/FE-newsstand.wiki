## 📚 Vite + React Router로 개발된 SPA 환경에서 라우팅 문제(새로고침 시 응답 지연 또는 404 오류) 해결하기

### **🤔 고민 상황**

- **환경**: Vite + React Router를 사용한 SPA 환경

- **문제**:

  - React Router를 통해 /press-list, /press-grid 같은 URL로 페이지를 전환하는 구조를 구현 중

  - 브라우저 주소창에서 직접 URL을 입력하거나 페이지 새로고침을 하면 **응답이 매우 느리거나 404 오류가 발생합니다.**

---

### **📌 문제 원인 분석**

React Router를 사용하는 **클라이언트 사이드 라우팅** 방식은 다음과 같은 특징이 있다고 합니다.

- 실제 라우팅은 서버가 아니라 브라우저의 자바스크립트가 수행합니다.

- 사용자가 버튼을 클릭하여 페이지를 이동하면, 브라우저에서 JS가 라우트를 즉시 처리합니다.

그러나 브라우저 주소창에서 URL을 직접 입력하거나 새로고침하면, 브라우저는 서버에 다음과 같은 요청을 보냅니다.

```
GET /press-grid
```

이때 **Vite Dev Server**는 기본적으로 이 요청을 **정적 파일 요청**으로 이해하고,

/press-grid.html 또는 /press-grid/index.html과 같은 실제 파일이 있는지 찾습니다.

당연히 이러한 정적 파일은 존재하지 않으므로, 서버는 **404 오류를 반환하거나 응답을 지연**시킵니다.

---

### **✅ 첫 번째 해결 방법: History Fallback 적용**

이 문제를 해결하기 위해 SPA 환경에서 사용하는 전형적인 해결책인 **History Fallback**을 적용하는 방법이 있다고 합니다.

History Fallback이란, **서버가 모든 요청을 index.html 파일로 응답**하고,

실제 라우팅 처리는 클라이언트의 JS(React Router)가 하도록 하는 방식이라 합니다.

즉, 사용자가 /press-grid 주소로 직접 접속하거나 새로고침을 해도:

```
서버 → index.html 제공 → React Router가 /press-grid 컴포넌트 렌더링
```

이렇게 동작하도록 서버를 구성하면 됩니다.

---

### **🚧 Vite에서 History Fallback 설정하기**

Vite 4.x 이상에서는 일부 환경에서 자동 fallback이 지원되지만, 종종 명시적 설정이 필요할 수 있습니다.

이때는 connect-history-api-fallback이라는 미들웨어를 사용하여 명시적으로 서버 설정을 해줍니다.

**🔧 1. 설치**

```
npm install --save-dev connect-history-api-fallback @types/connect-history-api-fallback @types/connect
```

- @types/connect-history-api-fallback은 타입스크립트 타입 지원을 위한 패키지입니다.

- 추가로 @types/connect도 설치하여 타입 충돌을 방지해야 합니다.

**🔧 2. vite.config.ts 수정 (최종 코드)**

```ts
import { defineConfig, PluginOption } from 'vite';
import react from '@vitejs/plugin-react';
import history from 'connect-history-api-fallback';
import type { NextHandleFunction } from 'connect';

export default defineConfig({
  plugins: [react(), devSpaFallback()],
});

function devSpaFallback(): PluginOption {
  return {
    name: 'single-page-application-fallback',
    configureServer(server) {
      server.middlewares.use(
        history() as unknown as NextHandleFunction // 타입 단언으로 호환성 문제 해결
      );
    },
  };
}
```

**🔍 코드 설명**

- connect-history-api-fallback은 Express 타입을 기반으로 작성된 미들웨어인데,

- Vite는 내부적으로 Connect 기반 미들웨어를 사용하기 때문에 타입 충돌이 발생합니다.

- 이 문제는 미들웨어를 unknown → NextHandleFunction으로 강제로 캐스팅(타입 단언)하여 해결할 수 있습니다.

---

### **🚨 Side Effect (추가 에러 발생)**

- Vite의 **server.middlewares.use(...)**에 connect-history-api-fallback 미들웨어를 사용할 때, 타입 충돌이 발생!

- connect-history-api-fallback은 Express 타입 기반으로 작성된 미들웨어이지만, Vite는 내부적으로 Connect 기반 미들웨어 체인을 사용한다고 합니다.

- 따라서 타입스크립트가 RequestHandler 타입(Express)을 Connect.NextHandleFunction으로 인식하지 못해 타입 에러가 발생하는 것이라 합니다. (이해가 잘 되진 않음)

- 아래 코드와 같이 connect-history-api-fallback의 미들웨어를 unknown → NextHandleFunction으로 강제로 캐스팅하면 타입 오류를 해결할 수 있다고 하는데, 그렇게 해도 문제가 해결이 되지 않았습니다.

- Vite가 Html 파일을 JS로 해석하려 하는 다른 문제 발생 → vite에 맞춤 설정을 해주니 또 타입 에러 발생 → 악순한의 반복 그리고 점점 복잡해져가는 코드..😨
 
```ts
// vite.config.ts
import { defineConfig, PluginOption } from 'vite';
import react from '@vitejs/plugin-react';
import history from 'connect-history-api-fallback';
import type { NextHandleFunction } from 'connect'; // 👈 Connect 미들웨어 타입

export default defineConfig({
  plugins: [react(), devSpaFallback()],
});

function devSpaFallback(): PluginOption {
  return {
    name: 'single-page-application-fallback',
    configureServer(server) {
      server.middlewares.use(
        history() as unknown as NextHandleFunction // 👈 핵심: 타입 단언
      );
    },
  };
}
```

뭔가 잘못된 길로 가고 있는 것 같아 이 방법은 포기하고, 다른 해결책을 찾아보았습니다.

---

### **✅ 다른 해결 방법 모색: HashRouter 적용 → 동작 확인 테스트**

- HashRouter는 URL에 #을 붙여서(/#/about) 브라우저의 hash 부분만 바꾸기 때문에 서버는 항상 루트 페이지(/)만 응답하면 된다고 합니다.

- 그래서 새로고침해도 에러가 나지 않는다고 합니다.

- 그런데, ChatGPT 도움으로 App 테스트 코드를 작성하여 라우팅을 테스트해 보았는데, HashRouter와 BrowserRouter 모두 잘 동작합니다. (???)

```ts
// index.tsx
createRoot(document.getElementById("root")!).render(
  <StrictMode>
    <ThemeProvider theme={theme}>
      <ResetStyles />
      <GlobalStyles />
      {/* */}
      <BrowserRouter>
        <App />
      </BrowserRouter>
      {/* */}
    </ThemeProvider>
  </StrictMode>
);

```

```tsx
// App.tsx
import { Routes, Route, Link } from "react-router-dom";

export default function App() {
  return (
    <div style={{ padding: '20px' }}>
      <h1>Test HashRouter</h1>
      <nav>
        <Link to="/">홈</Link> |
        <Link to="/press-grid">프레스 그리드</Link> |
        <Link to="/press-list">프레스 리스트</Link>
      </nav>

      <Routes>
        <Route path="/" element={<div>Home Page</div>} />
        <Route path="/press-grid" element={<div>PressGridPage</div>} />
        <Route path="/press-list" element={<div>PressListPage</div>} />
        <Route path="*" element={<div>Not Found</div>} />
      </Routes>
    </div>
  );
}
```

- 그리고 테스트를 진행해보면서 PressListPage 컴포넌트만 정상적으로 동작하지 않고, PressGridPage 컴포넌트는 잘 랜더링 되는 것을 알 수 있었습니다.

- 뭔가 이상해서 PressListPage 컴포넌트를 확인해보았습니다. 그랬더니

```tsx
// PressListPage.tsx
/** @jsxImportSource @emotion/react */ // Emotion 사용 시 (선택)
import React, { FC } from "react"; // 리액트 및 타입 정의 import
import styled from "@emotion/styled"; // styled-components or emotion 사용 시 (선택)

interface MyComponentProps {
  // 컴포넌트에 필요한 props 타입을 정의
  title?: string;
}

const PressList: FC<MyComponentProps> = ({ title }) => {
  return (
    <Container>
      <h1>Press List Page {title}</h1>
      <PressList />
    </Container>
  );
};

export default PressList;
```

```tsx
// PressList.tsx
/** @jsxImportSource @emotion/react */ // Emotion 사용 시 (선택)
import React, { FC } from "react"; // 리액트 및 타입 정의 import
import styled from "@emotion/styled"; // styled-components or emotion 사용 시 (선택)

interface MyComponentProps {
  // 컴포넌트에 필요한 props 타입을 정의
  title?: string;
}

const PressList: FC<MyComponentProps> = ({ title }) => {
  return (
    <Container>
      <h1>Press List {title}</h1>
      <PressList /> {/* ?????? */}
    </Container>
  );
};

export default PressList;
```

- PressListPage 컴포넌트의 자식 컴포넌트 PressList에서 자기 컴포넌트를 재귀호출(?)하고 있는 것이 아닌가..

- 이걸 지웠더니 해결되었습니다. (허무..) 이게 원인이라니

- 컴포넌트에 특정 컴포넌트를 불러올 때 해당 경로에 컴포넌트가 존재하는 지, 경로가 잘못되지는 않았는지 꼭 확인해 봐야겠습니다.

<br/>