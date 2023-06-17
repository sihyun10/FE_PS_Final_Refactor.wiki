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

### 코드가 너무 긴 파일이 있다.

코드가 너무 길어서 한눈에 내용이 파악되지 않는 파일들이 많다.     

### pages > Pra라는 폴더의 분류 기준이 명확하지 않다.  
```
│   ├── 📁pages    
│        ├── 📁Pra  
│             ├── PraDetail.tsx   
│             ├── PraPrice.tsx  
│             └── PraUpload.tsx 
```
우선, Pra 디렉토리의 이름만 봐서는 어떤 역할을 하고 있는지 구분이 안된다.   
Pra 라는 용어를 확인 해본 결과 부동산 관련 용어인데, 개발자 입장에서는 직관적이지 않다고 판단된다.   
내부 파일을 살펴본 결과 components와 pages로 분류할 수 있는 파일들이 섞여있다.   
Pra 디렉토리만 따로 혼자 관리되고 있는데, 그렇게 관리해야 하는 이유가 분명하지 않다.     
아무래도 작업 중 임시로 분류해놓은 그대로 남아있는 것 같다.  


### export 이름과 import 이름 통일되지 않는 경우들
```
// PraUpload.tsx
export default PRA;

// App.tsx
import Pra from "./pages/Pra/PraUpload";
```
하나의 컴포넌트가 export 될 때의 이름과, import 될 때의 이름이 다른 경우들이 있다.   
이런 경우에는 경로를 타고타고 추적해야해서 유지 보수 측면에서 좋지 않고,   
당장에 코드를 보며 많이 헷갈렸다.

### 스타일을 style.ts로 분리한 경우와 한 파일내에 모두 작성된 경우의 기준이 명확하지 않음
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
│   ├── 📁pages  
|        |  // 코드와 스타일이 같이 작성되어져 있는 파일들
|        ├── Home.tsx    
|        ├── MyReviews.tsx   
|        └── NotFound.tsx   
```
스타일 컴포넌트를 분리한 경우와 분리하지 않고 한 파일내에 모두 작성한 경우가 섞여있다.   
코드가 길어지면 스크롤을 위아래로 옮기며 코드를 확인해야 하는 불편함을 고려하면 스타일을 분리는 것도 좋은 방법이라 생각된다.   
하지만 분리하는 기준이 명확하지 않다.   
어떤 컴포넌트는 굳이 나누지 않아도 한 눈에 보일 것 같은데 나눈 경우가 있는 반면,   
너무 길어서 보기 불편한데도 나누지 않은 경우가 있었다.   
통일성 있게 모두 분리하면 유지 보수에 유리하지 않을까하는 생각이 들었다.  

또한, 위와같이 `style.ts`로 작성된 파일이 있는 반면에 `style.tsx`로 작성된 파일이 있어서,   
`ts`와 `tsx`도 혼재되어 있다.

### 테이블 columns과 테이블 컴포넌트의 분리 기준이 섞여있음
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
테이블 중 PdfSummary는 columns명시를 각 테이블 파일 내에서 하고 있는 반면,   
Eul과 Gap은 따로 Column 파일로 분리하고 매칭되는 테이블 컴포넌트에서 import해서 사용하고 있다.     

상기 스타일 컴포넌트 분리와 비슷한 문제.   
하지만 스타일 컴포넌트 분리는 상황에 따라 다르겠지만,   
columns는 각 테이블에 종속되는 변수이므로 같이 합쳐져 있는 방식이 보다 깔끔한 것 같았다.
  
## 리뷰에 대한 감상

디렉토리는 이미 파일 역할별로 분류하고 있으므로 고칠 부분이 많지 않다고 생각했으나 살펴보니 개선해야 할 부분이 많았다.   
특히, 한 파일내의 코드가 너무 길면 어떤 코드인지 파악이 어렵고 자세히 살피기에도 힘들었다. depth가 깊은 코드들은 이런 느낌을 더욱 강하게 받았다.   
디렉토리 구조뿐만 아니라 파일명, 컴포넌트명 등 작명 방식도 따로 노는 느낌이 강하다.   
보다 직관적으로 파악될 수 있도록 바꾸고 싶은 부분이었다.    

## 어떤걸 리팩토링 해야할 것 같은지

우선 디렉토리 코드 리뷰 결과 수정이 필요하다고 판단된 부분은 다음과 같다.  
* pages> Pra 안에 있는 파일들을 각자의 기능에 맞게 분류하고, 이름도 변경하기.    
* export하는 부분과 import 하는 부분의 이름을 동일하게 맞춰주기.   
* .ts, .tsx 파일형식을 코드에 맞게 맞춰주기.  
* Table 부분 columns를 각 테이블 파일에다가 합쳐주기.  

하지만 바로 리팩토리을 하기보다, 먼저 팀의 공통적인 규칙(컨벤션)을 정하는 것이 우선이라 생각되었다.   
현재 주요한 문제들이 통일성이 없다는 점에 기인하기 때문이다.   
이후 팀 컨벤션을 기준 삼아 하나씩 코드리뷰하면서 리팩토링을 하는 것이 좋을 것 같다.