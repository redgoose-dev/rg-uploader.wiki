기본 컴포넌트에서 기능을 추가하기 위하여 플러그인을 만들었습니다.  
이것을 소개하고 개발하는 내용에 대해서 다루겠습니다.



## demo & how to use

플러그인이 사용된 데모는 다음 경로에서 확인할 수 있으며 소스를 참고하여 사용할 수 있습니다.

http://projects.redgoose.me/2016/rg-Uploader/demo/plugins.html



## plugin files

플러그인 파일들은 `plugins/`경로에 들어있습니다. 이것들을 따로 사용할 수 있고, 모두 합쳐서 사용할 수 있습니다.

따로 사용한다면 `plugins/{name}.plugin.js` 경로형식으로 사용하거나 모든 플러그인을 사용하려면 소스가 합쳐진 경로`dest/js/plugin.pkgd.js`를 사용하면 됩니다.

플러그인 소스를 합치는 법은 다음 링크를 참고해주세요.

https://github.com/RedgooseDev/rg-Uploader/wiki/How-to-build#js-plugin



## develop plugin

업로드 컴포넌트 기능을 확장하기 위하여 우리는 플러그인을 개발할 수 있어야 합니다. 플러그인 개발을 위하여 약간의 규칙에 맞게 작성하기만 하면 됩니다.

### initial plugin

먼저 기본적인 플러그인의 소스는 다음과 같이 구성됩니다.

```
function Foo() {

    this.name = 'Foo';
    
    var self = this;
    var app = null;
    
    // bar
    this.bar = function() {
        console.log("it's bar");
    }
    
    // initial plugin
    this.init = function(parent) {
        app = parent;
        
        console.log('hello Foo');
    }
}
```

위의 소스에 의하면 `Foo`라는 함수를 만들었습니다.  
이것을 로드하고 컴포넌트 초기화 옵션의 plugin 항목에서 `{ name : 'foo', obj : new Foo() }`형식으로 플러그인으로 접근할 수 있는 name값과 플러그인 객체 obj값을 설정하면 `init()` 메서드가 실행되고, 접근할 수 있게 됩니다.

```
var comp = new RGUploader($element, {
	plugin : [
	    { name : 'foo', obj : new Foo() }
	]
});
```

이렇게 `comp`라는 이름으로 컴포넌트를 만들었습니다. 컴포넌트 초기화가 끝났으면 플러그인을 접근할 수 있습니다.

```
console.log(comp.plugin.child.foo);
```

### use method

이번에는 테스트로 만들어본 `bar()`라는 메서드를 실행해보겠습니다.

```
conp.plugin.child.foo.bar();
```

이런 형태로 메서드를 실행하거나 값을 사용할 수 있습니다.



## eventListener

_사실 이 부분을 구상하기가 대단히 까다로웠습니다._

컴포넌트 내부에서 다양한 이벤트들이 일어납니다.(무언가 선택하거나 업로드하거나 업로드 중이거나)  
이것들이 언제 어디서 일어날지 알수가 없습니다. 그래서 어느 이벤트가 일어날때 신호를 보내고 받는 작업이 필요합니다.

규칙은 자유롭게 사용하면서 어디든지 사용하기 위하여 도구로 만들기로 했습니다. 컴포넌트나 플러그인에 관계없이 사용할 수 있습니다.


### send event

원하는 타이밍에 이벤트를 보내기 위하여 다음과 같은 메서드를 실행합니다.

```
comp.eventReceiver(eventName, value);
```

두가지의 파라메터가 필요한데 첫번째인 `eventName`값은 보내는곳과 받는곳을 연결시켜주는 주소가 되는 키워드이며 두번째인 `value`값은 이벤트를 전달할때 같이보낼 값입니다.

컴포넌트에 이미 몇군데에 `eventReceiver()`메서드가 들어가 있습니다. 

* `queue.changeStyle`  
  큐 스타일을 변경할때 호출합니다.
* `queue.selectQueue`  
  큐를 선택할때 호출합니다.
* `queue.addProgress`  
  파일 업로드 대기열에 올라올때 호출합니다.
* `queue.updateProgress`  
  큐가 업로드중이고 상태가 변할때 호출합니다.(업로드 진행률 갱신때 사용됩니다.)
* `queue.uploadComplete`  
  업로드가 완료되었을때 호출합니다.
* `queue.uploadCompleteAll`  
  모든큐의 업로드가 완료되었을때 호출합니다.
* `queue.removeQueue`  
  큐가 삭제되었을때 호출합니다.

### listener event

이번에는 플러그인에서 이벤트를 받을 준비해야합니다. 전 섹션에서 봤던 `Foo` 플러그인에서 이벤트 리스너 메서드를 넣어보겠습니다. (기본으로 들어가던 부분은 삭제하고 `eventListener()` 메서드만 넣겠습니다.)

```
function Foo() {
    this.eventListener = function(type, value)
    {
        switch(type) {
            case 'queue.uploadComplete':
                console.log('act `queue.uploadComplete`');
                break;

            case 'queue.removeQueue':
                console.log('act `queue.removeQueue`');
                break;
        }
    }
}
```

`eventReceiver()`가 실행될때 모든 플러그인의 `eventListener()`메서드가 실행됩니다.  
`type`값으로 어떤 이벤트가 실행이 되었는지 구분을 할 수 있어서 반드시 분기처리를 해줘야합니다.

컴포넌트와 플러그인의 이벤트 전달을 이해하려면 `eventReceiver`와 `eventListener`의 테스트로 값을 전달해보면서 이해하시는것을 권장드립니다.