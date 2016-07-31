업로더를 설치하기 위하여 다음과 같은 절차를 보고 작업해주면 됩니다.


## load css and js

이 업로더를 개발할때 jquery 라이브러리를 사용하여 개발했습니다. 먼저 jquery와 업로더 css, js를 불러옵니다.

&lt;head/> 엘리먼트에 다음과 같이 rg-loader css를 불러옵니다.

```
<link rel="stylesheet" href="dist/css/rg-uploader.min.css">
```


&lt;body/> 하단에 js파일들을 불러옵니다.

```
<script src="vendor/jquery/jquery-3.1.0.min.js"></script>
<script src="dist/js/rg-uploader.pkgd.js"></script>
```


## add component element

업로더 컴포넌트를 넣을 자리에 다음과 같은 기본 엘리먼트를 넣습니다.  
*컴포넌트를 작동시킬 고유이름은 `id=compUploader`로 정했습니다.*

```
<article class="rg-uploader" id="compUploader">
	<header>
		<h1>File upload</h1>
		<p>아래 업로드 버튼을 눌러서 파일을 추가합니다.</p>
	</header>
	<div class="body" data-comp="queue">
		<div class="col queue" data-element="queue"><ul></ul></div>
	</div>
	<footer>
		<nav>
			<label class="add-file">
				<input type="file" data-element="addfiles" multiple>
				<i class="material-icons">add_circle_outline</i>
				<span>Add files</span>
			</label>
			<a href="#" data-element="startUpload" class="start-upload">
				<i class="material-icons">play_circle_outline</i>
				<span>Start upload</span>
			</a>
		</nav>
	</footer>
</article>
```

최소 필요한 컴포넌트의 엘리먼트는 다음과 같습니다.

```
<article class="rg-uploader" id="compUploader">
	<div class="body" data-comp="queue">
		<div class="col queue" data-element="queue"><ul></ul></div>
	</div>
</article>
```


## Initial component

css, js를 로드하고 업로더 컴포넌트 엘리먼트까지 삽입했으면 컴포넌트를 다음과 같이 초기화를 합니다.  

```
var uploader = new RGUploader($('#compUploader'), {});
```

new 키워드로 업로더 인스턴스 객체를 만들며, 초기화를 할때 두개의 파라메터가 필요합니다.  
첫번째 파라메터는 엘리먼트 선택자를 넣으면 되고, 두번째는 옵션이며 없어도 작동에 지장이 없습니다.

많은 옵션이 있으며 옵션에 대한 설명은 다음 링크를 참고해주세요.

https://github.com/RedgooseDev/rg-Uploader/wiki/Options
