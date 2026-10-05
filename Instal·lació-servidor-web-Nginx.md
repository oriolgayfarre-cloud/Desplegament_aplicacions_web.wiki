* **Crea la carpeta principal** Crea la carpeta principal on es guardarà el nostre projecte i tots els seus arxius de configuració **`mkdir -p /opt/nginx-server`** . El paràmetre `-p` permet crear carpetes de forma recursiva (poder crear diverses carpetes que estan una dins de l'altra de manera senzilla i ràpida).

* Ja creada la carpeta, ara canviarem la nostra ubicació del directori indicat a la comanda amb **`cd /opt/nginx-server`**. 

* Ara que ja hi som dins farem ús de **`mkdir -p html`** , amb aquesta comanda crearem el directori html que és on guardarem tots els nostres **HTML, JavaScripts i CSS**. 

* Aquí és on crearem l'arxiu **docker-compose.yml** amb la comanda **`sudo nano docker-compose.yml`** i ho configurarem igual que aquesta imatge

<img width="351" height="219" alt="image" src="https://github.com/user-attachments/assets/0acf06db-2c2b-4320-9b36-1d1cd7ac79b9" />


* Quan ja ho tinguem tot configurat i guardat, farem ús de  **`docker compose up -d`**, això farà que es cridin i s'inicin tots els contenidors, el que vol dir que el **servidor posa en marxa els seus serveis**.

* Per acabar ja amb tot el procés, donarem permisos a la carpeta html amb **`sudo chown -R oriol:oriol html `**
