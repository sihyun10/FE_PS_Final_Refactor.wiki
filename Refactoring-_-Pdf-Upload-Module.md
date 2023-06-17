## 기존 코드 설명

`PdfUploadModule`은 등기부등본 PDF를 브라우저에 업로드하고 서버에 전달해서 데이터를 받아오는 로직을 담당하고 있는 모듈이다.  
input 태그를 사용해 파일을 선택하여 업로드하거나,  
드래그 앤 드롭으로 파일을 브라우저에 업로드하는 것도 가능하다.  
서버에 전송시 모달창으로 전송과정을 표시하며,  
오류가 발생하면 에러 모달창을 표시한다.

즉, 파일 업로드, http 통신, 드래그 앤 드롭, 로딩 상태 표현, 모달 등 다양한 기능이 복합적으로 사용되고 있다.

## 왜 바꾸려고 했는가?

코드가 너무 길어서 가독성이 매우 나쁘다.  
특히, return되는 html의 구조는 depth도 깊어서 가독성이 더욱 안 좋다.

## 어떻게 바꾸기로 했는가?

수많은 함수와 상태 변수들이 서로 유기적으로 연결되어 있어서 손대기 어려웠다.  
그래서 우선 역할별로 컴포넌트를 분리하여 가독성을 개선하고자 했다.  
가독성이 좋아지면 추가로 개선해야 할 부분을 찾거나 리팩토링 하기도 수월해질 것이라 판단했기 때문이다.

코드가 길어서 단계별로 하나씩 진행하였으며,
이 과정에서 불필요한 함수 래핑이나 htrml 태그 래핑이 있는지도 체크하고 이를 수정했다.

## 리팩토링 과정

### 1. 모달 코드 분리 및 리팩토링

가장 먼저 큰 비중을 차지하는 모달을 분리했다.  
동일 디렉토리 내에 `UploadModal.tsx`를 만들고 기존 코드의 모달을 옮겼다.

모달은 총 3개로, 각각

1. 파일 오류시 모달.
2. 업로드 오류시 모달
3. 업로드 모달

로 구분할 수 있었다.

파일 오류 모달과 업로드 오류 모달은 구조가 동일하여 중복되는 코드가 있으므로,  
이를 `ErrorModal`컴포넌트로 추출하여 재사용함으로써 중복 코드를 줄였다.

```ts
const ErrorModal = (
  isOpen: boolean,
  onClose: () => void,
  title: string,
  message: string
) => {
  return (
    <CommonModal isOpen={isOpen} onClose={onClose} width={440} height={270}>
      <ModalContents>
        <ModalTitle>{title}</ModalTitle>
        <div style={{ color: "red" }}>{message}</div>
        <CommonButton width={200} height={50} type="button" onClick={onClose}>
          확인
        </CommonButton>
      </ModalContents>
    </CommonModal>
  );
};
```

모달의 onClose 이벤트 핸들러의 중괄호 {}는 생략할 수 있으므로,  
생략하여 코드를 한줄로 만들어서 한눈에 보기 쉽도록 하였다.

```ts
// 바뀌기 전
onClose={() => {
  setUploadErrorModalOpen(false);
}}

// 바뀐 코드
onClose={() => setUploadErrorModalOpen(false)}
```

업로드 모달 부분은 삼항연산자를 사용하여 html 구조 전체를 표현식으로 반환하고 있었다.  
이로 인해 코드의 depth가 깊어지고 가독성이 나빴다고 판단했다.

바뀌어야 하는 부분만 삼항연산자를 사용하는 것으로 수정하였다.

```ts
// 바뀌기 전
{
  isUploadComplete ? (
    <LoadingBar
      type="다운로드"
      progress={downloadProgress}
      start={isModalOpen}
    />
  ) : (
    <LoadingBar type="업로드" progress={uploadProgress} start={isModalOpen} />
  );
}
```

```ts
// 바뀐 코드
<div>
  <div>{fileName}</div>
  <br />
  <LoadingBar
    type={isUploadComplete ? "다운로드" : "업로드"}
    progress={isUploadComplete ? downloadProgress : uploadProgress}
    start={isModalOpen}
  />
</div>
```

```ts
// 바뀌기 전
{
  isUploading ? (
    <CommonButton
      color="gray"
      width={250}
      height={50}
      type="button"
      onClick={handleCancelUpload}
    >
      창닫기
    </CommonButton>
  ) : (
    <CommonButton width={400} height={50} type="button" onClick={ViewChange}>
      상세내역 페이지로 이동
    </CommonButton>
  );
}
```

```ts
// 바뀐 코드
<CommonButton
  bgcolor={isUploading ? "gray" : undefined}
  width={400}
  height={50}
  type="button"
  onClick={isUploading ? handleCancelUpload : ViewChange}
>
  {isUploading ? "창닫기" : "상세내역 페이지로 이동"}
</CommonButton>
```

아래 코드는 css 스타일을 인라인으로 지정하는 태그와 스타일 컴포넌트를 통해 지정한 태그가 섞여서 더욱 가독성이 나빴다.  
삼항연산자 개선과 더불어 인라인으로 스타일을 지정한`div`를 제거했다.  
내부에 텍스트가 2줄 이상일 때, 띄어쓰기를 위해 지정한 것이 의도였지 않을까 싶다.  
하지만, 텍스트를 `HeaderTitle` 태그로 감싸고 있기 때문에 flex 속성이 column 방향으로 적용되지 않고,  
이미 `<br />` 태그를 통해 줄바꿈 처리를 하고 있기 때문에 필요가 없는 래핑이었다.  
또한, `HeaderTitle`태그는 통일성있는 작명을 위해 `ModalTitle`로 이름을 변경하였다.

```ts
// 바뀌기 전

{
  isUploading ? (
    // 필요없는 div 래핑
    <div
      style={{
        display: "flex",
        flexDirection: "column",
        alignItems: "center",
        gap: "10px",
      }}
    >
      <HeaderTitle>
        지금 등기부등본에서
        <br />
        주소 정보를 읽어오고 있습니다.
      </HeaderTitle>
    </div>
  ) : (
    <div
      style={{
        display: "flex",
        flexDirection: "column",
        alignItems: "center",
        gap: "10px",
      }}
    >
      <HeaderTitle>등기부 등본 분석이 완료되었습니다</HeaderTitle>
    </div>
  );
}
```

```ts
// 바뀐 코드

<ModalTitle>
  {isUploading ? (
    <>
      지금 등기부등본에서
      <br />
      주소 정보를 읽어오고 있습니다.
    </>
  ) : (
    "등기부 등본 분석이 완료되었습니다"
  )}
</ModalTitle>
```

이렇게 정리한 모달들은 최상위에서 Fragment`<></>`로 래핑하기 때문에,  
`UploadModals` 컴포넌트는 단일 표현식만 return하고 있으므로 return을 생략하고 depth를 한칸 더 줄였다.

### 2. 드래그 앤 드롭 리팩토링

드래그 앤 드롭은 이미 `DragAndDrop.tsx`로 분리가 되어 있었기에 코드를 수정할 부분이 없는지 체크했다.

`onDropFiles` 함수에 같은 코드가 중복된 것을 수정했다.

```ts
// 바뀌기 전
const onDropFiles = (e: DragEvent<HTMLDivElement>) => {
  e.preventDefault();
  const newEvent: any = { target: { files: e.dataTransfer.files } };
  handleInputFile(newEvent);
  setIsDragging(false);
  setIsDragging(false); // 중복 코드
};
```

```ts
// 바뀐 코드
const onDropFiles = (e: DragEvent<HTMLDivElement>) => {
  e.preventDefault();
  const newEvent: any = { target: { files: e.dataTransfer.files } };
  handleInputFile(newEvent);
  setIsDragging(false);
};
```

드래그 앤 드롭 방식으로 파일을 업로드 할 때, 파일을 드래그해서 영역 위에 올렸다가 파일을 드롭하지 않고 그냥 취소해도 계속 드래그 영역이 활성화되어 있는 문제를 발견했다.

![ezgif-3-75b7984d0b](https://github.com/sihyun10/FE_PS_Final_Refactor/assets/94879006/01c8477b-2d4a-464d-9584-5c0d89fa58d4)

`dragLeave` 함수에서 `isDragging` 상태를 true로 세팅하는 코드가 원인이었다.  
이를 제거하여 문제를 해결했다.

```ts
// 바뀌기 전
const dragLeave = (e: DragEvent<HTMLDivElement>) => {
  e.preventDefault();
  setIsDragging(false);
  setIsDragging(true); // 문제의 코드
};
```

```ts
// 바뀐 코드
const dragLeave = (e: DragEvent<HTMLDivElement>) => {
  e.preventDefault();
  setIsDragging(false);
};
```

### 3. 파일 선택 input 분리

`DragAndDrop`에 children으로 전달될 내부 요소들은 파일을 선택하고 서버에 전송하는 요소들이었다.  
해당 요소들은 `FileSelectInput.tsx`로 분리하였다.

`input`태그에 `accept` 속성을 부여해서 `.pdf` 확장자 파일만 허용되도록 수정하고,  
`disabled` 속성은 제거하였다.  
`disabled`에 boolean 타입인 `isUploading` 상태를 전달해서 속성을 조절하는데,  
`isUploading`이 true가 될 때(즉 disabled 될때)가 업로드 버튼을 눌렀을 때 뿐이다.  
그런데 이 때는 이미 모달창이 열리기 때문에 파일 선택이나 X 버튼, 업로드 버튼이랑 상호작용할 일이 없다.  
모달을 닫으면 `isUploading` 상태는 어차피 false로 돌아가기 때문에 의미가 없다.

마찬가지의 이유로 `CancleButton`과 `업로드 버튼`의 `disabled` 속성도 제거하였다.

```ts
// 바뀌기 전
<input type="file" onChange={onFileChange} disabled={isUploading} />
```

```ts
// 바뀐 코드
<input type="file" onChange={onFileChange} accept=".pdf" />
```

`FileSelectInput`도 최상위에서 Fragment`<></>`로 래핑하기 때문에,  
return을 생략하고 depth를 한칸 더 줄였다.

### 4. 필요없는 래핑 제거

`handledDeletePDFfile` 함수는 그저 `resetFileState` 함수를 호출할 뿐이다.  
`handledDeletePDFfile` 함수를 사용해야 하는 컴포넌트에서 `resetFileState` 함수를 사용하면 되므로, `handledDeletePDFfile` 함수 제거.

`UploadHeader`, `FileSelectionWrapper`, `DropZone` 스타일 컴포넌트 제거.

### 5. 오타 수정

상태 선언 등에서 `Erorr`라고 오타를 발견하여 `Error`로 일괄 수정.

### 6. 디렉토리 정리 및 style.ts 분리

이미 디렉토리 리팩토링 단계에서 한 차례 정리한 이후인 상태에서,  
코드 분리로 인해 생긴 컴포넌트들을 한 번 더 정리하였다.

```
// 바뀌기 전

├── 📁PdfUploadModule
│   ├── CancelButton.tsx
│   ├── DragAndDrop.tsx
│   ├── LoadingBar.tsx
│   ├── SpinnerButton.tsx
│   ├── index.tsx
│   └── style.ts

```

```
// 바뀐 이후

├── 📁PdfUploadModule
│   ├── 📁Buttons
│   │   ├── CancelButton.tsx
│   │   └── SpinnerButton.tsx
│   ├── 📁DragAndDrop
│   │   ├── index.tsx
│   │   └── style.ts
│   ├── 📁FileSelectInput
│   │   ├── index.tsx
│   │   └── style.ts
│   ├── 📁LoadingBar
│   │   ├── index.tsx
│   │   └── style.ts
│   ├── 📁UploadModals
│   │   ├── index.tsx
│   │   └── style.ts
│   ├── index.tsx
│   └── style.ts

```

## 리팩토링 결과

각 역할별로 컴포넌트를 분리함으로써 업로드 모듈에서 return하는 구조의 코드가 아래와 같이 변경되었다.

```ts
// 바뀌기 전
return (
    <UploadContainer>
      <CommonModal
        isOpen={isErorrModalOpen}
        onClose={() => {
          setErorrModalOpen(false);
        }}
        width={440}
        height={270}
      >
        <ModalContents>
          <HeaderTitle>파일 오류 </HeaderTitle>
          <div style={{ color: 'red' }}>{modalMessage}</div>
          <CommonButton
            width={200}
            height={50}
            type="button"
            onClick={() => {
              setErorrModalOpen(false);
            }}
          >
            확인
          </CommonButton>
        </ModalContents>
      </CommonModal>

      <CommonModal
        isOpen={UploadErorrModalOpen}
        onClose={() => {
          setUploadErorrModalOpen(false);
        }}
        width={440}
        height={270}
      >
        <ModalContents>
          <HeaderTitle>업로드 오류 </HeaderTitle>
          <div style={{ color: 'red' }}>올바른 pdf파일이 아니거나 서버의 통신문제가 있습니다.</div>
          <CommonButton
            width={200}
            height={50}
            type="button"
            onClick={() => {
              setUploadErorrModalOpen(false);
            }}
          >
            확인
          </CommonButton>
        </ModalContents>
      </CommonModal>

      <CommonModal
        isOpen={isModalOpen}
        onClose={() => {
          handleCancelUpload();
          setModalIsOpen(false);
        }}
        width={550}
        height={420}
        lockBackground
      >
        <ModalContents>
          <div>
            {isUploading ? (
              <div
                style={{
                  display: 'flex',
                  flexDirection: 'column',
                  alignItems: 'center',
                  gap: '10px',
                }}
              >
                <HeaderTitle>
                  지금 등기부등본에서
                  <br />
                  주소 정보를 읽어오고 있습니다.
                </HeaderTitle>
              </div>
            ) : (
              <div
                style={{
                  display: 'flex',
                  flexDirection: 'column',
                  alignItems: 'center',
                  gap: '10px',
                }}
              >
                <HeaderTitle>등기부 등본 분석이 완료되었습니다</HeaderTitle>
              </div>
            )}
          </div>
          <div>
            <div>{fileName}</div>
            <br />
            {isUploadComplete ? (
              <LoadingBar type="다운로드" progress={downloadProgress} start={isModalOpen} />
            ) : (
              <LoadingBar type="업로드" progress={uploadProgress} start={isModalOpen} />
            )}
          </div>
          {isUploading ? (
            <CommonButton
              bgcolor="gray"
              width={250}
              height={50}
              type="button"
              onClick={handleCancelUpload}
            >
              창닫기
            </CommonButton>
          ) : (
            <CommonButton width={400} height={50} type="button" onClick={ViewChange}>
              상세내역 페이지로 이동
            </CommonButton>
          )}
        </ModalContents>
      </CommonModal>

      <UploadHeader>
        <HeaderTitle>등기부등본 파일 첨부</HeaderTitle>
        <Subtitle>
          {`*단일 PDF(${MAX_FILE_SIZE}MB 이하)만 업로드 가능합니다.`}
          <br />
          또한, 요약본 포함 등기부 파일만 심사진행이 가능합니다.
        </Subtitle>
      </UploadHeader>
      <UploadContent>
        <DragAndDrop handleInputFile={onFileChange}>
          <DropZone fileName={fileName}>
            <div style={{ height: '35px' }}>{!fileName && <PDFLogoImg src={PDfLogo} />}</div>
            <FileSelectionWrapper>
              <FileInputLabel labelWidth={labelWidth} selected={Boolean(fileName)}>
                <input type="file" onChange={onFileChange} disabled={isUploading} />
                <FileNameSpan>{fileName || '파일선택'}</FileNameSpan>
              </FileInputLabel>
              {!fileName || (
                <>
                  <SpinnerButton isUploading={isUploading} filename={fileName} />
                  <CancelButton onClick={handledDeletePDFfile} disabled={isUploading} />
                </>
              )}
            </FileSelectionWrapper>

            {!fileName ? (
              <DropTitle>또는 여기로 파일을 끌어주세요.</DropTitle>
            ) : (
              <UploadButtonWrapper>
                <CommonButton height={40} onClick={onFileUpload} disabled={isUploading}>
                  업로드
                </CommonButton>
              </UploadButtonWrapper>
            )}
          </DropZone>
        </DragAndDrop>
      </UploadContent>
    </UploadContainer>
  );
};
```

```ts
// 바뀐 코드
return (
  <UploadContainer>
    <UploadModals
      isErrorModalOpen={isErrorModalOpen}
      isUploadErrorModalOpen={isUploadErrorModalOpen}
      isModalOpen={isModalOpen}
      isUploading={isUploading}
      isUploadComplete={isUploadComplete}
      modalMessage={modalMessage}
      fileName={fileName}
      downloadProgress={downloadProgress}
      uploadProgress={uploadProgress}
      setErrorModalOpen={setErrorModalOpen}
      setUploadErrorModalOpen={setUploadErrorModalOpen}
      setModalIsOpen={setModalIsOpen}
      handleCancelUpload={handleCancelUpload}
      ViewChange={ViewChange}
    />
    <HeaderTitle>등기부등본 파일 첨부</HeaderTitle>
    <Subtitle>
      {`*단일 PDF(${MAX_FILE_SIZE}MB 이하)만 업로드 가능합니다.`}
      <br />
      또한, 요약본 포함 등기부 파일만 심사진행이 가능합니다.
    </Subtitle>

    <DragAndDrop handleInputFile={onFileChange}>
      <FileSelectInput
        fileName={fileName}
        labelWidth={labelWidth}
        isUploading={isUploading}
        onFileChange={onFileChange}
        onFileUpload={onFileUpload}
        resetFileState={resetFileState}
      />
    </DragAndDrop>
  </UploadContainer>
);
```

`UploadModals`에서는 `ErrorModal`컴포넌트를 사용하여 중복 코드를 제거하고,  
이벤트 핸들러의 중괄호를 생략함으로써 다음과 같이 코드를 개선하였다.

```ts
// 바뀌기 전
<CommonModal
  isOpen={isErrorModalOpen}
  onClose={() => {
    setErrorModalOpen(false);
  }}
  width={440}
  height={270}
>
  <ModalContents>
    <ModalTitle>파일 오류 </ModalTitle>
    <div style={{ color: "red" }}>{modalMessage}</div>
    <CommonButton
      width={200}
      height={50}
      type="button"
      onClick={() => {
        setErrorModalOpen(false);
      }}
    >
      확인
    </CommonButton>
  </ModalContents>
</CommonModal>

<CommonModal
  isOpen={UploadErrorModalOpen}
  onClose={() => {
    setUploadErrorModalOpen(false);
  }}
  width={440}
  height={270}
>
  <ModalContents>
    <ModalTitle>업로드 오류 </ModalTitle>
    <div style={{ color: "red" }}>
      올바른 pdf파일이 아니거나 서버의 통신문제가 있습니다.
    </div>
    <CommonButton
      width={200}
      height={50}
      type="button"
      onClick={() => {
        setUploadErrorModalOpen(false);
      }}
    >
      확인
    </CommonButton>
  </ModalContents>
</CommonModal>
```

```ts
// 바뀐 코드
<ErrorModal
  isOpen={isErrorModalOpen}
  onClose={() => setErrorModalOpen(false)}
  title="파일 오류"
  message={modalMessage}
/>
<ErrorModal
  isOpen={isUploadErrorModalOpen}
  onClose={() => setUploadErrorModalOpen(false)}
  title="업로드 오류"
  message="올바른 pdf파일이 아니거나 서버의 통신문제가 있습니다."
/>
```

## 자체 평가

html 구조는 분리하여 가독성이 많이 개선되었고,  
이 과정에서 중복 코드와 불필요한 래핑도 제거하여 코드를 개선할 수 있었다.

하지만 선언된 함수와 상태들은 손대지 못하고 그대로 둔 것이 아쉽다.  
때문에 현재로써는 분리한 각 컴포넌트에 전달하는 prop이 굉장히 많은 상태.  
로직을 잘 분석하면 더 효율적인 방법을 찾을 수 있을 것 같다.

추가로 리팩토링 할 수 있을 것 같은 요소가 있다.

- 선언된 상태가 많은데 상태 변수를 속성별로 그룹화하면 가독성을 높일 수 있을 것 같다.  
  그렇게 그룹화하면 각 함수 또는 상태간 유기성이 더 잘 파악되지 않을까? 그렇다면 함수와 상태들도 컴포넌트처럼 분리하여 더 쉽게 유지 보수할 수 있지 않을까?
- 단일 표현식만 반환하는 컴포넌트나 이벤트 핸들러는 return과 중괄호를 생략하는 것이 코드 depth를 줄일 수 있다.  
  기준을 좀 더 명확하게 정하여 컨벤션에 명시하면 좋을 것 같다.

## 새롭게 알게 된 것

return의 생략: 단일 표현식을 반환하는 경우 return을 생략할 수 있다. 때문에 html구조 요소만 반환하는 단순한 컴포넌트들은 코드의 depth를 줄여 가독성을 높일 수 있다.  
 또한, 이벤트 핸들러도 하나의 함수만 호출하는 경우에는 {}를 생략할 수 있다.  
 배웠던 내용들이지만 그동안 이 부분을 고려하지 않아서 실제 코드 작성할 때 적용할 생각을 못했다.

## 알아봐야 하는 것

독립적인 컴포넌트란? 컴포넌트를 분리하는 기준은?  
가장 이상적인 것은 처음 설계부터 컴포넌트를 잘 분리하는 것이겠지만, 이미 만들어진 컴포넌트를 분리할 때는 어떤 기준으로 분리하는가?  
분리할 수 있다면 무조건 분리하는 것이 좋은가?
