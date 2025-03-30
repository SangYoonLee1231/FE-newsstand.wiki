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

---

### 📌 문제 원인 분석

Emotion + TypeScript 환경에서 ThemeProvider로 전달한 theme를 사용할 때, **타입 선언이 따로 없으면** theme 속성을 읽지 못했다는 에러가 발생한다.  

즉, “theme 형식을 못 읽는다”는 것은 Emotion이 제공하는 Theme 인터페이스에 baseTheme/lightTheme 구조가 제대로 선언(확장)되지 않아서 생기는 문제이다.

```
어쩌구저쩌구
```

---

### 📦 에러 해결과 관련된 유용한 개념

---

### ✅ 해결 방법: 


<br/>
