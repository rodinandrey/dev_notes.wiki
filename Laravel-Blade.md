```                
<div @class([
    'avatar float-end',
    'bg-secondary' => !$item->new_photos,
    'bg-success' => $item->new_photos,
])>
```