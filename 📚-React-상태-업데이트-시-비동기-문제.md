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

### 📦 에러 해결과 관련된 유용한 개념 1

#### 함수형 상태 업데이트 (Functional state update)

- React에서 상태를 이전 상태값을 기반으로 안전하게 업데이트할 때 사용되는 방법입니다.

- setState를 사용할 때 최신 상태를 얻기 위해 상태 업데이트 함수를 사용하는 방법입니다.

___

<br/>

---

### 📦 에러 해결과 관련된 유용한 개념 2

## React 상태(setState)의 비동기적 동작 원리와 문제점

### 🤔 고민 상황

React에서 상태를 업데이트할 때, 상태값이 `setState` 호출 직후 즉시 변경되지 않고, 다음 렌더링 주기 이후에 변경된 값이 반영됩니다.

예시 상황:

```jsx
const [count, setCount] = useState(0);

const handleClick = () => {
  setCount(count + 1);
  console.log(count); // 예상과 다르게 이전 값이 출력됨
};
```

이때 예상과 달리 업데이트 전 상태값이 출력되는 현상이 발생합니다.

---

### 📌 문제 원인 분석

React의 상태 업데이트(`setState`)는 **비동기적(asynchronous)** 으로 처리됩니다.

구체적으로:

- React는 성능 최적화를 위해 여러 상태 변경을 한 번에 처리하는 **배치(batch) 업데이트** 방식으로 작동합니다.
- 상태 업데이트가 요청되면 즉시 적용되지 않고, React의 다음 렌더링 사이클에서 처리됩니다.
- 이 때문에 상태 변경 직후 상태 값을 확인하면, 아직 이전 상태 값이 유지되는 것처럼 보입니다.

---

### 📦 상태 업데이트의 비동기성과 관련된 개념

- **배치 업데이트(Batched Updates)**
  - React가 성능을 높이기 위해 여러 상태 업데이트를 묶어서 처리하는 방식입니다.
  - 이벤트 핸들러나 생명주기 메서드 내에서 연속적인 상태 변경이 발생할 때 적용됩니다.

- **상태 업데이트 큐(State Update Queue)**
  - `setState` 호출 시 상태 변경이 즉시 이루어지지 않고, 변경 요청이 React의 상태 업데이트 큐에 들어가 순차적으로 처리됩니다.

---

### ✅ 해결 방법

상태값의 최신값이 즉시 필요하다면 다음 방법 중 하나를 사용합니다.

#### 1. 함수형 업데이트 사용하기

현재 상태값에 의존하여 변경할 때는 함수형 업데이트를 사용합니다.

```jsx
setCount(prevCount => prevCount + 1);
```

이 방식은 React가 상태를 처리하는 시점의 최신 상태값을 정확히 반영합니다.

#### 2. useEffect를 통한 상태 변화 감지

상태 변경 후 값을 즉시 확인해야 한다면, `useEffect`를 이용해 상태가 바뀐 이후 시점에서 값을 확인합니다.

```jsx
useEffect(() => {
  console.log(count); // 상태가 실제로 변경된 후의 값 확인 가능
}, [count]);
```

#### 3. 임시 변수 활용

상태 변경 후 즉각적인 처리를 위해 임시 변수를 사용하여 해결할 수도 있습니다.

```jsx
const nextCount = count + 1;
setCount(nextCount);
console.log(nextCount); // 즉시 업데이트된 값 확인 가능
```

---

위 방법들을 통해 React의 비동기적 상태 업데이트를 효과적으로 관리할 수 있습니다.

<br/>
