```
var uploader = new RGUploader(document.getElementById('selector'), {});
```

위와같이 컴포넌트 초기화를 할때 두번째 인자값이 object 타입의 옵션값을 넣을 수 있습니다.  
일부 작동예제는 데모 페이지를 참고해보시면 됩니다.

기본 옵션의 모습은 다음과 같습니다.
```
{
	autoUpload : false,
	externalFileForm : null,
	allowFileTypes : ['jpeg', 'png', 'gif'],
	limitSize : 1000000,
	limitSizeTotal : 3000000,
	uploadScript : null,
	removeScript : null,
	eventPrefixName : 'RG-',
	srcPrefixName : '',
	queue : {
		height : 150,
		limit : 10,
		style : 'list',
		buttons : [
			{
				name : 'remove queue',
				iconName : 'close',
				className : 'btn-remove-queue',
				action : function(app, file) {
					app.queue.removeQueue(file.id, false, true);
				}
			}
		]
		,datas : null
	},
	plugin : [],
	// upload parameters filter
	uploadParamsFilter : function(res) {},
	// upload data filtering
	uploadDataFilter : function(res) {},
	// remove parameters filter
	removeParamsFilter : function(res) {},
	// remove data filtering
	removeDataFilter : function(res) {},
	// progress upload
	uploadProgress : function(response, file) {},
	// complete upload
	uploadComplete : function(file) {},
	// all complete upload
	uploadCompleteAll : function(app) {},
	// fail upload
	uploadFail : function(file) {},
	// init app
	init : function(app) {}
}
```

옵션의 값은 이제부터 알아보도록 하겠습니다.


### autoUpload

`Default: false`

파일을 선택하면 즉시 업로드하는지에 대한 여부를 정합니다.


### externalFileForm

`Default: null`

파일을 업로드하는 폼 설렉터 형식으로 지정합니다. `ex) document.querySelector('input[type=file]')`


### allowFileTypes

`Default: ['jpeg', 'png', 'gif']`

업로드 허용하는 파일 확장자를 배열 형식으로 넣습니다.


### limitSize

`Default: 1000000`

파일 하나당 올릴수 있는 파일의 허용 용량입니다. (단위 : byte)


### limitSizeTotal

`Default: 3000000`

큐 전체로 올릴수 있는 파일들의 허용 용량입니다. (단위 : byte)


### uploadScript

`Default: null`

파일 업로드할때 실행하는 서버 프로그램 url을 입력합니다. `ex) ./script/upload.php`

`demo/script/upload.php` 경로에 php로 작성된 서버에 파일 업로드하는 스크립트가 있으니 참고해보시면 됩니다.  
결과값을 json으로 출력하므로 php가 아닌 다른언어로 작성 가능합니다.


### removeScript

`Default: null`

파일 삭제할때 실행하는 서버 프로그램 url을 입력합니다. `ex) ./script/remove.php`

`demo/script/remove.php` 경로에 서버에서 파일을 삭제하고 json형식으로 결과값을 출력하는 스크립트가 작성되어 있으니 참고해보시면 됩니다.


### eventPrefixName

`Default: 'RG-'`

이벤트 이름에 구분을 위하여 사용하는 이름입니다.


### srcPrefixName

`Default: ''`

첨부파일 경로의 프리픽스입니다. 파일 경로를 붙일때 사용할 수 있습니다.


### queue

```
Default: {
	height : 150,
	limit : 10,
	style : 'list',
	buttons : [
		{
			name : 'remove queue',
			iconName : 'close',
			action : function(app, file) {
				app.queue.removeQueue(file.id, false, true);
			}
		}
	]
	,datas : null
}
```

파일 큐에관한 옵션들의 모음입니다. object 타입이며 위의 default 값과같은 형태로 구성됩니다.  
그의 항목들의 설명은 다음과 같습니다.

##### height

`Default: 150`

큐 목록의 세로사이즈

##### limit

`Default: 10`

업로드할 수 있는 큐 목록의 최대갯수

##### style

`Default: 'list'`

큐 목록의 스타일

##### buttons

```
Default: [
	{
		name : 'remove queue',
		iconName : 'close',
		className : 'btn-remove-queue',
		action : function(app, file) {
			app.queue.removeQueue(file.id, false, true);
		}
	}
]
```

* __name__ : 버튼 이름
* __iconName__ : 아이콘 웹폰트의 이름입니다.  
https://design.google.com/icons/ 에서 아이콘을 찾아서 이름을 넣으면 됩니다.
* __className__ : 버튼 css 클래스 값입니다.  
버튼을 구분짓거나 상태를 달리하기 위하여 버튼의 클래스 이름을 지정할 수 있습니다.
* __show__ : function(파일 큐)  
버튼을 보일지 안보일지에 대한 여부를 정합니다. 예를들어 어떤 파일인지 확인하여 이미지라면 보이고, 이미지가 아니라면 안보이게 할 수 있습니다. `return true/false`로 출력여부를 정합니다.  
`show : function(file) { return (file.type.split('/')[0] == 'image'); }`
* __action__ : function(업로더 컨테이너, 파일 큐)  
버튼을 누르면 실행되는 액션

##### datas

`Default: null`

초기화할때 가져오는 큐 목록을 가져옵니다. `demo/script/data.json` 파일을 불러올 수 있습니다.


### plugin

`Default: []`

초기화할때 실행할 플러그인 목록  
자세한 내용은 https://github.com/RedgooseDev/rg-Uploader/wiki/Plugins 페이지의 내용을 확인하세요.


### uploadParamsFilter

```
Default : function(res) {
	return {
		foo : 'bar',
		red : 'apple'
	};
}
```
업로드시 서버로 요청할때 file과 같이 원하는 파라메터를 보낼 수 있습니다.  
파라메터인 `res`값은 업로드할 파일의 정보이니 참고하세요.  
위와같은 형식으로 넘길 파라메터를 리턴으로 보내주면 서버에서 `POST`값으로 넘어온것을 확인할 수 있습니다.


### uploadDataFilter

```
Default : function(res) {
	return res;
}
```

업로드할때 서버로 요청하고 결과값을 받을때 그 결과값을 가공할 필요가 있습니다.  
결과값을 이 옵션 메서드를 거치기 때문에 결과값을 가공하는데 사용할 수 있습니다. 컴포넌트에 사용되는 값의 형식은 다음과 같습니다.

```
{
	state : '(success|error)',
	response : {
		src : './upload/filename.jpg',
		name : 'filename.jpg'
	}
}
```


### removeParamsFilter

```
Default : function(res) {
	return res;
}
```
파일을 삭제할때 서버에 호출할때 추가적인 파라메터가 필요할때가 있습니다.  
서버 스크립트에 따라 요구하는 파라메터의 형식이 다양하기 때문에 파라메터를 보정할 필요가 있습니다. 그 과정을 거칠때 사용하는 옵션 메서드입니다.


### removeDataFilter

```
Default : function(res) {
	return res;
}
```

파일을 삭제할때 서버로 요청하고 결과값을 받을때 그 결과값을 가공할 필요가 있습니다.  
결과값을 이 옵션 메서드를 거치기 때문에 결과값을 가공하는데 사용할 수 있습니다. 컴포넌트에 사용되는 값의 형식은 다음과 같습니다. 

```
{
	state : '(success|error)',
	response : {}
}
```


### uploadProgress

`Default: function(response, file) {}`

큐가 업로딩하고 하는중에 호출되는 함수


### uploadComplete

`Default: function(file) {}`

큐의 업로드가 끝나면 호출되는 함수


### uploadCompleteAll

`Default: function(app) {}`

모든큐의 업로드가 끝나면 호출되는 함수


### uploadFail

`Default: function(file) {}`

큐가 오류났을때 호출되는 함수


### init

`Default: function(app) {}`

업로드의 초기화가 끝나면 실행되는 함수