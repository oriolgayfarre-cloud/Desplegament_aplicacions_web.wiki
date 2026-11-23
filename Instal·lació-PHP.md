
* **Arreglar error /env:** `nano backend/.env`, editem el fitxer perquè el host (`DB_HOST=db`), la base de dades (`app_db`), l'usuari (`app_user`) i la contrasenya (`cambia_esta_password_app`) coincideixin amb `init.sql`.
* **Crear el Dockerfile del backend:** `nano backend/Dockerfile`, escrivim `FROM php:8.2-fpm` i `RUN docker-php-ext-install pdo pdo_mysql` per preparar la imatge de PHP amb el connector de MySQL.
* **Crear la configuració de Nginx:** `nano default.conf`, redactem la configuració perquè Nginx ensenyi el frontend i redirigeixi les peticions `/api/*.php` al servei `php:9000`.
* **Crear el fitxer Docker Compose:** `nano docker-compose.yml`, definim els tres serveis (`db`, `php` i `web`) en un sol fitxer perquè Docker Compose creï automàticament la xarxa privada, munti les carpetes (`frontend`, `backend`, `init.sql`) i els connecti entre ells sense haver de fer `docker run` ni `docker cp` a mà.
* **Aixecar tota la infraestructura d'un sol cop:** `sudo docker compose up -d --build`, construeix la imatge de PHP, importa la base de dades i engega els tres contenidors en segon pla ja connectats.
* **Crear l'usuari Oriol amb contrasenya encriptada:** `HASH=$(sudo docker exec php-app php -r "echo password_hash('1234', PASSWORD_DEFAULT);")` i `sudo docker exec -i mysql-app mysql -u root -proot -e "INSERT INTO app_db.usuarios (usuario, email, password_hash) VALUES ('Oriol', 'oriol@example.com', '$HASH');"`, encriptem la contrasenya i guardem l'usuari a la base de dades.

**Resultat**
<img width="605" height="720" alt="Captura de pantalla 2026-11-16 163148" src="https://github.com" />

<img width="605" height="720" alt="Captura de pantalla 2026-11-16 163148" src="https://github.com/user-attachments/assets/b305fc4c-24e7-49ce-94fe-765d7ec7bf54" />