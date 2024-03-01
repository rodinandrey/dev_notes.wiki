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
ошибки валидации
```
@error('fieldType')
<div class="invalid-feedback">
    {{ $message }}
</div>
@enderror

<select
    name="fieldType"
    @class([
	'form-select',
	'is-invalid' => !empty($errors->first('fieldType')),
    ])
>

``` 