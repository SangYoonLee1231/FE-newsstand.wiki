## 📚 Vite + React Router로 개발된 SPA 환경에서 라우팅 문제(새로고침 시 응답 지연 또는 404 오류) 해결하기

<br/>

다음은 **Vite 환경에서 React Router로 개발된 SPA에서 라우팅 문제(새로고침 시 응답 지연 또는 404 오류)를 해결하는 방법**을 정리한 내용입니다.

---

### **🤔 고민 상황**

**환경**: Vite + React Router를 사용한 SPA

**문제**:

- React Router를 통해 /press-list, /press-grid 같은 URL로 페이지를 전환하는 구조를 구현.

- 페이지 내부에서 버튼 클릭으로 라우트를 전환하면 잘 작동하지만,

- 브라우저 주소창에서 직접 URL을 입력하거나 페이지 새로고침을 하면 **응답이 매우 느리거나 404 오류 발생**.

---

### **📌 문제 원인 분석**

React Router를 사용하는 **클라이언트 사이드 라우팅** 방식은 다음과 같은 특징이 있습니다.

•	실제 라우팅은 서버가 아니라 브라우저의 자바스크립트가 수행합니다.

•	사용자가 버튼을 클릭하여 페이지를 이동하면, 브라우저에서 JS가 라우트를 즉시 처리합니다.

그러나 브라우저 주소창에서 URL을 직접 입력하거나 새로고침하면, 브라우저는 서버에 다음과 같은 요청을 보냅니다:

```
GET /press-grid
```

이때 **Vite Dev Server**는 기본적으로 이 요청을 **정적 파일 요청**으로 이해하고,

/press-grid.html 또는 /press-grid/index.html과 같은 실제 파일이 있는지 찾습니다.

당연히 이러한 정적 파일은 존재하지 않으므로, 서버는 **404 오류를 반환하거나 응답을 지연**시킵니다.

---

### **✅ 해결 방법: History Fallback 적용**

이 문제를 해결하려면 SPA 환경에서 사용하는 전형적인 해결책인 **History Fallback**을 적용해야 합니다.

•	History Fallback이란, **서버가 모든 요청을 index.html 파일로 응답**하고,

실제 라우팅 처리는 클라이언트의 JS(React Router)가 하도록 하는 방식입니다.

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

•	@types/connect-history-api-fallback은 타입스크립트 타입 지원을 위한 패키지입니다.

•	추가로 @types/connect도 설치하여 타입 충돌을 방지합니다.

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

•	connect-history-api-fallback은 Express 타입을 기반으로 작성된 미들웨어인데,

Vite는 내부적으로 Connect 기반 미들웨어를 사용하기 때문에 타입 충돌이 발생합니다.

•	타입스크립트에서 발생하는 이 문제는 미들웨어를 unknown → NextHandleFunction으로 강제로 캐스팅(타입 단언)하여 해결합니다.

---

**🎯 결과 및 기대 효과**

위와 같이 History Fallback을 설정하면:

•	브라우저에서 /press-grid나 /press-list 등의 URL을 직접 입력하거나 새로고침해도 더 이상 404 오류가 발생하지 않습니다.

•	React Router가 항상 정상적으로 해당 라우트에 대응하는 컴포넌트를 렌더링합니다.

•	따라서 사용자 경험(UX)도 크게 향상됩니다.
