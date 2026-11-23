* **Pujar les carpetes al seu lloc:** Amb FileZilla, pugem el contingut de `frontend` dins de `/opt/nginx-server/html` i la carpeta `backend` sencera dins de `/opt/nginx-server/backend` (ajustant abans el `.env` amb el host `mysql-container` i `app.js` apuntant al port `8081`).
* **Crear el contenidor del backend:** `sudo nano /opt/nginx-server/docker-compose.yml`, afegim el servei `backend` amb la imatge `php:8.2-apache`, muntant `./backend:/var/www/html` al port `8081:80` i instal·lant els connectors de MySQL.
* **Inicialitzar-lo i afegir-lo a la xarxa:** `sudo docker compose up -d` i `sudo docker network connect xarxa_oriol php-backend`, arrenquem el contenidor de PHP i el connectem a la xarxa privada perquè es comuniqui amb MySQL.
* **Importar la BD i crear l'usuari manualment:** Entrem a phpMyAdmin (`http://192.168.180.133:8080`), importem el fitxer `init.sql` des de la pestanya *Importar*, anem a la taula `usuarios` -> *Insertar* i creem manualment l'usuari `Oriol` amb la seva contrasenya per fer login.

**Resultat**

<img width="605" height="720" alt="Captura de pantalla 2026-11-16 163148" src="https://github.com/user-attachments/assets/b305fc4c-24e7-49ce-94fe-765d7ec7bf54" />