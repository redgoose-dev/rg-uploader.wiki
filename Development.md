이 업로더 컴포넌트를 개발하거나 수정할때 css/js 파일들을 수정하면 빌드를 할 필요가 있습니다. 이에대한 구조와 빌드하는 방법을 알아보겠습니다.


## structure

빌드를 하기에 앞서 컴포넌트의 소스와 빌드를 하면 어떤 파일로 만들어지는지 알아보겠습니다.

### src

`src/` 경로에 있는 소스파일들의 구조는 다음과 같습니다.

- `/src/RG_Uploader`: `rg-uploader` 컴포넌트의 코어소스입니다.
- `/src/scss`: 스타일시트
- `/src/plugins`: 플러그인

### dist

`src/` 경로는 소스파일에서 빌드된 파일들이 만들어지는 장소입니다.


## Make development environment and build

개발환경을 구성하여 직접 컴포넌트를 수정할 수 있습니다.

### Install environment

다음과 같은 과정으로 개발환경을 구성합니다.

```
git clone https://github.com/RedgooseDev/rg-uploader.git
cd rg-uploader
yarn install
```

### Run development

컴포넌트 개발용 스크립트를 실행합니다.

```
yarn run dev
```

개발용 컴포넌트를 초기화하는 파일은 다음과 같으며 참고해주세요.

- `/src/development.html`
- `/src/development.js`

### Run production build

최종 빌드된 파일을 만드려면 다음 스크립트를 실행합니다.

```
yarn run build
```

이 과정이 끝나면 `/resource`와 `/dist` 디레토리에 파일들이 업데이트 됩니다.