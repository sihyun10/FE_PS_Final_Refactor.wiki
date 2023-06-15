## 기존 프로젝트 개요

'**담보 물건 심사 서비스**'를 제공하고 있는 웹 사이트로 해당 담보 물건에 대한 정보를 한 곳에서 빠르게 파악할 수 있습니다.  

시세 정보 크롤링 및 등기부 등본 PDF 파싱을 통해, 필요로 하는 정보를 사이트에서 볼 수 있으며,  
등기부 등본 pdf 파일 하나만으로 요약, 시세, 입지 정보 등을 제공해줍니다.  

**원본 Repo 링크** : https://github.com/growing-devs/easy-to-real-estate-frontend  

## 주요 기능
### PDF 업로드

사용자가 PDF 파일을 업로드하면 '파일크기, 잘못된 파일 형식이나 그 외의 오류'등을 확인 후, 아닐경우 ErrorModal을 띄웁니다.  
옳게 넣었다면 이제 PDF파일을 서버에 업로드 합니다.  
업로드 진행상태를 표시하며 완료가 되면 서버의 응답을 처리해주고 필요한 경우 데이터를 저장해줍니다.   
(이 과정에서 발생한 에러들 또한 처리하고 있습니다)  


![image](https://github.com/sihyun10/FE_PS_Final_Refactor/assets/92582664/4741f9a1-1b4d-4fa6-8bb8-f8a2838dc183)


### 지도와 로드뷰 표시

Kakao 지도 api를 사용해, 지도와 로드뷰를 표시하고 있습니다.  
지도의 중심좌표와 로드뷰의 위치가 바뀔때마다 해당 위치에 맞는 지도와 로드뷰를 표시해줍니다.  
```typescript
interface positionProps {
  newLat: number;
  newLng: number;
}

const Map = ({ newLat, newLng }: positionProps) => {
  const [kakaoMap, setKakaoMap] = useState<any>(null);
  const mapCenter = new window.kakao.maps.LatLng(newLat, newLng);
```
위와 같이 newLat, newLng 속성을 받아 mapCenter 지도의 중심좌표를 나타내줍니다.


<br>

![image](https://github.com/sihyun10/FE_PS_Final_Refactor/assets/92582664/b9fa80d7-201b-4d71-907b-53d802815f7e)


### 데이터의 시각화 (테이블, 차트)

#### 1. 테이블

React Table 라이브러리를 사용해, 테이블을 구현하였고, 페이지마다 테이블이 사용되었기에 공용 컴포넌트로 만들었습니다. 
```typescript
export interface TableProps {
  tableData: any[]; // 테이블에 표시할 데이터 배열
  tableColumns: Column<any>[]; // 테이블에 표시할 컬럼 설정 배열
  maxHeight?: string; // 테이블 높이 설정 (default: '200px')
  disableScroll?: boolean; // 스크롤 제거 여부 (default: false 스크롤 있음)
  width?: string[]; // 각 열의 너비값 배열 (tableColumns 배열의 순서와 일치해야함)
  renderCell?: (value: string, column: any) => string | JSX.Element; // renderCell 함수 타입 추가
}
```
이 공용 테이블을 가져다 사용할때, 위와 같은 속성들을 설정해서 사용할 수 있습니다.  

<br>

![image](https://github.com/sihyun10/FE_PS_Final_Refactor/assets/92582664/7938f326-fdb5-4dcf-b65f-45127d939fe7)

#### 2. 차트

d3 차트 라이브러리를 사용해 구현되었고, area 차트는 쓰지 않고, dot 차트만 보여주고 있습니다.  
세션 스토리지에 저장된 전역 데이터를 가져와 데이터 전처리를 한 뒤에 프랍스로 차트 컴포넌트에 주고 있습니다. 

<br>

![image](https://github.com/sihyun10/FE_PS_Final_Refactor/assets/92582664/f6478a82-f925-4aa7-b8d7-25b8e89bf82e)


### 데이터의 전역상태관리

zustand 라이브러리를 사용해 전역 상태를 관리하는 store를 생성합니다.  
zustand 라이브러리에서 제공하는 미들웨어 '**persist**'함수를 활용해 **세션 스토리지에 저장**하고 있습니다.  
세션 스토리지에 저장하는 이유는 등기부등본 관련 데이터에 포함된 개인 정보를 로컬 스토리지에 저장하면 보안 상 안전하지 않기 때문에, 브라우저 탭을 닫으면 초기화되도록 하였습니다.