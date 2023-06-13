## 기존 코드

CommonButton(전 PrimaryButton)은 재사용할 수 있도록 만든 버튼 컴포넌트다.  
prop으로 사이즈(width, height)와 background-color를 전달할 수 있도록 되어 있다.

```ts
const CommonButton = styled.button<ButtonProps>`
  border: 0.3px solid #8e8e8e;
  border-radius: 4px;
  font-size: 16px;
  width: ${({ width }) => (width ? `${width}px` : "125px")};
  height: ${({ height }) => (height ? `${height}px` : "150px")};
  cursor: pointer;
  background-color: ${({ color }) => color || "#1a237e"};
  color: #f5f5f5;

  &:hover {
    background-color: gray;
    color: #ffffff;
  }
`;
```

## 왜 바꾸려고 했는가?

배경색을 원하는 색으로 사용할 수 있지만 폰트의 컬러와 호버 이벤트가 발생했을 때의 컬러는 고정으로 되어있다.  
때문에 배경색이 폰트 컬러와 비슷하면 버튼의 텍스트가 잘 보이지 않을 수 있다.  
또한, 크기를 변경할 수 있음에도 폰트의 크기와 굵기가 고정이다.  
매우 큰 버튼이나 작은 버튼을 만들면 텍스트 크기가 조화롭지 않을 수 있다.

## 어떻게 바꾸기로 했는가?

폰트 컬러, 호버 시 컬러, 폰트 크기, 폰트 굵기도 prop으로 지정 할 수 있게 바꾸기로 했다.

## 리팩토링 결과

최종적으로 다음과 같이 수정되었다.

```ts
const CommonButton = styled.button<ButtonProps>`
  border: 0.3px solid #8e8e8e;
  border-radius: 4px;
  font-size: ${({ size }) => (size ? `${size}px` : "16px")};
  font-weight: ${({ weight }) => weight || 400};
  width: ${({ width }) => (width ? `${width}px` : "125px")};
  height: ${({ height }) => (height ? `${height}px` : "150px")};
  cursor: pointer;
  background-color: ${({ bgcolor }) => bgcolor || "#1a237e"};
  color: ${({ color }) => color || "#f5f5f5"};

  &:hover {
    background-color: ${({ hvBgcolor }) => hvBgcolor || "gray"};
    color: ${({ hvColor }) => hvColor || "#fff"};
  }
`;
```

## 자체 평가

weight, height, background-color 뿐만 아니라 font-zise, font-weight, color를 별도로 지정할 수 있게 되었고 호버 이벤트때의 background-color, color도 별도로 지정할 수 있게 되었으니 더 많은 경우에 재사용할 수 있다.
