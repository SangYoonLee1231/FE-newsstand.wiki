## 📚 React 무한 렌더링 및 인덱스 접근 에러 해결

### 🤔 고민 상황

React로 뉴스 데이터 롤링 컴포넌트를 개발하는 중, 두 가지 에러 상황에 직면했습니다.

- 첫 번째로는 상태를 업데이트하는 과정에서 무한 렌더링이 발생했습니다.
- 두 번째로는 `currIndex`를 이용해 배열에 접근할 때 다음과 같은 에러가 발생했습니다.

```tsx
Uncaught TypeError: Cannot read properties of undefined (reading 'url')
```

실제 문제가 발생한 코드는 다음과 같았습니다.

```tsx
setCurrIndex((prev) => (prev + 1) % news.length);
```

위 코드로 인해, 특정 조건에서 에러가 지속적으로 발생하여 컴포넌트가 정상적으로 동작하지 않았습니다.

---

### 📌 문제 원인 분석

#### 1. 무한 렌더링 원인

React에서 컴포넌트 렌더링 과정 중에 상태를 업데이트(`setState`)하면, 상태가 변할 때마다 다시 렌더링을 발생시킵니다.  
만약 컴포넌트 본문에서 조건 없이 상태를 업데이트하면 무한 렌더링이 발생하게 됩니다.

```tsx
// 컴포넌트 내부
// 임시 롤링 데이터
setLeftNews([
  // ...
]);

// 임시 롤링 데이터
setRightNews([
  // ...
]);
```

#### 2. undefined 접근 에러 원인

해당 에러는 `news` 배열 자체는 undefined가 아니지만, 배열이 비어있는 경우(초기값이 빈 배열일 때) `(prev + 1) % news.length` 연산에서 `% 0`인 상황으로 결과가 `NaN`이 되었기 때문에 일어난 에러입니다.  이후 `NaN`이 된 `currIndex`가 배열 인덱스로 사용되었을 때, `news[NaN]`라는 이상한 접근으로 인해 결국 `undefined`가 되고, `.url` 속성 접근 시에도 당연히 에러가 발생하게 됩니다.

```tsx
const [leftNews, setLeftNews] = useState<NewsItem[]>([]);
...
useEffect(() => {
  setLeftNews([...]); // 임시 데이터 세팅
}, []);
```

초깃값이 빈 배열([])이고, 한 번 렌더된 이후에 useEffect가 실행돼야 [...]가 세팅됩니다.  
<strong>즉, “컴포넌트가 처음 렌더되는 시점”에는 leftNews가 빈 배열로 남아 있을 수 있습니다.</strong>  
이때 AutoRolling 안에서 (prev+1) % news.length를 하면 0으로 나누는 상황이 생길 수 있고, 그 결과 NaN이 되어 인덱싱 오류가 납니다.

---

### 📦 에러 해결과 관련된 유용한 개념

- **상태 업데이트와 렌더링의 관계**  

  React는 상태를 업데이트할 때마다 컴포넌트를 다시 렌더링합니다.  
비록 <strong>동일한 객체를 할당했다고 하더라도</strong> 자바스크립트에서 객체나 배열은 레퍼런스(참조) 타입이므로, [...]로 새 배열을 만드는 순간, 이전과는 다른 참조(주소)를 가지기 때문에  
<strong>React는 상태가 변경되었다고 판단하고 다시 렌더링을 시도합니다.</strong>   

- **배열 길이 체크**: JavaScript에서 `%` 연산자는 나누는 수가 `0`이면 `NaN`을 반환합니다. 이때 `NaN`이 배열의 인덱스로 사용되면 해당 배열 요소는 `undefined`가 됩니다.
- **인덱스 범위 체크**: 배열을 다룰 때는 항상 배열 길이를 확인하여 인덱스가 유효한지 검사해야 합니다.

---

### ✅ 구체적 해결 방법 및 코드

#### 1️⃣ 상태 업데이트 조건 추가 (무한 렌더링 방지)

- 컴포넌트 본문이 아닌 `useEffect` 내부 또는 특정 이벤트 처리기에서만 상태를 변경합니다.

```tsx
// useEffect로 감싸주기
useEffect(() => {
    // 임시 롤링 데이터
    setLeftNews([
      // ...
    ]);

    // 임시 롤링 데이터
    setRightNews([
      // ...
    ]);
  }, []);
```

#### 2️⃣ 배열의 길이 체크 (NaN 방지)

다음과 같이 배열 길이가 0이 아닐 때만 상태를 업데이트하도록 변경합니다.

```tsx
const updateIndex = () => {
  if (!news || news.length === 0) return; // news가 빈 배열인지 체크
  setCurrIndex((prev) => (prev + 1) % news.length);
};
```

#### 3️⃣ useState의 초깃값을 빈 배열로 주지 않기

빈 배열인 경우가 존재해서 NaN이 발생하게 되므로, 애초에 초기에 useState으로 변수 선언 시 데이터를 미리 넣어줍니다.

```tsx
const [leftNews, setLeftNews] = useState<NewsItem[]>([
  // ...
])

const [rightNews, setRightNews] = useState<NewsItem[]>([
  // ...
])
```

#### 4️⃣ 렌더링 시 안전 체크 (undefined 접근 방지)

최종 렌더링 직전에 아래와 같이 조건을 추가하여 안전하게 처리합니다.

```tsx
if (!news || news.length === 0 || currIndex >= news.length) {
  return (
    <div>
      <p>뉴스 데이터가 없습니다.</p>
    </div>
  );
}
```

<br/>
