* **Arreglar error /env:** **`nano backend/.env`**, el fitxer `.env` del backend té un nom de base de dades incorrecte (`my_database` en lloc d'`app_db`), i també cal canviar el nom de l'usuari  i la contrasenya perquè coincideixin amb `init.sql`.
* **Importar la base de dades:** `sudo docker exec -i mysql-container mysql -u root -proot < init.sql`, carreguem l'estructura de la base de dades i la taula `usuarios` dins del contenidor MySQL.
* **Crear el Dockerfile del backend:** `nano backend/Dockerfile`, escrivim `FROM php:8.2-fpm`(versió php) i `RUN docker-php-ext-install pdo pdo_mysql` per fabricar una imatge de PHP que inclogui el "el pont" necessari per poder-se comunicar amb MySQL.
* ****


