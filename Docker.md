docker-compose up -d
docker-compose down
docker-compose exec php php artisan config:clear
docker ps
docker exec -it php /bin/bash

