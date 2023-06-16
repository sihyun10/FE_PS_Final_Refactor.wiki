## 기존 구조 설명

기존의 디렉토리 구조에 대한 부분은 [코드리뷰](https://github.com/sihyun10/FE_PS_Final_Refactor/wiki/Code-Review:-Directory-design)를 참고.

## 왜 바꾸려고 했는가?

코드 리뷰를 하며 느낀 점은, 이전 프로젝트 때에 팀원들 각자 작업하면서 전체적인 통일감이 없다는 것이었다.  
때문에 어디에 어느 컴포넌트/파일이 있는지 찾는 것 자체가 헷갈리는 상황이었다.   
이를 개선하기 위해 팀 컨벤션을 정했고, 컨벤션에 맞춰 리팩토링을 진행하게 되었다.

## 어떻게 바꾸기로 했는가?

- 테이블 columns파일들 각각의 테이블에 통합
- 시세, 입지 테이블도 Table 컴포넌트에 작성
- style.ts로 css 분리가 안되어있는 파일들 분리
- 파일, 컴포넌트 이름 변경, import/export 변수 이름 통일
- common 디렉토리 정리하고 재분류
- Pra 디렉토리 재분류 및 파일들 이름 변경
- Pdf 디렉토리 정리 및 이름 변경
- 그 외 디렉토리 전반적으로 살펴보며 정리

## 리팩토링 과정

### 1. src>components>Table>EulTable, GapTable 폴더에 있는 columns 파일들을 각각의 테이블 파일에 다 합치는 작업

```
├── src
│    ├── 📁components
│         ├── 📁Table  
│              ├── 📁EulTable   
|                   ├── columns.tsx  
|                   ├── columns1.tsx  
|                   ├── columns2.tsx  
|                   ├── columns3.tsx  
|                   ├── EulTable11.tsx  
|                   ├── EulTable12.tsx  
|                   ├── EulTable13.tsx  
|                   └── EulTable2.tsx   
│              ├── 📁GapTable   
|                   ├── columns.tsx
|                   ├── columns1.tsx
|                   ├── GapTable1.tsx  
|                   └── GapTable2.tsx      
│              └── 📁PdfSummary  
|                   ├── PdfSummaryTable1.tsx
|                   └── PdfSummaryTable3.tsx
```

columns 파일들이 따로따로 있는거보다 각각의 해당되는 테이블에 columns가 있는게 더 파악하기 쉽기에 columns 파일들을 삭제 후, 각각의 테이블 파일에다가 합쳤다.  

예를들어, `columns.tsx`파일은 `EulTable11.tsx` 파일에. `columns1.tsx`파일은 `EulTable12.tsx`파일에. `columns2.tsx`파일은 `EulTable13.tsx`파일에. `columns3.tsx`파일은 `EulTable2.tsx`파일에다가 합쳤다. 즉 각각의 테이블에서 쓰이고 있는 columns 부분을 테이블 파일에 합쳤다.  

```
├── src
│    ├── 📁components
│         ├── 📁Table  
│              ├── 📁EulTable     
|                   ├── EulTable11.tsx  
|                   ├── EulTable12.tsx  
|                   ├── EulTable13.tsx  
|                   └── EulTable2.tsx   
│              ├── 📁GapTable   
|                   ├── GapTable1.tsx  
|                   └── GapTable2.tsx      
│              └── 📁PdfSummary  
|                   ├── PdfSummaryTable1.tsx
|                   └── PdfSummaryTable3.tsx
```


### 2. '갑구, 을구, 등기부요약' 테이블만 src>components>Table 에 있었는데, '시세, 입지' 테이블을 재분류함.

```
├── src
│    ├── 📁components
│         └── 📁Table
│              ├── 📁EulTable // 을구
│              ├── 📁GapTable // 갑구
│              ├── 📁PdfSummary // 등기부요약
// 재분류한 부분
│              ├── 📁Location // 입지
│              └── 📁MarketPrice // 시세
```

Table 컴포넌트로 '을구, 갑구, 등기부요약' 페이지에 있는 테이블들을 다 Table 컴포넌트에서 관리하고 있다.  
하지만, 입지와 시세 부분의 페이지에 해당하는 테이블들은 각각 따로 관리되어져 있었기 때문에  
사이트에서 쓰이고 있는 테이블들은 Table 컴포넌트에서 한꺼번에 볼 수 있으면 좋기 때문에 이렇게 수정하였다.  

### 3. style.ts로 css 분리가 안되어있는 파일들 분리

```
├── src
│    ├── 📁pages
│         ├── 📁Home
│              ├── index.tsx
│              └── style.ts
│         ├── 📁MyReviews
│              ├── index.tsx
│              └── style.ts
│         ├── 📁NotFound
│              ├── index.tsx
│              └── style.ts
│         └── 📁Upload
│              ├── index.tsx
│              └── style.ts
```

Home, MyReviews, NotFound, Upload 파일에서 style.ts로 스타일 코드를 따로 분리하였다.   
우리의 코드 컨벤션 '**css 분리 규칙**'을 따르며, 통일성을 맞추기 위해서이다.

### 4. 파일, 컴포넌트 이름 변경, import/export 변수 이름 통일

`PraUpload.tsx` 파일은 내부에서 `PRA` 컴포넌트를 선언하고 export 하고 있다.

```ts
// PraUpload.tsx
const PRA = () => {
  return (

    // 중간 생략

  );
};
export default PRA;
```

하지만 import해서 컴포넌트로 사용할 때는 `Pra`로 선언하여 사용하고 있다.

```ts
// App.tsx
import Pra from "./pages/Pra/PraUpload";
```

같은 사례로,  
`UploadPDF.tsx` 파일의 컴포넌트 이름은 `UplodPDF`.(오타)  
import해서 사용할 때는 `Upload`라고 지정하고 있다.

```ts
const UplodPDF = () => {
  // 중간 생략
};

export default UplodPDF;
```

```ts
import Upload from "../../components/Pdf/UploadPDF";
```

위의 사례들처럼 하나의 컴포넌트 코드인데 `파일명`, `컴포넌트 명`, `import/export 명`이 다른 경우가 종종 보인다.  
하나의 대상에 다른 이름을 부여해 사용하면 헷갈리고, 컴포넌트를 찾기도 힘들어진다.
`파일명`, `컴포넌트 명`, `import/export 명`을 통일하여 모두 같도록 리팩토링 했다.

디렉토리 전체가 하나의 단일 모듈 또는 단일 컴포너트트로 취급되는 경우에는,  
대표로 export되는 파일의 `파일명`은 `index.tsx`로 변경하고 `디렉토리 이름`을 `컴포넌트 명`으로 통일하였다.

### 5. common 디렉토리 정리 및 재분류

- 컴포넌트(+파일명)의 이름을 `Primary~` → `Common~` 으로 이름 변경하였다.  
  리팩토링 이전에 `Primary~`라는 이름을 사용한 이유는 디폴트 컬러를 primary theme 컬러로 설정했기 때문인 것으로 보인다.  
  하지만 컬러를 변경하여 사용할 수 있는 범용성있는 컴포넌트이고, 공용 컴포넌트라는 개념을 감안해서 보다 직관적인 이름으로 변경했다.
- `CancelButton`, `LoadingBar`, `SpinnerButton`은 common 디렉토리에 있을 만한 컴포넌트가 아니라고 판단하고 PDF 디렉토리로 이동했다.  
  위 세 컴포넌트는 pdf 디렉토리의 UploadPDF.tsx에서만 사용되고 있는 컴포넌트이기 때문에 공용 컴포넌트의 속성을 가지고 있다고 보기 어렵기 때문이다.
  이 과정에서 `Cancel`이 `Cancle`로 오타난 상태로 사용되는 부분들을 발견하여 수정하였다.
- `RadiusBox` 컴포넌트는 사용되지 않는 컴포넌트라서 삭제.

### 6. Pra 디렉토리 재분류 및 파일들 이름 변경

우선 PRA라는 용어가 직관적이지 않아 이를 개발자 입장에서 컴포넌트의 속성과 관련된 이름으로 변경하고 싶었고,  
`pages > Pra` 디렉토리만 따로 만들어져 관리되고 있는 것이 통일성에서 어긋난다고 판단했다.

`PraDetail`은 매물 요약 파트인데, detail이라는 키워드가 요약이라는 내용과 매칭되지 않아 이름을 변경했다.  
Summary라고 이름을 바꾸면 PDF 요약부와 이름이 비슷해져서 헷갈릴까봐 `Overview`로 이름을 변경했다.  
`components > Overview`디렉토리를 새로 생성하고 이동시켰다.

`PraPrice`는 `MarketPrice`에서 래핑해서 return하고 있을 뿐이므로,  
사실상 `PraPrice`가 시세 페이지나 다름없다.

```ts
// MarketPrice.tsx
const MarketPrice = () => {
  return (
    <MarketPriceWrap>
      <PraPrice />
    </MarketPriceWrap>
  );
};
```

두 파일을 하나로 통합해서, 의미 없는 래핑을 없애고 코드의 유지 보수를 원활하게 했다.

`PraUpload`는 등기부 업로드 페이지이다.  
이름을 보다 직관적으로 `Upload`로 변경하고, pages 디렉토리로 이동시켰다.

이렇게 재분류하고 텅 빈 Pra 디렉토리는 삭제하였다.

### 7. Pdf 디렉토리 정리 및 이름 변경

`components > Pdf` 디렉토리는 등기부등본 PDF 파일을 업로드 하는 모듈이 정리된 파일이다.  
디렉토리의 이름을 `PdfUploadModule`로 보다 역할을 직관적으로 파악할 수 있는 이름으로 변경했다.

대표 파일인 `UploadPDF.tsx`는 `index.tsx`로 이름을 변경하여 디렉토리의 진입점이 되도록 했다.  
그리고 파일 내의 컴포넌트 이름도 `PdfUploadModule`로 통일하였다.

`components > Pdf > style` 디렉토리가 있는데, 딱 하나의 파일만 있을 뿐이라 내부의 파일을 `components > Pdf`로 이동하고 style 디렉토리는 삭제했다.  
내부에 있던 `UploadPDFStyles.tsx`는 통일성을 위해 `style.ts`로 파일명을 변경하였다.

`PropertyInfo.tsx`는 업로드 모듈과 상관이 없으며, 오히려 `Overview(전 PraDetail)`에서 사용되고 있는 컴포넌트다.  
때문에 `components > Overview`로 이동하였다.

### 8. 그 외 디렉토리 전반적으로 살펴보며 정리

- `assets` 디렉토리에 굳이 `Pdf` 디렉토리로 파일을 분류할 필요를 못 느끼겠다. 괜리 디렉토리 depth만 깊어지는 것 같아서 내부의 파일을 `assets`으로 옮기로 `Pdf` 디렉토리는 삭제.
- `components > HomeComp`는 단순한 타이틀 텍스트 컴포넌트와 버튼 컴포넌트뿐이다. 다른 디렉토리들은 기능이나 역할로 분류가 되었는데, `HomeComp`는 컴포넌트가 배치되는 페이지로 분류되어 있는 경우라 분류 기준이 따로 논다. 컴포넌트도 단순해서 `pages`의 `Home.tsx`에 통합하였다. 이 과정에서 `HomeMunus` 컴포넌트는 `CommonButton`을 재사용하여 대체하였다.

## 리팩토링 결과

변경전의 디렉토리 구조는 [디렉토리 코드리뷰](https://github.com/sihyun10/FE_PS_Final_Refactor/wiki/Code-Review:-Directory-design) 참고

추후 과정에서 `PdfUploadModule`을 리팩토링하면서 최종적으로 정리된 디렉토리 구조는 다음과 같다.  
[업로드 모듈 리팩토링](https://github.com/sihyun10/FE_PS_Final_Refactor/wiki/Refactoring:-Pdf-Upload-Module) 참고

```
├── src   
│   ├── 📁api   
│        ├── ApartDataApi.tsx  
│        ├── KakaoSearchApi.tsx  
│        └── UploadApi.tsx   
│   ├── 📁assets   
│        ├── NotFount_icon.png  
│        ├── PdfLogo.svg  
│        ├── centerMarker.png  
│        ├── checkmark.svg   
│        ├── logo.png  
│        └── nextIcon.svg  
│
│   ├── 📁components   
│        ├── 📁Chart  
|             ├── PriceChart.tsx  
|             ├── PriceChartButton.tsx  
|             └── index.tsx  
│
│        ├── 📁Layout  
│             ├── 📁SideBar  
|                  ├── RecentHistory.tsx  
|                  └── index.tsx, style.ts  
│             ├── 📁Title  
|                  └── index.tsx, style.ts    
│             └── index.tsx, style.ts  
│
│        ├── 📁Map  
│             ├── index.tsx  
│             └── style.ts   
│
│        ├── 📁Overview  
│             ├── OwnershipInfo.tsx
│             ├── PropertyInfo.tsx  
│             └── index.tsx
│
│        ├── 📁PdfUploadModule  
│             ├── 📁Buttons  
|                  └── CancelButton.tsx, SpinnerButton.tsx  
│             ├── 📁DragAndDrop  
│                  └── index.tsx, style.ts  
│             ├── 📁FileSelectInput  
│                  └── index.tsx, style.ts  
│             ├── 📁LoadingBar  
│                  └── index.tsx, style.ts  
│             ├── 📁UploadModals  
│                  └── index.tsx, style.ts  
│             └── index.tsx, style.ts  
│
│        ├── 📁Table  
│             ├── 📁EulTable   
|                  └── EulTable11.tsx // EulTable12, EulTable13, EulTable2.tsx 파일   
│             ├── 📁GapTable   
|                  └── GapTable1.tsx // GapTable2.tsx 파일  
│             ├── 📁PdfSummary  
|                  └── PdfSummaryTable1.tsx // PdfSummaryTable3.tsx 파일  
│             ├── 📁Location  
|                  └── EstateAgentLists.tsx // FacilityLists.tsx 파일  
│             ├── 📁MarketPrice  
|                  └── MarketPriceTable2.tsx   
│
│        └── 📁common  
│             ├── CommonButton.tsx  
│             ├── CommonModal.tsx  
│             ├── PdfContainer.tsx  
│             └── Table.tsx  
│
│   ├── 📁pages  
│        ├── 📁Detailed  
│             └── Location.tsx // MarketPrice, PdfEul, PdfGap, PdfSummary.tsx 파일  
│        ├── 📁Home  
│             └── index.tsx, style.ts  
│        ├── 📁MyReviews  
│             └── index.tsx, style.ts  
│        ├── 📁NotFound  
│             └── index.tsx, style.ts  
│        └── 📁Upload  
│            └── index.tsx, style.ts   
│
│   ├── 📁store  
│        ├── DataStore.tsx   
│        └── store.ts  
│
│   ├── 📁utils   
│        ├── constants.tsx  
│        ├── scrollToTop.tsx  
│        └── getResData.ts  
```

## 자체 평가

컨벤션에 맞춰 리팩토링을 한 만큼,  
전체적으로 통일성을 갖추었는지를 다시 점검해 보았다.

### 1) 파일 공통 요건
- 디렉토리가 하나의 모듈인 경우 index.tsx파일로 진입점을 구분하였다. 폴더 내에 index가 있으면 그 파일이 기능의 핵심인 것을 알 수 있게 되었다.
- css 분리 규칙인 css 스타일링하는 요소가 3개 초과면 style.ts로 분리하였다. 하지만, 애매한 경우(3개 초과지만 한페이지 내에 보기 쉽거나 3개 이하지만 나누는게 더 나을때)는 팀원과 상의하여 결정하기로 했다.  이를 통해 다른 팀원도 예외사항을 인지할 수 있도록 하였다. 

### 2) 네이밍
- 파일 이름과 컴포넌트 이름, export/import 이름을 통일 시켜주었다.
- 컴포넌트 이름을 지을 때는 어떤 기능인지 명시적으로 표현할 수 있도록 하였다.

기준 자체가 주관적인 판단에 기대는 부분이 남아 있어서 전체 구조를 완전하게 통일할 수는 없었지만,  
전체적으로 통일성을 갖추면서 직관적으로 파악하기 수월해졌다.   
팀의 기준을 세워 수정해본 경험이 의미깊었으며, 이후 다른 부분을 리팩토링하면서도 컨벤션에 맞춰 진행하면 통일성을 유지할 수 있을 것이다.