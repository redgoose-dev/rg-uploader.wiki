컴포넌트를 컨트롤하기 위하여 사용 가능한 메서드와 객체를 사용하여 컨트롤을 할 수 있어야 합니다.  
이 페이지에서 객체에 대해서 자세히 다루도록 하겠습니다.


## Ready

우선 시작하기전에 컴포넌트 인스턴스 객체를 만듭니다. 인스턴스 객체의 이름은 `comp`로 정하겠습니다.

```
var comp = new RGUploader($(element));
```



## RGUploader

__filename : rg-Uploader.js__

객체가 만들어지는 전역함수이며 출발점이 되는 장소이기도 합니다. 인스턴스 객체를 만들어 확인해보면 이 객체인것을 볼 수 있습니다.

### plugin

`comp.plugin`

플러그인 모듈로 접근할 수 있습니다.

### queue

`comp.queue`

파일 큐 모듈로 접근할 수 있습니다.

### uploader

`comp.uploader`

업로더 모듈로 접근할 수 있습니다.

### util

`comp.util`

Util 모듈로 접근할 수 있습니다.

### lang

`comp.lang`

Language 모듈로 접근할 수 있습니다.

### {Object} options

`comp.options`

객체를 만들때 넣었던 옵션값입니다.

### {Object} $container

`comp.$container`

컴포넌트의 컨테이너가 되는 엘리먼트입니다.

### {Function} eventReceiver

```
/**
 * @Param {String} type
 * @Param {*} type
 */
comp.eventReceiver(type, value);
```

특정 이벤트가 일어났을때 플러그인으로 값을 전달합니다.  
어느곳에서 이벤트가 일어났을때 플러그인으로 이벤트가 일어났다고 알려주고, 값을 전달해주는 역할을 합니다.

플러그인 모듈의 [eventListener](http://) 메서드로 값을 전달하며 자세히 다루겠습니다.



## Uploader

__filename : Uploader.js__

파일 업로드에 관한 모듈입니다. 파일첨부 이벤트를 만들고 업로드할 파일 리스트를 관리하고, Queue 모듈로 전달해줍니다.

### {Object} $uploadElement

`comp.uploader.$uploadElement`

컴포넌트 이벤트가 걸려져있는 파일첨부 엘리먼트`input[type=file]`입니다.


### {Array} readyItems

`comp.uploader.readyItems`

업로드 대기중인 파일들 목록입니다.


### {Boolean} uploading

`comp.uploader.uploading`

업로드를 하고있으면 `true`로 변합니다. 업로드를 하지않거나 끝났으면 `false`로 변합니다.  
중복 업로드를 막기위해 검사하는 용도로 만들어졌습니다.

### {Function} play

```
/**
 * @Param {Object} $el 파일첨부 폼
 * @Param {Array} files 업로드할 File 형식의 데이터
 */
comp.uploader.play($el, files);
```

파일을 업로드 메서드입니다.
업로드 데이터는 `$el`과 `files`에서 가져오지만 둘중에 하나만 업로드합니다.

### {Function} upload

`comp.uploader.upload();`

`readyItems` 값에있는 파일 데이터를 업로드를 합니다.

### {Function} addUploadElements

`comp.uploader.addUploadElements($el);`

컴포넌트 파일첨부 엘리먼트를 추가합니다.

### {Function} resetEvent

`comp.uploader.resetEvent($el);`

파일첨부 폼을 리셋시킵니다. 파라메터가 없으면 `$uploadElement` 값에있는 엘리먼트를 리셋합니다.



## Queue

__filename : Queue.js__

업로드한 파일을 관리하는 모듈입니다.

### {Object} options

`comp.queue.options`

옵션에서의 큐 부분을 저장합니다.

### {Object} items

`comp.queue.items = { ids : [], files : [] }`

큐의 데이터를 저장하는 변수입니다. ids, file 두가지의 배열값이 있으며, `ids`는 큐가 구분이 되는 값이고, `files`는 데이터를 담고 있습니다.

ids값을 검색하여 순서를 알아낸 후 files값을 가져오기 위하여 `ids`와 `files`값을 나누었습니다.

### {String} style

`comp.queue.style`

현재 큐의 스타일의 이름입니다.

### {Object} $queue

`comp.queue.$queue`

큐 목록의 엘리먼트

### {Function} findItem

```
/**
 * @Param {int} id
 * @Return {Object}
 */
comp.queue.findItem(id);
```

`id`값을 이용하여 `item.files`에 원하는 file값을 가져옵니다.

### {Function} changeStyle

```
/**
 * @Param {String} styleName
 */
comp.queue.changeStyle(styleName);
```

큐의 스타일을 바꿉니다.

