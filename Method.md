컴포넌트를 컨트롤하기 위하여 사용 가능한 메서드와 객체를 사용하여 컨트롤을 할 수 있어야 합니다.  
이 페이지에서 객체에 대해서 자세히 다루도록 하겠습니다.


## Ready

우선 시작하기전에 컴포넌트 인스턴스 객체를 만듭니다. 인스턴스 객체의 이름은 `comp`로 정하겠습니다.

```
var comp = new RGUploader(element);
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

컴포넌트의 컨테이너가 되는 jquery 엘리먼트입니다.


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