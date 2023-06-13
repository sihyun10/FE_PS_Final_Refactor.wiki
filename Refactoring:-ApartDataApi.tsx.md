## 기존 코드

아래는 ApartDataAPi.tsx 의 코드 일부로, 아파트 시세 데이터를 받아오는 로직이다.   
전체 코드 및 로직에 대한 상세한 설명은 코드리뷰()를 참고.

```ts
const ApartData = (adress: string) => {
  return KakaoSearchApi(adress).then((documents) => {
    if (documents !== null) {
      const pastDates = getPastDates(1);

      const Bcode = documents.address.b_code;
      const lawCityNumber = Bcode.slice(0, 5);
      const lawSectionNumber = parseInt(Bcode.slice(5, 10), 10);
      const roadNumber = documents.road_address.main_building_no.padStart(
        5,
        "0"
      );

      const results: { [key: string]: any } = {
        filterDATA: {},
        originalDATA: {},
      };

      return Promise.all(
        pastDates.map((yyyymm) => {
          return fetchData(lawCityNumber, yyyymm)
            .then((responseData) => {
              const filteredData = responseData.filter(
                (item: any) =>
                  item.도로명건물본번호코드 === roadNumber &&
                  item.법정동읍면동코드 === lawSectionNumber
              );
              if (filteredData.length > 0) {
                results.filterDATA[yyyymm] = filteredData;
              }
              return null; // 반환 값으로 null을 명시적으로 반환
            })
            .catch((error) => {
              console.log(error);

              return null; // 반환 값으로 null을 명시적으로 반환
            });
        })
      ).then(() => results);
    }
  });
};
```

## 왜 바꾸려고 했는가?

- `then` 메서드가 여러번 사용되어 가독성이 좋지 않고, 들여쓰기가 깊어져서 이를 개선하고자 했다.

## 어떻게 바꾸기로 했는가?

- `async/await`를 사용하여 `try-catch` 문으로 수정하면 `then` 메서트가 줄어들면서 가독성이 좋아질 것이라 판단했다.

## 리팩토링 과정

우선 첫번째 `then`메서드는 아래와 같이 분리하는 방식으로 수정했다.  
이것만으로 코드의 depth가 한 단계 줄어들었다.

```ts
// 바뀌기 전
const ApartData = (adress: string) => {
  return KakaoSearchApi(adress).then((documents) => {
    if (documents !== null) {
    ...
```

```ts
// 바뀐 코드
const ApartData = async (address: string) => {
  const documents = await KakaoSearchApi(address);

  if (documents !== null) {
  ...
```

그리고 아래의 코드는 `try-catch`문으로 수정했다.  
마지막에 results를 반환하는 부분도 굳이 `then`메서드를 사용하지 않고, `return`을 명시해주는 게 더 직관적일 것 같아서 수정했다.

```ts
// 바뀌기 전

  ...

  return Promise.all(
    pastDates.map((yyyymm) => {
      return fetchData(lawCityNumber, yyyymm)
        .then((responseData) => {
          const filteredData = responseData.filter(
            (item: any) =>
              item.도로명건물본번호코드 === roadNumber &&
              item.법정동읍면동코드 === lawSectionNumber
          );
          if (filteredData.length > 0) {
            results.filterDATA[yyyymm] = filteredData;
          }
          return null; // 반환 값으로 null을 명시적으로 반환
        })
        .catch((error) => {
          console.log(error);

          return null; // 반환 값으로 null을 명시적으로 반환
        });
    })
  ).then(() => results);
```

```ts
// 바뀐 코드

  ...

  await Promise.all(
    pastDates.map(async (yyyymm) => {
      try {
        const responseData = await fetchData(lawCityNumber, yyyymm);
        const filteredData = responseData.filter(
          (item: any) =>
            item.도로명건물본번호코드 === roadNumber &&
            item.법정동읍면동코드 === lawSectionNumber
        );

        if (filteredData.length > 0) {
          results.filterDATA[yyyymm] = filteredData;
        }
      } catch (error) {
        console.log(error);
      }
    })
  );

  return results;
```

## 리팩토링 결과

최종적으로 다음과 같이 코드가 수정되었다.

```ts
const ApartData = async (address: string) => {
  const documents = await KakaoSearchApi(address);

  if (documents !== null) {

    ...

    await Promise.all(
      pastDates.map(async (yyyymm) => {
        try {
          const responseData = await fetchData(lawCityNumber, yyyymm);
          const filteredData = responseData.filter(
            (item: any) =>
              item.도로명건물본번호코드 === roadNumber &&
              item.법정동읍면동코드 === lawSectionNumber
          );

          if (filteredData.length > 0) {
            results.filterDATA[yyyymm] = filteredData;
          }
        } catch (error) {
          console.log(error);
        }
      })
    );

    return results;
  }
};
```

## 자체 평가

코드의 길이가 확 줄어들지는 않았지만, 가독성과 depth가 개선되었다.  
보다 이해하기 쉬워진 것 같다.

## 새롭게 알게 된 것

`then` 메서드 대신 `try-catch` 문으로 작성하기
