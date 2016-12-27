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


### {Function} import

```
/**
 * @Param {Array|String} src
 */
comp.queue.import(src);
```

큐에 등록할 데이터를 가져옵니다.  
파라메터가 배열 형식의 데이터가 될수도 있고 json 파일의 주소가 될 수 있습니다.


### {Function} delete

```
/**
 * @Param {Array} ids
 */
comp.queue.delete(ids);
```

큐를 삭제합니다. 배열로된 id값을 파라메터로 사용됩니다.


### {Function} selectQueue

```
/**
 * select queue
 *
 * @Param {number} id
 */
comp.queue.selectQueue(id);
```

큐를 선택합니다. `id`값이 없으면 전부 선택되거나 해제됩니다.


### {Function} selectQueueElement

```
/**
 * @Param {String} id
 * @Return {Object}
 */
comp.queue.selectQueueElement(id);
```

queue id 이름을 가진 큐 목록의 엘리먼트를 가져옵니다.


### {Function} getSize

```
/**
 * @Return {int}
 */
comp.queue.getSize();
```

큐에 등록된 파일들의 총 용량을 가져옵니다.