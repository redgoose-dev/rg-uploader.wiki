파일을 업로드하거나 삭제할때 실제로 서버에 업로드하거나 삭제하는(데이터베이스 작업) 일을 할 수 있어야 합니다.  
그래서 서버 프로그램을 url 형식으로 호출하고 json형식으로 결과값을 받을 수 있도록 php로 만들어진 데모 스크립트를 만들었습니다.

php형식으로된 데모 스크립트는 `demo/script/` 경로에 들어있으니 소스를 참고해주세요. 스크립트의 규칙은 다음 섹션을 참고해주세요. (참고로 데모 스크립트는 php로 작성했습니다.)  



## upload

파일을 업로드하는 스크립트에 대해서 알아보겠습니다.

우선 url로 접근할 수 있도록 서버 프로그램을 만듭니다.(언어의 종류는 상관없습니다)  
php로 만들어진 샘플코드는 [upload.php](https://github.com/RedgooseDev/rg-Uploader/blob/master/demo/script/upload.php)이며 참고하여 서버 프로그램을 작성합니다.

### source

스크립트가 호출되면 `$_FILES['file']` 형식으로 업로드한 파일 데이터가 넘어오는데 그걸로 서버에 업로드할때 사용하면 됩니다.

`$_FILES['file']`값은 다음과 같은 형태입니다.

```
$_FILES['file'] = [
	"name" => "filename.jpg",
	"type" => "image/jpeg",
	"tmp_name" => "/tmp/php/phpk63w1p",
	"error" => 0,
	"size" => 255176
];
```

### result

결과값은 json 형식으로 출력합니다.

__success text__
```
{
	"state" : "success",
	"response" : {
		"src" : "/upload/image-name.jpg",
		"name" : "image-name.jpg"
	}
}
```

__error text__
```
{
	"state" : "error",
	"response" : {
		"message" : "error message"
	}
}
```

### use script

스크립트를 작성했으면 사용할 수 있도록 옵션에 url 경로를 지정해줍니다. 옵션은 다음 링크를 참고해주세요.

https://github.com/RedgooseDev/rg-Uploader/wiki/Options#uploadscript

```
{
	uploadScript : '/script/upload.php'
}
```

만약 에러가 나면 console에 출력되므로 참고하세요.



## remove

파일을 삭제하는 스크립트에 대해서 알아보겠습니다.

php로 만들어진 샘플코드는 [remove.php](https://github.com/RedgooseDev/rg-Uploader/blob/master/demo/script/remove.php)이며 참고하여 서버 프로그램을 작성합니다.

### source

스크립트가 호출되면 `$_POST` 형식으로 삭제할 파일정보가 넘어옵니다.

`$_POST`값은 다음과 같은 형태입니다.

```
$_POST = [
	"id" => "filename",
	"name" => "image/jpeg",
	"lastModified" => "1425736742000",
	"lastModifiedDate" => "Sat Mar 07 2015 22:59:02 GMT+0900 (KST)",
	"size" => 197024,
	"type" => "image/jpeg",
	"src" => "upload/image-name.jpg"
];
```

### result

결과값은 json 형식으로 출력합니다.

__success text__
```
{
	"state" : "success",
	"response" : {}
}
```

__error text__
```
{
	"state" : "error",
	"response" : {}
}
```

### use script

스크립트를 작성했으면 사용할 수 있도록 옵션에 url 경로를 지정해줍니다. 옵션은 다음 링크를 참고해주세요.

https://github.com/RedgooseDev/rg-Uploader/wiki/Options#removescript

```
{
	removeScript : './script/remove.php'
}
```

만약 에러가 나면 console에 출력되므로 참고하세요.



## import data

옵션의 [queue.datas](https://github.com/RedgooseDev/rg-Uploader/wiki/Options#datas) 부분에서 배열 형태로 가져올 수 있지만 데이터가 들어있는 url을 입력하면 json형식으로된 데이터를 가져옵니다.  
여기에서 서버스크립트를 작성하여 json형식으로 출력하면 데이터를 가져올 수 있습니다.

json 데이터는 다음과 같은 형태입니다.

```
[
	{
		"id" : 8742867877,
		"name" : "img-demo-1.jpg",
		"size" : 53710,
		"src" : "./assets/img-demo-1.jpg",
		"type" : "image/jpeg"
	},
	{
		"id" : 6860860674,
		"name" : "img-demo-2.jpg",
		"size" : 129454,
		"src" : "./assets/img-demo-2.jpg",
		"type" : "image/jpeg"
	}
]
```

데모파일의 경로는 (json) `demo/script/data.json`, (php) `demo/script/data.php`입니다.