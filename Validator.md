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
дополнительные правила валидации Livewire
```
        $this->addRulesFromOutside([
            'imageFile' => [
                function (string $attribute, mixed $value, Closure $fail) {
                    if (!$this->imagePreview) {
                        $fail('Не загружена обложка курса');
                    }
                }
            ],
            'price' => [
                function (string $attribute, mixed $value, Closure $fail) {
                    if ($this->user->account->amount < Course::calcOrderPrice($value)) {
                        $fail('Недостаточно средств на балансе');
                    }
                }
            ]
        ]);
```