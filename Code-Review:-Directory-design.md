## 기존의 디렉토리 구조
```
├── src   
│   ├── 📁api   
│       └── ApartDataApi.tsx  
│       └── KakaoSearchApi.tsx  
│       └── UploadApi.tsx   
│   ├── 📁assets   
│       └── 📁Pdf  
|            └── PdfLogo.svg // checkmark.svg, nextIcon.svg 이미지  
│       └── NotFount_icon.png // centerMarker.png, logo.png 이미지  
│   ├── 📁components   
│       └── 📁Chart  
|            └── PriceChart.tsx  
|            └── PriceChartButton.tsx  
|            └── index.tsx  

│       └── 📁HomeComp  
│          └── 📁HomeMenus  
|            └── index.tsx  
|            └── style.ts  
│          └── 📁HomeTitle  
|            └── index.tsx  
|            └── style.ts  

│       └── 📁Layout  
│          └── 📁SideBar  
|            └── RecentHistory.tsx  
|            └── index.tsx  
|            └── style.tsx  
│          └── 📁Title  
|            └── index.tsx  
|            └── style.tsx  
│          └── index.tsx  
│          └── style.tsx  

│       └── 📁Map  
│          └── EstateAgentLists.tsx  
│          └── FacilityLists.tsx  
│          └── index.tsx  
│          └── style.tsx  

│       └── 📁Pdf  
│          └── 📁style  
|            └── UploadPDFStyles.tsx  
│          └── DragAndDrop.tsx  
│          └── PropertyInfo.tsx  
│          └── UploadPDF.tsx  

│       └── 📁Table  
│          └── 📁EulTable   
|            └── columns.tsx // columns1, columns2, columns3.tsx 파일  
|            └── EulTable11.tsx // EulTable12, EulTable13, EulTable2.tsx 파일   
│          └── 📁GapTable   
|            └── GapTable1.tsx // GapTable2.tsx 파일  
|            └── columns.tsx  // columns1.tsx 파일  
│          └── 📁PdfSummary  
|            └── PdfSummaryTable1.tsx // PdfSummaryTable3.tsx 파일  

│       └── 📁common
│          └── CancleButton.tsx  
// 추가로 LoadingBar, PdfContainer, PrimaryButton, PrimaryModal, RadiusBox, SpinnerButton, Table.tsx 파일

│   ├── 📁pages  
│       └── 📁Detailed  
│          └── Location.tsx // MarketPrice, PdfEul, PdfGap, PdfSummary.tsx 파일  
│       └── 📁Pra  
│          └── PraDetail.tsx  
│          └── PraPrice.tsx  
│          └── PraUpload.tsx  
|       └── Home.tsx  
|       └── MyReviews.tsx   
|       └── NotFound.tsx   

│   ├── 📁store  
│       └── DataStore.tsx   
│       └── store.ts  

│   ├── 📁utils   
│       └── constants.tsx  
│       └── scrollToTop.tsx  
```

## 기존 디렉토리의 코드 리뷰한 내용 

- pages> Pra라는 폴더가 따로 만들어져 관리되고 있다.
- 몇개의 디렉토리 이름이 코드를 봐야 이해가 가능해 직관적으로 알 수 있게끔 하고싶다.
- 제일 기능의 핵심은 index.tsx 파일로 다같이 맞추자.
- 필요없는 파일이나 같이 합쳐도 괜찮은 파일들은 수정하자.
- export, import 이름이 동일하지 않는 경우가 있어 통일시키자.
- style.tsx로 작성한 파일명도 있었고, style.ts로 작성된 파일도 있었다. .ts와 .tsx를 맞게 선언해주자.
- 한 파일 내에 style이 같이 작성되어져있는 경우 컨벤션에 맞춰 style 코드 분리하기.


## 우리가 정한 컨벤션을 따르려고 했는가?  

**1) 파일 공통 요건**
- 기능의 핵심은 index.tsx파일로 구분하였다. 따라서 폴더 내에 index가 있으면 그 파일이 기능의 핵심인 것을 알 수 있게 되었다.
- css 분리 규칙인 css 스타일링하는 요소가 3개 초과면 style.ts로 분리하였다. 하지만 이때, 애매한 경우(3개 초과지만 한 파일 내에 보기 쉽거나 3개 이하지만 나누는게 더 나을때)는 같이 상의해 분리하였다.

**2) 네이밍**
- 파일이름과 컴포넌트 이름, export/import 이름을 통일시켜주었다. 
- 이름을 지을때, 직관적으로 바꾸었다.

## 바뀐 디렉토리 구조
```
├── src   
│   ├── 📁api   
│       └── ApartDataApi.tsx  
│       └── KakaoSearchApi.tsx  
│       └── UploadApi.tsx   
│   ├── 📁assets   
│       └── NotFount_icon.png  
│       └── PdfLogo.svg  
│       └── centerMarker.png  
│       └── checkmark.svg   
│       └── logo.png  
│       └── nextIcon.svg  

│   ├── 📁components   
│       └── 📁Chart  
|            └── PriceChart.tsx  
|            └── PriceChartButton.tsx  
|            └── index.tsx  

│       └── 📁Layout  
│          └── 📁SideBar  
|            └── RecentHistory.tsx  
|            └── index.tsx, style.ts  
│          └── 📁Title  
|            └── index.tsx, style.ts    
│          └── index.tsx, style.ts  

│       └── 📁Map  
│          └── index.tsx  
│          └── style.ts   

│       └── 📁Overview  
│          └── OwnershipInfo.tsx
│          └── PropertyInfo.tsx  
│          └── index.tsx

│       └── 📁PdfUploadModule  
│          └── 📁Buttons  
|            └── CancelButton.tsx, SpinnerButton.tsx  
│          └── 📁DragAndDrop  
│            └── index.tsx, style.ts
│          └── 📁FileSelectInput  
│            └── index.tsx, style.ts  
│          └── 📁LoadingBar  
│            └── index.tsx, style.ts  
│          └── 📁UploadModals  
│            └── index.tsx, style.ts
│          └── index.tsx, style.ts  

│       └── 📁Table  
│          └── 📁EulTable   
|            └── EulTable11.tsx // EulTable12, EulTable13, EulTable2.tsx 파일   
│          └── 📁GapTable   
|            └── GapTable1.tsx // GapTable2.tsx 파일  
│          └── 📁PdfSummary  
|            └── PdfSummaryTable1.tsx // PdfSummaryTable3.tsx 파일  
│          └── 📁Location  
|            └── EstateAgentLists.tsx // FacilityLists.tsx 파일  
│          └── 📁MarketPrice  
|            └── MarketPriceTable2.tsx   

│       └── 📁common  
│          └── CommonButton.tsx  
│          └── CommonModal.tsx  
│          └── PdfContainer.tsx  
│          └── Table.tsx  

│   ├── 📁pages  
│       └── 📁Detailed  
│          └── Location.tsx // MarketPrice, PdfEul, PdfGap, PdfSummary.tsx 파일  
│       └── 📁Home  
│          └── index.tsx, style.ts  
│       └── 📁MyReviews  
│          └── index.tsx, style.ts  
│       └── 📁NotFound  
│          └── index.tsx, style.ts  
│       └── 📁Upload  
│          └── index.tsx, style.ts   

│   ├── 📁store  
│       └── DataStore.tsx   
│       └── store.ts  

│   ├── 📁utils   
│       └── constants.tsx  
│       └── scrollToTop.tsx  
│       └── getResData.ts  
```

## 더 좋은 개선방안은?  

## 해당 코드에 대한 감상은?