## 기존 코드 설명



## 왜 바꾸려고 했는가?



## 어떻게 바꾸기로 했는가?

- 테이블 columns파일들 각각의 테이블에 통합
- 시세, 입지 테이블도 Table 컴포넌트에 작성
- style.ts로 css 분리가 안되어있는 파일들 분리
- 파일, 컴포넌트 이름 변경, import/export 변수 이름 통일
- common 디렉토리 정리하고 재분류
- 필요없는 파일이나 컴포넌트가 있으면 삭제
- PraDetail, PraPropertyInfo, PraPrice 리팩토링

## 리팩토링 과정

**1. src>components>Table>EulTable, GapTable 폴더에 있는 columns 파일들을 각각의 테이블 파일에 다 합치는 작업**

```
├── src  
│   ├── 📁components  
│       └── 📁Table  
│          └── 📁EulTable   
|            └── columns.tsx  
|            └── columns1.tsx  
|            └── columns2.tsx  
|            └── columns3.tsx  
│          └── 📁GapTable  
|            └── columns.tsx  
|            └── columns1.tsx 
```

columns 파일들이 따로따로 있는거보다 각각의 테이블에 columns가 있는게 더 파악하기 쉽기에 columns 파일들을 삭제 후, 각각의 테이블 파일에다가 합쳤습니다.

<br>

**2.  '갑구, 을구, 등기부요약' 테이블만 src>components>Table 에 있었는데, '시세, 입지' 테이블도 생성함.**

```
├── src  
│   ├── 📁components  
│       └── 📁Table  
│          └── 📁EulTable // 을구    
│          └── 📁GapTable // 갑구  
│          └── 📁PdfSummary // 등기부요약  
// 추가한 부분
│          └── 📁Location // 입지  
│          └── 📁MarketPrice // 시세  
```

Table 컴포넌트로 '을구, 갑구, 등기부요약' 페이지에 있는 테이블들을 다 Table 컴포넌트에서 관리하고 있습니다.  
하지만, 입지와 시세 부분의 페이지에 해당하는 테이블들은 각각 따로 관리되어져 있었기 때문에  
사이트에서 쓰이고 있는 테이블들은 Table 컴포넌트에서 한꺼번에 볼 수 있으면 좋기 때문에 이렇게 수정하였습니다.

<br>

**3.  style.ts로 css 분리가 안되어있는 파일들 분리**

```
├── src  
│   ├── 📁pages  
│       └── 📁Home  
│          └── index.tsx    
│          └── style.ts 
│       └── 📁MyReviews  
│          └── index.tsx    
│          └── style.ts  
│       └── 📁NotFound  
│          └── index.tsx    
│          └── style.ts   
│       └── 📁Upload  
│          └── index.tsx    
│          └── style.ts  
```

Home, MyReviews, NotFound, Upload 파일에서 style.ts로 스타일 코드를 따로 분리하였습니다.  
우리의 코드 컨벤션 '**css 분리 규칙**'을 따르며, 통일성을 맞추기 위해서입니다.

<br>

**4. 파일, 컴포넌트 이름 변경, import/export 변수 이름 통일**



## 리팩토링 결과

1. src>components>Table>EulTable, GapTable 폴더에 columns를 다 따로따로 파일로 작성해, import해서 불러왔는데, 이렇게 따로따로 노는거보다 각각의 테이블 파일에 다 합치는게 파악하기 쉬워 합쳤습니다.

2. 사이트에서 탭별로 사용되는 테이블을 한 폴더 안에 넣어두면 파악하기 쉽기에 시세파트에서 쓰이는 테이블 부분도 src>components>Table 폴더에 생성하였습니다. 이 과정에서 사용하지 않아도 되는 styled 부분 수정하였습니다.

3. 현재, 코드안에 스타일이 작성되어있는 경우도 있고, 아닌경우도 있었습니다. 코드와 스타일이 길어지게 되는 경우, 가독성이 떨어진다 생각해, 코드는 코드대로. 스타일은 스타일대로 분리하였습니다. 하지만, 코드와 스타일 부분이 한눈에 보기 쉬운 파일들이 있었습니다. 이 경우엔 굳이? 스타일파일을 따로 생성해 나누는게 비효율적이라 생각이 들어 이부분은 건들이지 않았습니다.

## 자체 평가

## 새롭게 알게 된 것

## 알아봐야 하는 것
