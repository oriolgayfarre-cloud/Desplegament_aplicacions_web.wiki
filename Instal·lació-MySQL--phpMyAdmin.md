
* **Crear xarxa privada:**  **`sudo docker network create xarxa_oriol`** 
* **Accedim al fitxer docker-compose.yml:**  **`cd /opt/nginx-server`** i  **`sudo nano docker-compose.yml`**

* **Arrancar els contenidors:**  **`sudo docker compose up -d`**

* **Conectars els contenedors a la xarxa:**  **`sudo docker network connect xarxa_oriol nginx-web`** **`sudo docker network connect xarxa_oriol mysql-container`**  **`sudo docker network connect xarxa_oriol phpmyadmin`**