
* **Crear xarxa privada:**  **`sudo docker network create xarxa_oriol`**,  la xarxa privada es crea per seguretat i perque els contenidors es puguin comunicar entre ells mitjansant el nom sense dependre de les IP
* **Accedim al fitxer docker-compose.yml:**  **`cd /opt/nginx-server`** i  **`sudo nano docker-compose.yml`** i el modifiquem per afegir el MySQL i phpMyadmin, així el servidor sabr+a quins serveis shaura de descarregar d'internet
<img width="377" height="565" alt="image" src="https://github.com/user-attachments/assets/a192aa64-207c-4974-9c38-10df9b8d35f4" />


* **Arrancar els contenidors:**  **`sudo docker compose up -d`**, iniciem els serveis

* **Conectar els contenidors a la xarxa:** conectem tots els serveix a la xarxa
  * `sudo docker network connect xarxa_oriol nginx-web`
  * `sudo docker network connect xarxa_oriol mysql-container`
  * `sudo docker network connect xarxa_oriol phpmyadmin`


* **Verificar l'estat de les connexions:** **`sudo docker network inspect xarxa_oriol`**, aquesta comanda ens mostra per pantalla tots els contenidors que tenim conectats i quina Ip interna tenen