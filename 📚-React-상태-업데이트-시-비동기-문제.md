## 📚 React 상태 업데이트 시 비동기 문제

### **🤔 고민 상황**

- React에서 뉴스 항목을 롤링(슬라이드)하는 애니메이션을 구현하려고 했습니다.

- 구현 도중 prevIndex가 0에서 변하지 않거나, prevIndex와 currIndex가 제대로 업데이트되지 않고 계속해서 0과 1로만 반복되는 부자연스러운 전환 현상이 발생했습니다.

```ts
const updateIndexWithSlide = () => {
  if (!news || news.length === 0) return;
  const newIndex = (currIndex + 1) % news.length;
  setPrevIndex(currIndex);
  setCurrIndex(newIndex);
  
  setTimeout(() => {
    setPrevIndex(null);
    startTimeRef.current = Date.now();
  }, 500);
};
```

---

### 📌 문제 원인 분석

- React의 상태 업데이트(setState)는 비동기적으로 동작하기 때문에 상태값이 즉시 변경되지 않고, 리렌더링 이후에 최신값으로 반영됩니다.
- 따라서 위 코드에서 직접적으로 `currIndex`를 참조하면 항상 초기값 또는 이전 렌더링 시 캡처된 값만을 참조하기 때문에, 상태가 제대로 업데이트되지 않고 고정됩니다.

---

### ✅ 해결 방법:

- 상태 업데이트를 함수형 업데이트 방식을 사용하여 항상 최신 상태값을 얻도록 수정합니다.

```ts
const updateIndexWithSlide = () => {
  if (!news || news.length === 0) return;
  
  // -- 주목 --
  setCurrIndex((prevCurrIndex) => {
    setPrevIndex(prevCurrIndex); // 이전 상태값을 prevIndex에 저장
    return (prevCurrIndex + 1) % news.length; // 최신 상태를 기준으로 새 인덱스 계산
  });

  setTimeout(() => {
    setPrevIndex(null);
    startTimeRef.current = Date.now();
  }, 500);
};
```

이렇게 하면, React의 비동기적인 상태 업데이트를 고려한 올바른 상태 관리가 가능해집니다.

---

### 📦 에러 해결과 관련된 유용한 방식

- <strong>함수형 상태 업데이트 (Functional state update)</strong>
  - React에서 상태를 이전 상태값을 기반으로 안전하게 업데이트할 때 사용되는 방법입니다.
  - setState를 사용할 때 최신 상태를 얻기 위해 상태 업데이트 함수를 사용하는 방법입니다.

<br/>
