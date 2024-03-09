передаем event с компонентом

из blade:
```
<a
    href="#"
    title="Просмотр заказа"
    wire:click.prevent="$dispatch('showModal',  {{collect([
                    'data' => [
                        'alias' => 'production.order-form',
                        'params' => ['item' =>  $item, 'order' =>  $order]
                    ]])->toJson()}})"
>
    Просмотр
</a>
```
из компонента:
```
$this->dispatch('showModal', data: [
    'alias' => 'order-form',
    'params' => [
        'item' =>  $item_id
    ]
]);
```
Отлавливаем событие загрузки компонента
```
Livewire.hook('commit', ({ component, commit, respond, succeed, fail }) => {
    succeed(({ snapshot, effect }) => {
        queueMicrotask(() => {
            initCustomSelectCheckbox()
        })
    })
})
```