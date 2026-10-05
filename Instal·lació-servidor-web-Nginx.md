

* **Crea la carpeta principal** Crea la carpeta principal on es guardarà el nostre projecte i tots els seus arxius de configuració **`mkdir -p /opt/nginx-server`** . El paràmetre `-p` permet crear carpetes de forma recursiva (poder crear diverses carpetes que estan una dins de l'altra de manera senzilla i ràpida).

* Ja crada la carpeta, ara canviarem la nostra ubicació del directori indicat a la comanda amb **`cd /opt/nginx-server`**. 

* Ara que ja hi som dins farem ús de **`mkdir -p html`** , amb aquesta comanda crearem el directori html que es on guardarem tots els nostres **HTML, Javascripts i CSS**. 

* Aquí es on crearem el arxiu **docker-compose.yml** amb la comanda **`sudo nano docker-compose.yml`** i ho configurarem igual que aquesta imatge

<img width="351" height="219" alt="image" src="https://github.com/user-attachments/assets/cf70962f-ea69-4b41-b03c-4f1436965968" />


* Quan ja ho tinguem tot configurat i guardat, farem us de  **`docker compose up -d`**, això farà que es cridin i inicin tots els contenidors, lo que vol dir que el **servidor posa en marxa els seus serveis**.

*Per acabar ja amb tot el proccés, donarem permisos a la carpeta html amb **`sudo chown -R oriol:oriol html `**




