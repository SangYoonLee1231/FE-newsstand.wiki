## 📚 제목

### **🤔 고민 상황**

-  CSS emotion의 theme을 사용하여 다크 모드를 구현하는 중인데, `'Theme' 형식에 'typo' 속성이 없습니다.ts(2339)` 라는 에러가 난다.

```ts
// Header.tsx
const Container = styled.header`
  display: flex;
  justify-content: space-between;
  width: 100%;
  height: 2rem;
  border: 1px solid #ccc;
  padding: 1rem;
  font-size: ${({ theme }) => theme.typo.bold24.fontSize}; // 'Theme' 형식에 'typo' 속성이 없습니다.
  font-weight: ${({ theme }) => theme.typo.bold24.fontWeight}; // 'Theme' 형식에 'typo' 속성이 없습니다.
  color: ${({ theme }) => theme.colors.black}; // 'Theme' 형식에 'colors' 속성이 없습니다.
`;

```

참고로 theme 관련 코드는 아래와 같다. (darkTheme.ts 생략)

```ts
// baseTheme.ts
export const typo = {
  bold24: { fontWeight: 700, fontSize: "24px", lineHeight: "auto" },
  bold16: { fontWeight: 700, fontSize: "16px", lineHeight: "auto" },
  bold14: { fontWeight: 700, fontSize: "14px", lineHeight: "auto" },
  bold12: { fontWeight: 700, fontSize: "12px", lineHeight: "auto" },
  medium16: { fontWeight: 500, fontSize: "16px", lineHeight: "22px" },
  medium14: { fontWeight: 500, fontSize: "14px", lineHeight: "auto" },
  medium12: { fontWeight: 500, fontSize: "12px", lineHeight: "auto" },
  regular14: { fontWeight: 400, fontSize: "14px", lineHeight: "auto" },
  regular12: { fontWeight: 400, fontSize: "12px", lineHeight: "auto" },
};

export const radius = {
  full: "999px",
  medium: "8px",
};

export const shadow = {
  popup:
    "rgba(20, 33, 43, 0.02) 0px 2px 2px, rgba(20, 33, 43, 0.08) 0px 2px 18px",
};

export const grayscale = {
  white: "#FFFFFF",
  whiteAlt: "#FFFFFFB3",
  gray50: "#F5F7F9",
  gray100: "#D2DAE0",
  gray200: "#879298",
  gray300: "#6E8091",
  gray400: "#5F6E76",
  gray500: "#4B5966",
  black: "#14212B",
};

export const blue = {
  blue100: "#7890E7",
  blue500: "#4362D0",
};


```

```ts
// lightTheme.ts
import { typo, radius, shadow, grayscale, blue } from "./baseTheme";

const baseTheme = {
  typo,
  radius,
  shadow,
};

// lightTheme 색상 정의
const lightTheme = {
  ...baseTheme,
  colors: {
    grayscale,
    blue,
    text: {
      strong: "#14212B",
      bold: "#4B5966",
      default: "#5F6E76",
      weak: "#879298",
      whiteDefault: "#FFFFFF",
      whiteWeak: "#FFFFFFB3",
      point: "#4362D0",
    },
    surface: {
      default: "#FFFFFF",
      alt: "#F5F7F9",
      brandDefault: "#4362D0",
      brandAlt: "#7890E7",
    },
    border: {
      bold: "#D2DAE0",
      default: "#D2DAE0",
    },
  },
  border: {
    default: "1px solid #D2DAE0",
  },
};

export default lightTheme;
```

---

### 📌 문제 원인 분석

Emotion + TypeScript 환경에서 ThemeProvider로 전달한 theme를 사용할 때, **타입 선언이 따로 없으면** theme 속성을 읽지 못했다는 에러가 발생한다.  

즉, “theme 형식을 못 읽는다”는 것은 Emotion이 제공하는 Theme 인터페이스에 baseTheme/lightTheme 구조가 제대로 선언(확장)되지 않아서 생기는 문제이다.

---

### ✅ 해결 방법: 

프로젝트에 Emotion용 타입 선언 파일을 하나 만들고, 그 안에 Theme 인터페이스를 정의(또는 확장)해야 한다.  

예를 들어, 프로젝트 최상위나 src 내부에 emotion.d.ts같은 파일을 하나 만든 뒤 다음 코드를 넣는다.

```ts
// emotion.d.ts (혹은 원하는 파일명) 
import "@emotion/react";     // 꼭 필요

// baseTheme.tsx, lightTheme.tsx, darkTheme.tsx 에서 export된 객체 모양에 맞춰줍니다.
declare module "@emotion/react" {
  export interface Theme {
    typo: {
      bold24: { fontWeight: number; fontSize: string; lineHeight: string };
      bold16: { fontWeight: number; fontSize: string; lineHeight: string };
      bold14: { fontWeight: number; fontSize: string; lineHeight: string };
      bold12: { fontWeight: number; fontSize: string; lineHeight: string };
      medium16: { fontWeight: number; fontSize: string; lineHeight: string };
      medium14: { fontWeight: number; fontSize: string; lineHeight: string };
      medium12: { fontWeight: number; fontSize: string; lineHeight: string };
      regular14: { fontWeight: number; fontSize: string; lineHeight: string };
      regular12: { fontWeight: number; fontSize: string; lineHeight: string };
    };
    radius: {
      full: string;
      medium: string;
    };
    shadow: {
      popup: string;
    };
    colors: {
      grayscale: {
        white: string;
        whiteAlt: string;
        gray50: string;
        gray100: string;
        gray200: string;
        gray300: string;
        gray400: string;
        gray500: string;
        black: string;
      };
      blue: {
        blue100: string;
        blue500: string;
      };
      text: {
        strong: string;
        bold: string;
        default: string;
        weak: string;
        whiteDefault: string;
        whiteWeak: string;
        point: string;
      };
      surface: {
        default: string;
        alt: string;
        brandDefault: string;
        brandAlt: string;
      };
      border: {
        bold: string;
        default: string;
      };
    };
    border: {
      default: string;
    };
  }
}
```

---

### 📦 에러 해결과 관련된 유용한 개념

#### 타입 선언 파일을 인식시키는 조건

1. 파일은 반드시 TypeScript가 포함된 폴더(일반적으로 src/ 안) 안에 있거나, tsconfig.json의 include 경로에 들어 있어야 한다.
2. 파일 이름이 .d.ts(declaration file) 확장자로 끝나야 한다.

<br/>
