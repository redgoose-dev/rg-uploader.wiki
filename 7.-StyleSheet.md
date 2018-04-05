우선 알아야할 점은 css는 [scss](http://sass-lang.com)으로 작성되었습니다.

소스인 scss와 빌드된 css 파일의 위치는 [structure](https://github.com/RedgooseDev/rg-Uploader/wiki/How-to-build#structure) 섹션을 참고해주세요.



## scss files

컴포넌트를 구성하는 scss는 다음과 같습니다. 파일들이 있는 경로는 `src/scss/`입니다.

#### lib.scss

자주 사용되는 변수와 mixin 몇가지가 들어있는 라이브러리 scss입니다.

#### icons.scss

[Matrial design icons](https://design.google.com/icons/) 아이콘글꼴을 불러오고 초기화하는 scss입니다.

#### rg-uploader.scss

컴포넌트의 메인 scss입니다.

#### plugins.scss

플러그인에 관련된 스타일이 있습니다.

#### queue-style.scss

Queue style에 관련된 스타일이 있습니다.



## Icons

컴포넌트에서 들어가는 아이콘은 [Matrial design icons](https://design.google.com/icons/)에서 사용되었습니다.

아이콘을 선택하고 오른쪽 아래의 `ICON FONT`버튼을 누르면 아이콘을 사용하는 방법과 소스를 볼 수 있습니다.  
`<i class="material-icons">report_problem</i>`형식으로 아이콘을 넣을 수 있는겁니다.
