## 📚 이벤트 핸들링 함수 선언 위치 결정하기 (부모 vs 자식 컴포넌트)

### **🤔 고민 상황**

- 이벤트 핸들링 함수를 작성할 때, 이 함수를 부모 컴포넌트(PressGrid)**에 선언해야 할지 아니면 자식 컴포넌트(PressGridElem)에 선언해야 할지 고민이 생겼습니다.
- Grid 영역에서 특정 언론사를 클릭하는 이벤트가 발생했을 때, 클릭된 요소의 데이터를 활용하여 추가적인 액션(구독하기 버튼 등장, 구독 및 해지 등)을 취해야 하는 상황이었습니다.

```ts
// 예시로 현재 고민 중인 코드 위치 (자식 컴포넌트)
const PressGridElem: FC<MyComponentProps> = ({ dataId, logoDark, logoLight }) => {
  const handleOnClick = (e: React.MouseEvent<HTMLDivElement>) => {
    console.log(`Clicked ID: ${dataId}`);
  };

  return (
    <Container onClick={handleOnClick}>
      <img src={logoDark} alt="Logo" />
    </Container>
  );
};
```

---

### 📌 문제 원인 분석

- 에러가 발생한 상황은 아니었으나, 이벤트 핸들링 함수의 위치에 따라 컴포넌트의 역할 및 책임이 달라지는 점을 고려하지 않으면 추후 코드 관리 및 확장에 어려움이 발생할 수 있습니다.
- 특히, 이벤트로 인해 변경되는 데이터가 전역 상태 관리나 부모 컴포넌트의 상태 관리와 관련이 깊다면 잘못된 위치 선정은 상태 관리 로직의 복잡성을 증가시킬 수 있습니다.

```
"이벤트 핸들러 함수가 잘못된 위치에 선언되어 상태 관리가 복잡해지는 상황을 초래할 수 있습니다."
```

---

### 📦 에러 해결과 관련된 유용한 개념

- **단일 책임 원칙(SRP)**: 각 컴포넌트는 하나의 책임을 가져야 하며, 이벤트 핸들링 로직도 각 컴포넌트의 책임에 맞게 위치해야 합니다.
- **프레젠테이션 컴포넌트 vs 컨테이너 컴포넌트**:
  - 프레젠테이션 컴포넌트는 UI를 보여주는 것만 담당하고 독립적인 상태나 로직을 최소화해야 합니다.
  - 컨테이너 컴포넌트는 상태 관리, 이벤트 처리 등의 로직을 담당하며 프레젠테이션 컴포넌트에 데이터를 전달합니다.

---

### ✅ 해결 방법 

#### **부모 컴포넌트에서 선언**하는 것이 적합한 경우
  - 이벤트 핸들러가 자식 컴포넌트의 경계를 넘어 부모 컴포넌트 또는 전역 상태에 영향을 미칠 때
  - 다수의 자식 컴포넌트가 동일한 이벤트 핸들러 로직을 공유할 때
  
```tsx
// 부모 컴포넌트에서 관리할 때의 코드 예시
const PressGrid = () => {
  const handlePressClick = (id: number) => {
    console.log(`PressGridElem clicked with id: ${id}`);
  };

  return (
    <div>
      {data.map(({ pid, logoDark }) => (
        <PressGridElem
          key={pid}
          dataId={pid}
          logoDark={logoDark}
          onClick={() => handlePressClick(pid)}
        />
      ))}
    </div>
  );
};
```

#### **자식 컴포넌트에서 선언**하는 것이 적합한 경우
  - 클릭 이벤트가 자식 컴포넌트의 내부에서만 의미가 있을 때
  - 자식 컴포넌트가 독립적으로 동작하며 외부 상태에 영향을 미치지 않을 때

```tsx
// 자식 컴포넌트 내부에서만 동작하는 경우의 코드 예시
const PressGridElem: FC<MyComponentProps> = ({ dataId, logoDark }) => {
  const handleClick = () => {
    console.log(`Clicked item id: ${dataId}`);
  };

  return (
    <Container onClick={handleClick}>
      <img src={logoDark} alt="Logo" />
    </Container>
  );
};
```

---

결론적으로, 필자는 자식 컴포넌트 각각이 독립적으로 동작하고, 연관이 있는 구독자 상태도 Context API로 관리되고 있기에, 자식 컴포넌트에 이벤트 핸들러 함수를 작성하였습니다.  

이벤트 핸들링 함수 선언 위치는 해당 이벤트가 미치는 영향을 명확히 하고 컴포넌트의 역할과 책임을 명시하는 방향으로 결정하는 것이 중요하다고 합니다.
