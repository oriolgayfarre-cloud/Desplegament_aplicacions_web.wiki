* **Pujar les carpetes al seu lloc:** Amb FileZilla, pugem el contingut de `frontend` dins de `/opt/nginx-server/html` i la carpeta `backend` dins de `/opt/nginx-server/backend` (configurant `.env` per connectar amb MySQL).
* **Crear el contenidor del backend:** `sudo nano /opt/nginx-server/docker-compose.yml`, afegim el servei de PHP (`php:8.2-apache`) muntant la carpeta `./backend` perquè s'executi el codi.
* **Inicialitzar-lo i afegir-lo a la xarxa:** `sudo docker compose up -d` i `sudo docker network connect xarxa_oriol php-backend`, arrenquem el contenidor i el connectem a la xarxa privada amb MySQL.
* **Importar la BD i crear l'usuari manualment:** Entrem a phpMyAdmin, importem el fitxer `init.sql`, anem a la taula `usuarios` -> *Insertar* i creem manualment l'usuari `Oriol` amb la seva contrasenya per fer login.

**Resultat**

<img width="605" height="720" alt="Captura de pantalla 2026-11-16 163148" src="https://github.com/user-attachments/assets/b305fc4c-24e7-49ce-94fe-765d7ec7bf54" />