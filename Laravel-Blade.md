когда нужно указать дополнительный класс по условию

вместо
```
<div class="avatar float-end @if($item->isDone()) bg-success @endif " >
```
делаем
```                
<div @class([
    'avatar float-end',
    'bg-success' => $item->isDone(),
])>
```