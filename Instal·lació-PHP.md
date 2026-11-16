* **Arreglar error /env:** **`nano backend/.env`**, el fitxer `.env` del backend té un nom de base de dades incorrecte (`my_database` en lloc d'`app_db`), i també cal canviar el nom de l'usuari  i la contrasenya perquè coincideixin amb `init.sql`.
* **Importar la base de dades:** `sudo docker exec -i mysql-container mysql -u root -proot < init.sql`, carreguem l'estructura de la base de dades i la taula `usuarios` dins del contenidor MySQL.
* **Crear el Dockerfile del backend:** `nano backend/Dockerfile`, escrivim `FROM php:8.2-fpm`(versió php) i `RUN docker-php-ext-install pdo pdo_mysql` per fabricar una imatge de PHP que inclogui el "el pont" necessari per poder-se comunicar amb MySQL.
* **Construir i aixecar el contenidor PHP:** `sudo docker build -t php-backend-app ./backend` i `sudo docker run -d --name php-backend --restart unless-stopped --network xarxa_oriol --env-file ./backend/.env php-backend-app`, fem la imatge amb el `Dockerfile` i engeguem el contenidor dins de `xarxa_oriol` perquè es vegi amb MySQL i Nginx.
* **Posar la carpeta backend dins del contenidor PHP:** `sudo docker exec php-backend mkdir -p /var/www/html/api`, `sudo docker cp ./backend/. php-backend:/var/www/html/api/` i `sudo docker exec php-backend chmod -R 755 /var/www/html/api`, creem la carpeta `/api` dins del contenidor, hi copiem els fitxers `.php` del backend i hi donem permisos de lectura perquè el motor els pugui executar.



