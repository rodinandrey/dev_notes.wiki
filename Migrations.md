```
        Schema::table('item_processings', function (Blueprint $table) {
            $table->foreignIdFor(Barcode::class, 'barcode_id')->constrained()->restrictOnDelete();
            $table->morphs('cause');
        });
```