## 목적

서버에서 데이터를 받아서 각 컴포넌트로 흩뿌려지기 까지 데이터의 흐름을 추적했다.  
데이터를 어떻게 요청하는지,  
받아 온 데이터를 어떻게 전역 상태로 관리하는지,  
전역 상태의 데이터가 어떻게 컴포넌트로 전달되는지를 살펴보고 개선할 사항이 없는지 판단하고자 했다.

※ 데이터 프로세스를 살펴보는 과정은 디렉토리 리팩토링 이후에 진행하였다.   
때문에 디렉토리 분류, 파일 이름 등 디렉토리 리팩토링 이후의 기준으로 서술.   
[디렉토리 리팩토링](https://github.com/sihyun10/FE_PS_Final_Refactor/wiki/Refactoring:-Directory-cleanup-and-reclassification) 참고

## 코드리뷰

자연스럽게 데이터의 흐름 순서대로 살펴보게 되었다.

### 1. api > UploadApi

`axios.create`함수를 통해 axios 인스턴스를 생성하고 이를 export하고 있다.  
`baseURL`은 `constants`에서 상수로 선언하고 이를 불러와 사용하고 있다.

```ts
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
```

응답 인터셉터를 등록하였는데, 응답 성공 시 콜백함수는 별도로 등록하지 않고 오류가 발생하면` handleRetry` 함수를 통해 재시도를 한다.  
최대 재시도 횟수는 3회.
```ts
instance.interceptors.response.use(undefined, handleRetry)
```

### 2. api > ApartDataApi

`ApartData`는 아파트 시세 정보를 받아온다.  
이를 위해 `getPastDates`, `fetchData`, `KakaoSearchApi` 함수를 호출하여 사용한다.

`address`(주소)를 매개 변수로 받아 `KakaoSearchApi`로 전달하면,  
`KakaoSearchApi`는 카카오 검색 API 엔드포인트에 쿼리 형태로 주소를 전달하여 법정동 코드 및 기타 주소 정보를 받아와서 반환한다.

```ts
// KakaoSearchApi를 호출한다.
const ApartData = (adress: string) => {

  return KakaoSearchApi(adress).then((documents) => {
    if (documents !== null) {
      const pastDates = getPastDates(1);

  ...

```

```ts
// 주소를 받아서 query로 전달하고 주소 정보를 받아와 반환한다.
const KakaoSearchApi = async (query: string) => {
  try {
    const response = await axios({
      method: 'GET',
      url: `${KAKAO_API_URL}?query=${query}`,
      headers: { Authorization: `KakaoAK ${KAKAO_API_KEY}` },
    });
    const { documents } = response.data;
    return documents[0];

  ...

```

받아온 주소 정보가 생기면,  
`getPastDates` 함수로 과거 n년 동안의 날짜 목록을 배열 형태로 가져온다.  
본 코드에서는 1년 동안의 날짜 목록 `pastDates`을 받아온다.

```ts
const getPastDates = (years: number) => {
  const pastDates = [];
  const currentDate = new Date();

  // years 변수로 받은 만큼 n년전 과거로 설정.
  const pastDate = new Date();
  pastDate.setFullYear(pastDate.getFullYear() - years);

  // currentDate보다 과거인 날짜~현재까지 반복해서 pastDates배열에 push
  while (pastDate <= currentDate) {
    const year = pastDate.getFullYear();
    const month = pastDate.getMonth() + 1;
    pastDates.push(year.toString() + month.toString().padStart(2, "0"));
    pastDate.setMonth(pastDate.getMonth() + 1);
  }

  return pastDates;
};
```

그 외에 주소 정보에서 법정동 코드를 추출하여 `lawCityNumber(시/도 코드)`와 `lawSectionNumber(읍면동코드)`를 변수로 저장.  
도로명 주소에서 건물 번호도 가져온다.

```ts
// ApartData

...

if (documents !== null) {
  const pastDates = getPastDates(1);
    const Bcode = documents.address.b_code;
    // 시도코드
    const lawCityNumber = Bcode.slice(0, 5);
    // 읍면동코드
    const lawSectionNumber = parseInt(Bcode.slice(5, 10), 10);
    // 건물 번호
    const roadNumber = documents.road_address.main_building_no.padStart(5, '0');
    const results: { [key: string]: any } = { filterDATA: {}, originalDATA: {} };

...

```

`pastDates`에 `map()`을 사용하여 과거 날짜를 순회하면서 비동기적으로 `fetchData`함수를 실행한다.

```ts
// ApartData

...

return Promise.all(
  pastDates.map((yyyymm) => {

    // 순환하면서 fetchData 함수 실행
    return fetchData(lawCityNumber, yyyymm)
      .then((responseData) => {

    // 중간 생략

  })
).then(() => results);
```

`lawCityNumber`와 `yyyymm`을 매개변수로 받아 서버에 전송하여 아파트 시세 데이터를 받아온다.  
이 때, 받아온 데이터의 행이 49개를 넘어가면 다음 페이지를 추가로 조회하고, 조회한 데이터를 현재 데이터와 합쳐서 반환한다.  
이렇게 받아온 데이터들을 `responseData`에 저장.

```ts
const fetchData = async (lawCityNumber: string, yyyymm: string, pageNo = 1): Promise<any[]> => {

...

  try {
    const response = await axios.post('https://www.mollyteam.shop/api/proxy', proxyReqDTO);
    const responseData = response.data.response.body.items.item;
    const { totalCount } = response.data.response.body;

    // totalCount. 즉,전체 데이터 행이 49개를 넘으면 다음 페이지로,
    if (totalCount > pageNo * 49) {
      // 다음 페이지를 추가로 fetch해서 nextPageItems으로.
      const nextPageItems = await fetchData(lawCityNumber, yyyymm, pageNo + 1);
      // 그리고 nextPageItems를 responseData에 합치기.
      return responseData.concat(nextPageItems);
    }

    return responseData;

...

```

`responseData`에서 건물 번호와 읍면동 코드를 사용하여 시세 데이터를 필터링하여 `filteredData`로 저장.  
필터링된 데이터를 results에 저장하여 반환한다.

```ts

...

return Promise.all(
  pastDates.map((yyyymm) => {
    return fetchData(lawCityNumber, yyyymm)
      .then((responseData) => {
        // 받아온 시세 데이터 필터링
        const filteredData = responseData.filter(
          (item: any) =>
            item.도로명건물본번호코드 === roadNumber &&
            item.법정동읍면동코드 === lawSectionNumber
        );
        if (filteredData.length > 0) {
          results.filterDATA[yyyymm] = filteredData;
        }
        return null;
      })

    // 중간 생략

  })
).then(() => results);
```

즉, `ApartData`는 주소를 검색하여 주소 정보를 통해 과거 1년 동안의 시세 데이터를 서버에서 받아와 필터링 한 후 반환하고 있다.

### 3. components > PdfUploadModule

인스턴스와 `ApartData`는 `PdfUploadModule`에서 호출되어 사용된다.  
등기부등본 PDF를 브라우저에 올리고 업로드 버튼을 누르면 api가 호출되며 서버와 통신을 시도한다.

서버 통신을 위한 함수는 두가지로,  
`uploadFileToServer` 함수와 `onFileUpload` 함수.

인스턴스는 `uploadFileToServer` 함수에서 호출되고,  
`uploadFileToServer`, `ApartData함수`는 `onFileUpload` 내부에서 실행되기 때문에,  
사실상 `onFileUpload`가 data fetch를 실행하는 함수라고 볼 수 있겠다.

`uploadFileToServer`는 `api/pdfupload`로 폼데이터(등기부 pdf 파일)를 보내고 response를 받는다.  
이 과정에서 업로드 진행상황을 추적하기 위해서 AxiosProgressEvent를 매개변수로 받는 `onUploadProgress`, `onDownloadProgress` 콜백함수가 등록되어 있다.  
그리고 도중에 데이터를 받아오는 데 시간이 오래 걸릴 수 있으므로 요청을 취소할 수 있는 취소 토큰이 사용되고 있다.

```ts
const uploadFileToServer = async (formData: FormData): Promise<any> => {
  try {
    const source = axios.CancelToken.source();
    setCancelToken(source);
    const response = await instance.post('api/pdfupload', formData, {
      cancelToken: source.token,

...

```

업로드 버튼을 누르면 `onFileUpload`가 실행되면서 `uploadFileToServer`를 내부에서 호출하여 서버와 통신하고 받아온 데이터를 response 변수로 저장.  
그리고 response를 받아오면 주소값(response.data.summary.newAddress)을 추출하여 ApartData에 전달.  
ApartData에서 반환된 아파트 시세 데이터를 `customData` 변수로 저장한다.

response 데이터와 customData를 `addResponseItem`액션 함수를 사용하여 전역 상태로 저장한다.

```ts
const onFileUpload = async () => {

  // 중간 생략

  try {
    const response = await uploadFileToServer(formData);
    if (response) {
      const customData = await ApartData(response.data.summary.newAddress);
      if (customData) {
        const lastId = addResponseItem(fileName, { ...response.data, customData });
        setDataStoreId(lastId);

...

```

### 4. store > DataStore

`useDataStore`라는 스토어를 생성하여 서버에서 받아온 데이터를 전역 관리한다.  
`addResponseItem` 함수를 통해 filename과 data를 매개변수로 받아서 `responseItems`의 배열에 새로운 아이템으로 추가한다.  
새로운 아이템은 순서에 따라 id를 부여해서 함께 저장한다.

`persist` 옵션을 사용해 새로고침 해도 상태에 저장된 데이터가 사라지지 않도록 세션 스토리지에 저장하고 있다.

```ts
const useDataStore = create<DataStoreState>()(
  persist(
    (set, get) => ({
      // 데이터를 저장하는 배열
      responseItems: [],

      // 배열에 데이터를 추가하는 액션 함수
      addResponseItem: (filename: string, data: string) => {
        const currentResponseItems = get().responseItems;
        const newId =
          currentResponseItems.length > 0
            ? // 마지막 아이템의 id에서 1을 더한 값을 id로.
              currentResponseItems[currentResponseItems.length - 1].id + 1
            : 1; // 첫 아이템의 id는 1
        const newItem = { id: newId, filename, data };
        set((state: DataStoreState) => {
          // 배열에 추가
          return { responseItems: [...state.responseItems, newItem] };
        });
        return newId;
      },

      // 중간 생략

    }),
    {
      // 세션 스토리지에 저장
      name: "moreturn-response-storage",
      getStorage: () => sessionStorage,
    }
  )
);
```

### 5. components > 각 컴포넌트

서버에서 데이터를 받아와서 전역 상태로 저장하였으니 이제 각 컴포넌트에서 데이터를 가져와 사용한다.  
`responseItems`에 데이터가 여럿 있으니 현재의 id(순서)를 매개체 삼아서 데이터가 가져오는 로직을 거치고 있다.

`useParams`훅을 사용해 url의 파라미터를 `id`로 가져오고,  
`responseItems`배열 내에서 현재의 파라미터와 일치하는 id를 가진 데이터를 `selectedItem` 변수로 저장한다.

이 과정에서 파라미터의 `id`는 string이고,  
`responseItems`배열 내의 id는 number 타입이므로 파라피터 id를 number 타입으로 변환한다.

`id`가 변할때마다 `selectedItem`을 업데이트 할 수 있도록 useEffect훅의 의존성 배열에 `id` 변수를 포함하고 있다.

```ts
const { id } = useParams();
const { responseItems } = useDataStore();

...

useEffect(() => {
  if (!id) {
    return;
  }
  // 파라미터 id를 string → number로 변환
  const parsedId: number = +id;
  // id가 일치하는 데이터 아이템을 찾는다
  const selectedItem: any = responseItems.find((item) => item.id === parsedId);

  if (selectedItem) {
    // 일치한 데이터에서 세부 경로를 따라 특정 정보만 상태로 저장
    setResData(selectedItem.data.ownership_list);
  } else {
    console.log(`아이디 ${id}에 해당하는 아이템을 찾을 수 없습니다.`);
  }
}, [id]);
```

`selectedItem`에서 필요한 데이터만 상태로 저장하여 컴포넌트에서 사용한다.

### 6. 요약

데이터를 받아오는 전체적인 흐름을 정리하자면 다음과 같다.

1. 사용자가 등기부 파일을 선택하고 업로드 버튼을 클릭
2. `onFileUpload` 함수 호출.
3. 선택한 파일을 기반으로 `formData`를 생성.
4. `uploadFileToServer` 함수 호출하여 서버와 통신.
5. 받아온 데이터를 `response` 변수로 저장.
6. `response`에서 주소 정보만 `ApartData` 함수로 전달.
7. `KakaoSearchApi`를 통하여 법정동 코드와 도로명 주소를 받아온다.
8. 법정동 코드와 도로명 주소를 `fetchData`에 전달하여 다시 서버와 통신.
9. 아파트 시세 데이터를 가져와서 반환
10. 반환된 아파트 시세 데이터를 `customData` 변수로 저장
11. `addResponseItem` 함수를 호출하여`response`와 `customData`를 결과를 전역 상태에 저장
12. 스토어의 `responseItems` 배열에 순서를 나타내는 id와 함께 추가.
13. `persist` 함수를 사용하여 세션 스토리지에도 저장
14. 각 컴포넌트에서 url의 파라미터를 체크하고 `responseItems`에서 id(순서)가 일치하는 아이템을 찾아 `selectedItem` 변수로 저장.
15. `selectedItem`에서 원하는 상세 정보만 데이터 경로를 따라가서 상태로 저장.
16. 원하는 데이터가 저장된 상태를 컴포넌트에서 사용.
17. url의 id가 변하면 `selectedItem` 변경되며 상태 업데이트.

## 해당 코드에 대한 감상

데이터를 받아오기 위해 백엔드 서버와 두번의 통신을 거치고 있으며, 그 사이에 오픈 API를 사용하여 다른 서버와도 또 한번 통신하고 있다.

PDF를 업로드하고 등기부 정보를 받아올 때 한 번,  
등기부 주소를 통해 kakao 주소 검색 API를 사용하여 법정동 코드를 가져올 때 두 번,  
법정동 코드를 통해 아파트 시세 정보를 받아올 때 세 번.

이렇게 총 3번의 서버 통신을 하고 있는데,  
이 과정을 줄이고 더 효율적으로 받아올 수 있었을것 같다.
본래 백엔드 서버에서 한번에 데이터를 받아오기로 했다가 중간에 계획이 급하게 변한 결과로 이런 과정을 거치게 된 것으로 보인다.

## 리팩토링 해야 하는 것

id를 체크하고 데이터를 찾는 로직이 컴포넌트마다 사용되고 있어서 코드의 낭비가 심한 것 같다.  
동일한 로직이 반복되어서 대부분 중복되는 코드다.  
게다가 각 컴포넌트마다 useParams, useEffect, useDataStore를 import하는 것도 코드의 낭비인 것 같다.  
로직을 함수로 추출하여 재사용하면 코드의 중복을 제거할 수 있을 것이라 본다.

## 새롭게 알게된 것

`persist` 옵션으로 세션 스토리지에 저장: `persist` 옵션은 로컬 스토리지에 저장만 가능한 줄 알았는데, 별도로 지정함으로써 세션 스토리지에도 저장할 수 있음을 알게 되었다.

## 알아봐야 하는 것

- 전역 상태 관리 라이브러리를 꼭 사용해야 했을까?  Context API는?
- Context API vs 전역 상태 관리 라이브러리
- Zustand외에 전약 상태 관리 라이브러리는 어떤게 있나?  어떤 차이가 있을까?
- redux vs recoil vs Zustand
