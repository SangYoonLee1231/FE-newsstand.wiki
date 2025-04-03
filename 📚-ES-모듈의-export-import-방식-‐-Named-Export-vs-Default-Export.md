## 📚 ES 모듈의 export/import 방식 - Named Export vs Default Export 

### **🤔 고민 상황**

- Header.ts 파일에서 HeaderTitle.ts 파일을 import하려고 하는데,  

  `'"./HeaderTitle"' 모듈에 내보낸 멤버 'HeaderTitle'이(가) 없습니다. 대신 '"./HeaderTitle"에서 HeaderTitle 가져오기'를 사용하시겠습니까?` 라는 에러가 발생했습니다.

- import 코드와 export 코드는 각각 다음과 같습니다.

```ts
// Header.ts
import { HeaderTitle } from "./HeaderTitle";
```

```ts
// HeaderTitle.ts
export default HeaderTitle;
```

---

### **📌 문제 원인 분석**

에러메세지

```
‘”./HeaderTitle”’ 모듈에 내보낸 멤버 ‘HeaderTitle’이(가) 없습니다.
```

이 말의 의미는

-  Header.tsx에서는 `import { HeaderTitle } from "./HeaderTitle"`를 보고 “이 파일이 HeaderTitle이라는 이름으로 무언가를 named export했다”고 믿고 가져오려 하는데
- 실제 ./HeaderTitle.tsx 파일은 `export default HeaderTitle` 식으로 default export만 제공하고 있어서
- “그런 이름(HeaderTitle)으로 export된 건 없어”

라고 말하고 있는 것이라 합니다.

즉, 이 에러는 내가 import하는 방식과 export하는 방식이 불일치해서 생기는 에러입니다.

---

### **📦 ES 모듈의 export/import 방식 정리**

JavaScript와 TypeScript에서는 주로 다음 두 가지 방법으로 모듈을 내보내고 가져옵니다.

#### 1. Named Export (이름을 명시하는 방식)

- 모듈에서 여러 개의 값을 내보낼 때 주로 사용합니다.
- 내보낼 때 이름을 정확히 지정해야 합니다.

<br/>

📌 예시: 모듈 내보내기 (export)

```ts
// MyComponent.tsx
export const MyComponent = () => {
  return <div>Hello!</div>;
};
```

여러 개를 export하는 것도 가능합니다.

```ts
// utils.ts
export const sum = (a, b) => a + b;
export const multiply = (a, b) => a * b;
```

📌 예시: 모듈 가져오기 (import)

```ts
// 사용할 때는 중괄호 {}를 써서 가져옵니다.
import { MyComponent } from './MyComponent';
```

여러 개를 동시에 가져오는 것도 가능합니다.

```ts
import { sum, multiply } from './utils';
```

가져올 때 이름은 정확히 일치해야 합니다.

<br/>

#### 2. Default Export (기본 방식)

- 모듈에서 하나의 주요 값만 내보낼 때 주로 사용합니다.
- 하나의 모듈에서 오직 하나만 사용 가능합니다.

📌 예시: 모듈 내보내기 (export default)

```ts
// MyComponent.tsx
const MyComponent = () => {
  return <div>Hello!</div>;
};

export default MyComponent;
```

📌 예시: 모듈 가져오기 (import)

```ts
// 중괄호 없이 자유로운 이름으로 가져올 수 있습니다.
import MyComponent from './MyComponent';
```

이름을 다르게 쓰는 것도 가능합니다.

```ts
import WhateverNameYouWant from './MyComponent';
```

그렇지만, 가독성을 위해 원본 이름과 동일한 이름을 사용하는 것을 권장한다고 합니다.

---

### **✅ 해결 방법: Default Export 방식으로 통일**

- import 코드를 Default Export 방식으로 수정하였습니다.

- 수정된 import, export 코드는 각각 다음과 같습니다.

```ts
// Header.ts
import { HeaderTitle } from "./HeaderTitle";
```

```ts
// HeaderTitle.ts
export default HeaderTitle;
```

<br/>
