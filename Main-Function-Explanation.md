## PDF 업로드

사용자가 PDF 파일을 업로드하면 '파일크기, 잘못된 파일 형식이나 그 외의 오류'등을 확인 후, 아닐경우 ErrorModal을 띄웁니다.  
옳게 넣었다면 이제 PDF파일을 서버에 업로드 합니다.  
업로드 진행상태를 표시하며 완료가 되면 서버의 응답을 처리해주고 필요한 경우 데이터를 저장해줍니다.   
(이 과정에서 발생한 에러들 또한 처리하고 있습니다)  


![image](https://github.com/sihyun10/FE_PS_Final_Refactor/assets/92582664/4741f9a1-1b4d-4fa6-8bb8-f8a2838dc183)


## 지도와 로드뷰 표시


![image](https://github.com/sihyun10/FE_PS_Final_Refactor/assets/92582664/b9fa80d7-201b-4d71-907b-53d802815f7e)


## 데이터의 시각화 (테이블, 차트)

### 1. 테이블

테이블 기능 설명

![image](https://github.com/sihyun10/FE_PS_Final_Refactor/assets/92582664/7938f326-fdb5-4dcf-b65f-45127d939fe7)

### 2. 차트

차트 기능 설명

![image](https://github.com/sihyun10/FE_PS_Final_Refactor/assets/92582664/f6478a82-f925-4aa7-b8d7-25b8e89bf82e)


## 데이터의 전역상태관리

데이터 전역상태 zustand 라이브러리를 사용해, 어떻게 관리하고 있는지에 대한 설명