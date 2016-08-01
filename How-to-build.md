이 업로더 컴포넌트를 개발하거나 수정할때 css/js 파일들을 수정하면 빌드를 할 필요가 있습니다. 이에대한 구조와 빌드하는 방법을 알아보겠습니다.

컴포넌트를 개발할때 같은 환경으로 개발했습니다.



### structure

빌드를 하기에 앞서 컴포넌트의 소스와 빌드를 하면 어떤 파일로 만들어지는지 알아보겠습니다.


#### directory tree (src)

`src/` 경로에 있는 소스파일들의 구조는 다음과 같습니다.  
css는 [scss](http://sass-lang.com) 형식으로 작성되어있고, js는 [CommonJS](https://webpack.github.io/docs/commonjs.html) 형식으로 작성되었습니다.

파일들이 각 역할에 맞춰 나누어져 있으며 빌드과정을 통해 하나의 js나 css로 변환할 것입니다.

* src/
  - js/
    - FileUpload.js
    - KeyboardEvent.js
    - Language.js
    - Plugin.js
    - Queue.js
    - rg-Uploader.js
    - Template.js
    - Uploader.js
    - Util.js
  * scss/
    - icons.scss
    - lib.scss
    - plugins.scss
    - queue-style.scss
    - rg-uploader.scss


#### directory tree (dist)

소스파일에서 빌드된 파일들이 저장된 위치는 다음과 같습니다.  
이 파일들을 불러서 실질적으로 컴포넌트를 사용하는 css/js 파일들 입니다.


* dist/
  * css/
    - rg-uploader.min.css
  * js/
    - rg-uploader.pkgd.js
    - plugin.pkgd.js
  * fonts/



### How to build

이제 `src/`에 있는 파일들을 `dist/`로 변환시키는 작업에 대해서 알아보겠습니다.

#### check npm

먼저 npm이 설치되어 있어야 합니다. 설치되어있지 않다면 [node.js](https://nodejs.org/)를 설치하고 다음과정을 진행합니다.

#### install gulp

gulp를 통하여 빌드를 실행시켜야 하기 때문에 커멘드라인에서 gulp를 실행할 수 있어야 합니다. 다음과 같이 실행하여 전역으로 gulp를 설치합니다.

```
npm install -g gulp
```

#### install package

빌드에 필요한 패키지를 설치합니다. 설치할 패키지는 `package.json`에 기록되어 있으며 다음과 같은 명령어를 실행하면 필요한 모듈을 설치합니다.

```
npm install
```

> npm 버전이나 상황에 따라 오류가 날수도 있습니다.  
> 오류가 나면 메시지를 확인해보시고 구글링으로 해결해야할 것입니다.

#### build

필요한 준비물들을 다 설치했으면 빌드를 실행하겠습니다. gulp를 통한 빌드 스크립트는 `gulpfile.js`에 작성되어 있으니 그것을 활용하는것을 권장합니다.

scss파일들을 css파일로 변환하는 스크립트를 실행하는 커멘드라인은 다음과 같습니다.

```
gulp scss
```

이런 형식으로 소스파일`src/*`을 빌드하여 최종파일`dist/*`으로 변환하는 작업을 해줘야 합니다.

빌드 스크립트는 다음과 같습니다.

##### scss
```
gulp scss
```

실행할때마다 scss파일을 css 형식의 코드로 변환하고 `dist/css/rg-uploader.min.css` 파일로 저장합니다.

##### scss:watch

```
gulp scss:watch
```

`src/scss/*.scss` 파일이 변경될때마다 `scss`스크립트를 실행합니다.  
scss파일을 고칠때마다 매번 `scss`실행할 필요없이 자동으로 실행되기 때문에 굉장히 편리한 스크립트이며 보통 이것으로 사용합니다.


##### js

```
gulp js
```

`src/js/*.js` 파일들을 `dist/js/rg-uploader.pkgd.js` 파일로 빌드하는 스크립트입니다.  
[webpack](https://webpack.github.io)을 사용하며 실행해두고 소스파일을 수정하면 자동으로 빌드합니다.


##### js-plugin

```
gulp js-plugin
```

플러그인 js파일들(`plugins/*.plugin.js`)을 한 파일로 묶기위해 만든 스크립트 입니다. 빌드하면 `dist/js/plugin.pkgd.js` 파일로 저장됩니다.


##### js-plugin:watch

```
gulp js-plugin:watch
```

`scss:watch` 스크립트와 마찬가지로 스크립트를 실행해두고 플러그인 js파일을 수정하면 자동으로 빌드하여 output파일을 저장합니다.
