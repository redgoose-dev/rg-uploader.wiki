css로 큐 스타일을 변경하거나 확장할 수 있습니다.  
취향이나 상황에 따라 스타일이 변해야 한다는 점에 대해서 중요하게 생각하고 있어서 option에서 `queue.style` 항목([링크](https://github.com/RedgooseDev/rg-Uploader/wiki/Options#style))에 스타일 이름을 선택할 수 있습니다. 물론 플러그인으로 스타일을 컨트롤 하는것도 가능합니다.([링크]() 참고)

### style

기본적으로 만들어진 스타일을 소개합니다. `list`, `web`, `album` 3가지의 스타일이 있습니다.

#### list

![style list](assets/style-list.jpg)

#### web

![style list](assets/style-web.jpg)

#### album

![style list](assets/style-album.jpg)



### develop style

파일 목록부분의 디자인을 변경하거나 새로운 스타일을 추가하고 싶을때 html/css에 대해서 파악하고 있어야 합니다. 이에대해 파악이 가능한 부분들을 안내해 드립니다.

#### html

큐의 html 요소는 `src/js/Template.js`에 `loading`, `error`, `complete` 상황에 맞게 템플릿 엘리먼트가 들어있습니다.  
필요에 따라 수정하고 다시 빌드하면 됩니다.

#### css

css는 `src/scss/queue-style.scss`에 `.style-list`, `.style-web`, `.style-album` 이름의 클래스로 작성되어있으니 이를 수정하거나 새로운 스타일을 추가하고 빌드해서 사용하면 됩니다.

#### build

scss와 js를 빌드하는것에 대한 자세한 내용은 (링크)를 참고하시면 됩니다.

