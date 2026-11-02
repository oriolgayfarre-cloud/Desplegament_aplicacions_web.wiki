* **Crear xarxa privada:**  **`sudo docker network create xarxa_oriol`**, la xarxa privada es crea per seguretat i perquè els contenidors es puguin comunicar entre ells mitjançant el nom sense dependre de les IP
* **Accedim al fitxer docker-compose.yml:**  **`cd /opt/nginx-server`** i  **`sudo nano docker-compose.yml`** i el modifiquem per afegir el MySQL i phpMyAdmin, així el servidor sabrà a quins serveis s'haurà de descarregar d'Internet
<img width="377" height="565" alt="image" src="https://github.com/user-attachments/assets/a192aa64-207c-4974-9c38-10df9b8d35f4" />


* **Arrencar els contenidors:**  **`sudo docker compose up -d`**, iniciem els serveis

* **Connectar els contenidors a la xarxa:** connectem tots els serveis a la xarxa
  * `sudo docker network connect xarxa_oriol nginx-web`
  * `sudo docker network connect xarxa_oriol mysql-container`
  * `sudo docker network connect xarxa_oriol phpmyadmin`


* **Verificar l'estat de les connexions:** **`sudo docker network inspect xarxa_oriol`**, aquesta comanda ens mostra per pantalla tots els contenidors que tenim connectats i quina IP interna tenen.
<img width="1762" height="715" alt="image" src="https://github.com/user-attachments/assets/114f1684-5a01-491a-bc55-385832ce7cb3" />
