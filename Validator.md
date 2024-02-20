Есть несколько способов добавить дополнительные проверки после вызова $this->validate($this->rules())
```
$this->validateWith($this->rules(), function ($validator) {
    if (/* ваше дополнительное условие */) {
        $validator->errors()->add('field_name', 'Сообщение об ошибке');
    }
});
```
```
$validator = Validator::make($request->all(), $this->rules());

$validator->after(function ($validator) {
    if (/* ваше дополнительное условие */) {
        $validator->errors()->add('field_name', 'Сообщение об ошибке');
    }
});

if ($validator->fails()) {
    // Ваши действия в случае ошибок
}
```