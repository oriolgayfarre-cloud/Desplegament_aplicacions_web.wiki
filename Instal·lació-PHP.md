* **Arreglar error /env:** **`nano backend/.env`**, el fitxer `.env` del backend té un nom de base de dades incorrecte (`my_database` en lloc d'`app_db`), i també cal canviar el nom de l'usuari  i la contrasenya perquè coincideixin amb `init.sql`.
* **Importar la base de dades:** `sudo docker exec -i mysql-container mysql -u root -proot < init.sql`, carreguem l'estructura de la base de dades i la taula `usuarios` dins del contenidor MySQL.
* **Crear el Dockerfile del backend:** `nano backend/Dockerfile`, escrivim `FROM php:8.2-fpm`(versió php) i `RUN docker-php-ext-install pdo pdo_mysql` per fabricar una imatge de PHP que inclogui el "el pont" necessari per poder-se comunicar amb MySQL.
* **Construir i aixecar el contenidor PHP:** `sudo docker build -t php-backend-app ./backend` i `sudo docker run -d --name php-backend --restart unless-stopped --network xarxa_oriol --env-file ./backend/.env php-backend-app`, fem la imatge amb el `Dockerfile` i engeguem el contenidor dins de `xarxa_oriol` perquè es vegi amb MySQL i Nginx.
* **Posar la carpeta backend dins del contenidor PHP:** `sudo docker exec php-backend mkdir -p /var/www/html/api`, `sudo docker cp ./backend/. php-backend:/var/www/html/api/` i `sudo docker exec php-backend chmod -R 755 /var/www/html/api`, creem la carpeta `/api` dins del contenidor, hi copiem els fitxers `.php` del backend i hi donem permisos de lectura perquè el motor els pugui executar.
* **Crear l'usuari Oriol amb contrasenya:** `HASH=$(sudo docker exec php-backend php -r "echo password_hash('1234', PASSWORD_DEFAULT);")` i `sudo docker exec -i mysql-container mysql -u root -proot -e "INSERT INTO app_db.usuarios (usuario, email, password_hash) VALUES ('Oriol', 'oriol@example.com', '$HASH');"`, encriptem la contrasenya i afegim el usuari a la taula `usuarios` dins de MySQL
* **Posar el frontend a Nginx:** `sudo docker cp ./frontend/. nginx-web:/usr/share/nginx/html/` i `sudo docker exec nginx-web chmod -R 755 /usr/share/nginx/html`, copiem l'HTML, el CSS i el JS dins del contenidor `nginx-web` i li donem permisos de lectura perquè sino la web sortirà sense res(en blanc).

* **Configurar Nginx perquè parli amb PHP:** `nano default.conf`, creem el fitxer de configuració perquè Nginx ensenyi la pàgina web però desviï les peticions `/api/*.php`.

* **Aplicar la configuració i recarregar Nginx:** `sudo docker cp default.conf nginx-web:/etc/nginx/conf.d/default.conf`, `sudo docker network connect xarxa_oriol nginx-web` i `sudo docker exec nginx-web nginx -s reload`, posem la nova configuració dins de `nginx-web`, el fiquem a la mateixa xarxa privada que el PHP perquè es vegin i el reiniciem perquè llegeixi el fitxer nou.


**Resultat**
<img width="605" height="720" alt="Captura de pantalla 2026-11-16 163148" src="https://github.com/user-attachments/assets/b305fc4c-24e7-49ce-94fe-765d7ec7bf54" />




