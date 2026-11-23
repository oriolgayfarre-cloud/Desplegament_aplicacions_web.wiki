En aquesta tasca tindreu que aixecar el frontend i backend del codi de prova que se us adjunta, fent servir tots els contenidors vists amb anterioritat. Creeu un usuari amb el vostre nom dins de la taula usuarios i inicieu-hi sessió. Us demano la captura de pantalla del missatge de benvinguda un cop us feu logejat.

* **Configurar la connexió del backend i el frontend:** Editem `backend/.env` perquè el host (`mysql-container`), l'usuari (`root`), la contrasenya (`root`) i el nom de la base de dades coincideixin amb el nostre contenidor de MySQL i `init.sql`, i revisem `frontend/js/app.js` perquè apunti al port `8081` del servidor (`http://192.168.180.133:8081`).
* **Pujar els fitxers amb FileZilla:** Ens connectem per SFTP (`port 22`) a `/opt/nginx-server`, pugem el contingut de `frontend/` dins de `/opt/nginx-server/html` i la carpeta `backend/` sencera dins de `/opt/nginx-server/backend`.
* **Afegir el contenidor de PHP al Docker Compose:** `cd /opt/nginx-server` i `sudo nano docker-compose.yml`, afegim el servei `backend` amb la imatge `php:8.2-apache`, muntant `./backend:/var/www/html` al port `"8081:80"` i instal·lant els connectors de MySQL (`mysqli pdo pdo_mysql`).
* **Aixecar el contenidor i connectar-lo a la xarxa:** `sudo docker compose up -d` i `sudo docker network connect xarxa_oriol php-backend`, arrenquem el servei de PHP i l'endollem a la nostra xarxa privada perquè es comuniqui amb `mysql-container`.
* **Importar la base de dades i crear l'usuari Oriol:** Entrem a phpMyAdmin (`http://192.168.180.133:8080`), importem el fitxer `init.sql` des de la pestanya *Importar*, anem a la taula `usuarios` -> *Insertar* i creem manualment el nostre usuari `Oriol` amb la seva contrasenya.
* **Iniciar sessió a la web:** Entrem a `http://192.168.180.133`, fem login amb l'usuari `Oriol` i comprovem el missatge de benvinguda.

**Resultat**
<img width="605" height="720" alt="Captura de pantalla benvinguda Oriol" src="AQUÍ_ENGANCHA_LA_TEVA_IMATGE_A_GITHUB" />
