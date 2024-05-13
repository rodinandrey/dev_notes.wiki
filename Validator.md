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

для FormRequest
```
    public function withValidator($validator)
    {
        $validator->after(function ($validator) {
            if (\auth('doctor')->user()->account->amount < Course::calcOrderPrice($validator->safe()->price)) {
                $validator->errors()->add(
                    'price',
                    'Недостаточно средств на балансе'
                );
            }
        });
    }
```