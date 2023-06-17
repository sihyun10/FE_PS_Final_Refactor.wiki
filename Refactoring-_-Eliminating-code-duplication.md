## 기존 코드 설명

기존의 코드에서는 서버에서 받은 데이터를 통채로 store의 배열에 순서대로 저장해놓고,  
각 컴포넌트에서 pdf의 id(순서)를 체크해서 해당되는 데이터를 가져와 사용하는 방식을 사용하고 있다.

그 결과, 아래와 같이 각 컴포넌트마다 id를 체크하는 로직이 필요하다.

```ts
// Location.tsx
// 데이터에서 주소 정보를 불러오려고 하는 경우

useEffect(() => {
  if (!id) {
    console.log("URL에 아이디가 제공되지 않았습니다.");
    return;
  }
  const parsedId: number = +id;
  const selectedItem: any = responseItems.find((item) => item.id === parsedId);

  if (selectedItem) {
    setAddress(selectedItem.data.summary.newAddress);
  } else {
    console.log(`아이디 ${id}에 해당하는 아이템을 찾을 수 없습니다.`);
  }
}, [id]);
```

## 왜 바꾸려고 했는가?

위의 로직이 필요한 컴포넌트는 PropertyInfo, 시세 테이블, pdf 요약부 테이블, Location, MarketPrice 다수이기 때문에

데이터를 사용하려는 각 컴포넌트마다

- id 체크를 위해 라우트의 파라미터를 확인
- 원하는 데이터를 저장하기 위한 상태 선언
- 현재 파마미터의 id와 일치하는 객체를 store에서 찾기
- 해당 객체에서 원하는 데이터만 상태에 저장하기

의 과정이 반복된다.

코드의 중복을 없앨 수 있도록 개선할 필요성을 느꼈다.

## 어떻게 바꾸기로 했는가?

중복되는 코드를 함수로 추출하여 재사용할 수 있도록 만들고, 컴포넌트에서 함수를 호출해서 필요로 하는 데이터의 객체 경로롤 전달하면 반환하도록 만들기로 했다.

## 리팩토링 과정

utils 디렉토리에 위의 로직을 토대로 `getResData` 함수로 만들었다.   
url 파라미터를 확인해서 id와 일치하는 객체를 store에서 찾고, 매개변수로 받은 경로를 활용해 데이터를 반환하게 했다.

이 과정에서 useEffect는 제거했다.  
기존의 로직에서는 파라미터가 변할때마다 새로운 데이터를 찾고 가져와서 컴포넌트를 다시 랜더링하지만,  
`getResData` 함수가 실행될 때는 파라미터에서 id가 변경되는 시점이라서 id를 의존성 배열에 추가할 필요가 없다.  
즉, `getResData` 함수는 id가 바뀔때마다 다시 호출되고 있기에 id를 값이 변경되는지 감지하기 위해 별도의 useEffect를 사용할 필요가 없어졌다.

데이터의 경로를 받아서 아래와 같이 처리하자 경로를 읽지 못하는 문제가 생겼다.

```ts
const getResData = (path: string) => {

 ... //중간 생략

    const responseData = currentItem.data.path;
    return responseData;
  }
};
```

받아온 경로가 string인데, 그대로 js코드 처럼 취급했기 때문에 발생한 문제.  
받아온 경로가 동적으로 참조되지 않고 있는 것이다.

그래서 `eval` 함수를 사용하여 string을 js 코드로 실행할 수 있도록 변경하여 오류를 해결했다.

```ts
const getResData = (path: string) => {

 ... //중간 생략

    const responseData = eval(`currentItem.data.${path}`);
    return responseData;
  }
};
```

그러나 `eval` 함수는 사용이 권장되지 않다고 해서 최종적으로는 아래와 같이 처리했다.

```ts
const getResData = (path: string) => {

 ... //중간 생략

    const datapath = path
      .split(".")
      .reduce((obj, key) => obj?.[key], currentItem.data);
    const responseData = datapath;
    return responseData;
  }
};
```

`string.split` 메서드로 "."을 기준으로 분할하여 배열로 변환하고,  
`array.reduce` 메서드로 경로를 조합해 반환하도록 했다.

## 리팩토링 결과

중복되는 코드를 다음과 같이 유틸 함수로 분리.

```ts
/// getResData.ts

import { useParams } from "react-router-dom";
import { useDataStore } from "@/store/DataStore";

export const getResData = (path: string) => {
  const { id } = useParams();
  const { responseItems } = useDataStore();

  if (!id) {
    return null;
  }
  const parsedId: number = +id;
  const currentItem: any = responseItems.find((item) => item.id === parsedId);
  if (currentItem) {
    const datapath = path
      .split(".")
      .reduce((obj, key) => obj?.[key], currentItem.data);
    const responseData = datapath;
    return responseData;
  }
};
```

이제 위의 유틸 함수 `getResData`를 각 컴포넌트에서 재사용함으로써 다음과 같이 코드를 줄일 수 있게 되었다.

- useEffect, useState, useParams, useDataStoe를 import 하지 않아도 된다.
- 파라미터에서 id나 strore에서 responseItems를 불러오지 않아도 된다.
- 사용할 데이터를 저장할 상태를 변수로 지정하지 않아도 된다.
- useEffect를 이용해 id를 체크하고 필요 데이터를 불러오는 과정이 코드 한줄로 대체된다.

```ts
// 바뀌기 전
import { useEffect, useState } from "react";
import { useParams } from "react-router-dom";
import { useDataStore } from "@/store/DataStore";

... //중간 생략

const { id } = useParams();
const { responseItems } = useDataStore();
const [address, setAddress] = useState<string>("");

useEffect(() => {
  if (!id) {
    console.log("URL에 아이디가 제공되지 않았습니다.");
    return;
  }
  const parsedId: number = +id;
  const selectedItem: any = responseItems.find((item) => item.id === parsedId);

  if (selectedItem) {
    setAddress(selectedItem.data.summary.newAddress);
  } else {
    console.log(`아이디 ${id}에 해당하는 아이템을 찾을 수 없습니다.`);
  }
}, [id]);
```

```ts
// 바뀐 코드
import { getResData } from '@/utils/getResData';

... //중간 생략

const address = getResData("summary.newAddress");
```

## 자체 평가

몇가지 더 좋은 방향성지 않았을까 싶은 의문이 있다.

1. useEffect를 정말로 삭제해도 되었나 싶다.  
   리팩토링 후에도 url의 id가 바뀔때마다 컴포넌트가 문제없이 표시되는 것을 확인했다.  
   하지만 이제 각 컴포넌트에서 id가 바뀌는 걸 감지할 수 없게 되었으므로 예상치 못한 오류가 발생할 수도 있지 않을까?  
   `getResData` 함수에서 id를 의존성 배열로 삼는 useEffect를 사용하는 것이 더 안전한 방법은 아니었을까?
2. 유틸 함수가 아닌 커스텀 훅으로 만드는 게 보다 적합한 방식이 아니었을까 싶다.  
   다만, 현재로써는 `getResData` 함수에서 `useResData` 훅으로 이름이 바뀌는 것 말고는 큰 차이는 못느껴서 유틸 함수인 채로 냅두기로 했다. 유틸 함수와 커스텀 훅의 차이를 더 알아봐야겠다.
3. 아예 별도의 store를 만들어서 id를 체크하고 해당하는 객체 내부의 데이터를 전역 상태로 관리하는 건 어땠을까? 그렇다면 각 컴포넌트에서 사용할 때, 데이터의 경로까지 파악하지 않아도 가져다 쓰기 쉽지 않았을까?  
   예를 들어, 주소 데이터가 `data.summary.newAddress`에 있다는 걸 몰라도 store에서 `address = data.summary.newAddres`라고 지정하여 상태 관리한다면 보다 직관적으로 데이터를 파악하고 사용할 수 있지 않을까?  
   즉, 데이터 관리가 보다 직관적이고 명시적이지 않을까?

## 새롭게 알게 된 것

- `eval` 함수  
  전달된 문자열을 JavaScript 코드로 실행하는 내장 함수. 문자열을 JavaScript 코드로 평가하고 실행하기 때문에 동적으로 코드를 생성하고 실행할 수 있다. 다만 잘못 사용하면 보안상의 이슈나 예상하지 못한 동작을 일으킬 수 있어서 일반적으로 사용이 권장되지 않는다고 한다.
- `array.reduce` 메서드  
   배열의 각 요소에 대해 콜백 함수를 순서대로 실행하고 하나의 결과값을 반환하는 메서드. 초기값(initial value)에 요소들을 순차적으로 처리하면서 누적된 결과값을 반환한다. 아래는 가장 기초적인 사용 예시.

  ```js
  const numbers = [1, 2, 3, 4, 5];

  const sum = numbers.reduce((accumulator, currentValue) => {
    return accumulator + currentValue;
  }, 0);

  console.log(sum); // 15
  ```

- useEffect 내부에서 clean-up함수 외의 값을 반환시키면 에러가 발생할 수 있다. 아래의 링크에 잘 정리되어 있으니 참고.  
  https://ko.legacy.reactjs.org/docs/hooks-effect.html

## 알아봐야 하는 것

- `eval` 함수는 어떤 보안 이슈가 있으며? 왜 사용이 권장되지 않는가?
- useEffect의 동작 원리와 컴포넌트의 생명 주기
- clean-up 함수란?
- 유틸 함수와 커스텀 훅의 차이
