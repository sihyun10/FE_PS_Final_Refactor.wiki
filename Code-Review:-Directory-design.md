## 기존의 디렉토리 구조
```
├── src   
│   ├── 📁api   
│       ├── ApartDataApi.tsx  
│       ├── KakaoSearchApi.tsx  
│       └── UploadApi.tsx   
│   ├── 📁assets   
│       ├── 📁Pdf  
|            └── PdfLogo.svg // checkmark.svg, nextIcon.svg 이미지  
│       └── NotFount_icon.png // centerMarker.png, logo.png 이미지  
│   ├── 📁components   
│       ├── 📁Chart  
|            ├── PriceChart.tsx  
|            ├── PriceChartButton.tsx  
|            └── index.tsx  
| 
│       ├── 📁HomeComp  
│            ├── 📁HomeMenus  
|                 ├── index.tsx  
|                 └── style.ts  
│            └── 📁HomeTitle  
|                 ├── index.tsx  
|                 └── style.ts  
| 
│       ├── 📁Layout  
│            ├── 📁SideBar  
|                 ├── RecentHistory.tsx  
|                 ├── index.tsx  
|                 └── style.tsx  
│            ├── 📁Title  
|                 ├── index.tsx  
|                 └── style.tsx  
│            ├── index.tsx  
│            └── style.tsx  
| 
│       ├── 📁Map  
│            ├── EstateAgentLists.tsx  
│            ├── FacilityLists.tsx  
│            ├── index.tsx  
│            └── style.tsx  
| 
│       ├── 📁Pdf  
│            ├── 📁style  
|                 └── UploadPDFStyles.tsx  
│            ├── DragAndDrop.tsx  
│            ├── PropertyInfo.tsx  
│            └── UploadPDF.tsx  
| 
│       ├── 📁Table  
│            └── 📁EulTable   
|                 ├── columns.tsx // columns1, columns2, columns3.tsx 파일  
|                 └── EulTable11.tsx // EulTable12, EulTable13, EulTable2.tsx 파일   
│            └── 📁GapTable   
|                 ├── GapTable1.tsx // GapTable2.tsx 파일  
|                 └── columns.tsx  // columns1.tsx 파일  
│            └── 📁PdfSummary  
|                 └── PdfSummaryTable1.tsx // PdfSummaryTable3.tsx 파일  
| 
│       └── 📁common
│            ├── CancleButton.tsx
│            ├── LoadingBar.tsx 
│            ├── PdfContainer.tsx   
│            ├── PrimaryButton.tsx
│            ├── PrimaryModal.tsx    
│            ├── RadiusBox.tsx  
│            ├── SpinnerButton.tsx  
│            └── Table.tsx  
│
| 
│   ├── 📁pages  
│        ├── 📁Detailed  
│             └── Location.tsx // MarketPrice, PdfEul, PdfGap, PdfSummary.tsx 파일  
│        ├── 📁Pra  
│             ├── PraDetail.tsx  
│             ├── PraPrice.tsx  
│             └── PraUpload.tsx  
|        ├── Home.tsx  
|        ├── MyReviews.tsx   
|        └── NotFound.tsx   
| 
│   ├── 📁store  
│        ├── DataStore.tsx   
│        └── store.ts  
| 
│   ├── 📁utils   
│        ├── constants.tsx  
│        └── scrollToTop.tsx  
```

## 기존 디렉토리의 코드 리뷰한 내용 

- **한 파일내에 코드가 너무 긴 파일이 있다.**  

- **pages> Pra라는 폴더가 따로 만들어져 관리되고 있다.**   
```
│   ├── 📁pages    
│        ├── 📁Pra  
│             ├── PraDetail.tsx   
│             ├── PraPrice.tsx  
│             └── PraUpload.tsx 
```
Pra폴더만 봐서는 어떤 역할을 하고 있는지 몰랐었고, 안에 파일들을 보고 이 폴더는 따로 혼자 관리되고 있다는점을 알 수 있었다.  
따라서 Pra폴더안에 있는 3개의 파일들을 분리해주고 싶었다. 컴포넌트로 빼야할 부분은 빼고, 폴더명도 Pra 용어보다 직관적인 용어로 바꾸고자 한다.

- **파일에서 export 해서 내보낸 이름이 import해올때, 이름이 다른 경우가 몇군데 있었다.**  
```
// PraUpload.tsx
export default PRA;
// App.tsx
import Pra from "./pages/Pra/PraUpload";
```
이 경우에는 경로를 보며, 타고타고 들어가야 여기서 import를 해오는구나. 알 수가 있어서 이부분을 동일하게 맞춰주고 싶었다.

- **style로 따로 분리해 코드는 코드대로. 스타일은 스타일대로 분리해둔 파일들이 있는 반면에, 한 파일내에 코드와 스타일부분이 다 작성된 코드가 있었다.**  
```
│       ├── 📁HomeComp  
│            ├── 📁HomeMenus  
|                 ├── index.tsx  
|                 └── style.ts   
│       ├── 📁Layout  
│            ├── 📁SideBar  
|                 ├── RecentHistory.tsx  
|                 ├── index.tsx  
|                 └── style.tsx  
// 코드와 스타일이 같이 작성되어져 있는 파일들
│   ├── 📁pages  
|        ├── Home.tsx    
|        ├── MyReviews.tsx   
|        └── NotFound.tsx   
```
스타일이 같이 작성되어져있는 파일은 스타일을 수정하려면 스크롤을 내렸다가 올렸다 하며 봐야해서 불편함이 있었고,  
따로 분리하면 같이 보며 수정하기도 편하고 보기 편해지지 않을까? 라는 생각이 들었다.  
또한, 위와같이 `style.ts`로 작성된 파일이 있는 반면에 `style.tsx`로 작성된 파일이 있었다.  

- **테이블 폴더에 PdfSummary는 그 파일내에 columns를 다 적어준 반면에 Eul,Gap Table은 따로 각각 작성되어져있었다.**
```
│       ├── 📁Table  
│            └── 📁EulTable   
|                 ├── columns.tsx // columns1, columns2, columns3.tsx 파일  
|                 └── EulTable11.tsx // EulTable12, EulTable13, EulTable2.tsx 파일   
│            └── 📁GapTable   
|                 ├── GapTable1.tsx // GapTable2.tsx 파일  
|                 └── columns.tsx  // columns1.tsx 파일  
│            └── 📁PdfSummary  
|                 └── PdfSummaryTable1.tsx // PdfSummaryTable3.tsx 파일
```
PdfSummary는 columns명시를 각 테이블 파일 내에서 하고 있었고, Eul,Gap테이블은 따로 빼내어서 해서 각각의 테이블에서 import해와서 컬럼을 가져오고 있었다.  
하지만, columns파일 안에 있는 코드가 그리 길지 않았고, 같이 합쳐줘도 한 파일 내에서 바로바로 볼 수 있으므로 더 좋을거 같단 생각이 들었다.  

## 리뷰에 대한 감상

생각보다 고쳐야할 부분이 눈에 많이 보였으며, 파일안에 코드가 너무 길게 작성되어져있으면 잘 안읽히고 보기 힘들다는 느낌이 들었다.  
특히 depth가 깊은 코드들은 더욱 더 이런 느낌을 받았었다. 아무래도 긴 코드는 위로 올렸다가 내렸다가 하면서 봐야했기 때문인거같았다.  
그리고 처음부터 우리가 디렉토리구조, 파일명 등을 제대로 안 정하고 시작했기에 따로 노는 느낌이 들었었다. 리팩토링을 하며 이부분을 고쳐가고 싶은 생각이 들었다. 

## 어떤걸 리팩토링 해야할 것 같은지

디렉토리 전체 구조를 보고나니, 리팩토링을 진행하기 전에 우리만의 컨벤션을 정해, 그것을 지키며 리팩토링을 진행하면 어떨까? 라는 생각이 들었다.  
수정해야할 부분들을 다시한번 보면서 이걸 기반으로 컨벤션을 정해, 리팩토링을 진행하면 좋을 거 같다.  
코드리뷰하면서 수정해야할 부분과 추가적으로 더 보면서 수정할 부분은 리팩토링 하면 될 것 같다.  

리팩토링을 진행해야 하는 부분은 일단,  
pages> Pra 안에 있는 파일들을 각자의 기능에 맞게 분류하고, 이름도 변경하기.    
export하는 부분과 import 하는 부분의 이름을 동일하게 맞춰주기.   
.ts, .tsx 파일형식을 코드에 맞게 맞춰주기.  
Table 부분 columns를 각 테이블 파일에다가 합쳐주기.  
