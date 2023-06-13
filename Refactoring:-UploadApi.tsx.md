## 기존 코드 설명

UploadApi.tsx에서 axios instance를 선언하고 다른 컴포넌트에서 사용할 수 있도록 export 하고 있다.  
전체 코드 및 로직에 대한 상세한 설명은 코드리뷰()를 참고

## 왜 바꾸려고 했는가?

`createAxiosInstance` 함수는 오직 instance 설정을 위해 단 한번만 사용되는 함수이며 기능도 instance를 만들어 반환하는 것 외에는 없다.  
즉, 굳이 함수를 통해 return하는 과정을 한번 더 하고 있었다.

`setupResponseInterceptor`함수도 단순히 interceptors 설정하는 역할만 수행하므로 굳이 함수로 래핑할 필요가 없다.

굳이 함수를 거쳐 설정하면서 불필요하게 코드가 낭비되고 있다고 판단했다.

## 어떻게 바꾸기로 했는가?

함수를 거치지 않고 직접 instance와 interceptors 선언하도록 수정한다.

## 리팩토링 과정

instance를 만들기 위해 `createAxiosInstance` 함수를 선언하고, 이를 이용해 instace를 설정하고 있다.  
이 부분을 합쳐서 바로 instance를 선언하도록 한다.

마찬가지로 interceptors를 설정하기 위해 `setupResponseInterceptor`함수를 선언하고 이를 통하고 있는데,  
불필요한 함수를 삭제하고 바로 실행하도록 했다.

## 리팩토링 결과

다음과 같이 코드가 수정되었다.  
`createAxiosInstance` 함수와 `setupResponseInterceptor`함수를 삭제하고 바로 instance와 interceptors를 설정하게 되었다.

```ts
// 바뀌기 전
const createAxiosInstance = () => {
  return axios.create({
    baseURL: MoreturnUrl,
    headers: {
      "Content-Type": "multipart/form-data",
      accept: "*/*",
    },
    responseType: "json",
  });
};

const setupResponseInterceptor = (instance: AxiosInstance) => {
  instance.interceptors.response.use(undefined, handleRetry);
};

const instance = createAxiosInstance();
setupResponseInterceptor(instance);
```

```ts
// 바뀐 코드
const instance = axios.create({
  baseURL: MoreturnUrl,
  headers: {
    "Content-Type": "multipart/form-data",
    accept: "*/*",
  },
  responseType: "json",
});
instance.interceptors.response.use(undefined, handleRetry);
```

## 자체 평가

본 파일의 코드가 짧고 내용이 많지 않아서 전후 코드에서 큰 차이가 보이진 않지만, 만약 코드가 길고 많은 함수들이 선언된 상태였다면 instance, interceptors가 어떤 과정을 통해 설정되는지 한눈에 파악하기 힘들 수도 있을 것이다.

불필요한 함수 선언와 래핑을 줄임으로써 코드 낭비도 줄이고 가독성도 개선할 수 있었던 것 같다.
