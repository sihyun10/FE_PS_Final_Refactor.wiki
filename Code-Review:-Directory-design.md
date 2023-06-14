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

## 디렉토리 구조를 어떻게 수정했는가? (전체적인 흐름)  

## 왜 이렇게 수정했는가?  

## 더 좋은 개선방안은?  

## 해당 코드에 대한 감상은?