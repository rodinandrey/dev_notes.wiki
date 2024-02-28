Запуск контейнеров проекта
```
docker-compose up -d
```
Остановка контейнеров проекта
```
docker-compose down
```
Смотрим все активные контейнеры
```
docker ps
```

Запуск команд php artisan из консоли контейнера
```
docker-compose exec php php artisan ...
```
Идем в консоль контейнера
```
docker exec -it php /bin/bash
```
Просмотр логов контейнера 
```
docker logs <container_id>
```
Проблема с доступами Laraver к папке storage
```
docker exec -it --user=root php chown -R www-data:www-data /var/www/storage/
```
Логи контейнера
```
docker logs --since=1h mysql
```
Vite
package.json
```
"scripts": {
    "dev": "vite --host 0.0.0.0",
    "build": "vite build"
}
```
Запуск из консоли контейнера
```
docker-compose run --rm --service-ports npm run dev
docker-compose run --rm --service-ports npm run watch
```