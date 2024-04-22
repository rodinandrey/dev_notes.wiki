```
        Schema::table('item_processings', function (Blueprint $table) {
            $table->foreignIdFor(Barcode::class, 'barcode_id')->constrained()->restrictOnDelete();
            $table->morphs('cause');
        });
```
Так как тип enum не поддерживает динамическое изменение значений, в методе можно указать array_column(StatusEnum::cases(), 'value'), который вернет массив значений перечисления. Это позволит автоматически добавлять новые значения в столбец status при добавлении новых значений в перечисление StatusEnum.

```
$table->enum('status', StatusEnum::cases()->enumValues())->nullable();
```