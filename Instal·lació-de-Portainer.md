* **Crear el directori:** Crearem el directori amb **`mkdir -p /opt/portainer`** on guardarem el nostre arxiu yml de docker-compose
* **Accedir al directori:** Quan ja haguem creat el directori per accedir-hi haurem d'executar **` cd /opt/portainer`**
* **Configurar el docker-compose.yml:** Primer de tot, crearem l'arxiu amb l'ús de **`sudo nano docker-compose.yml`** i dins seu el configurarem amb aquests paràmetres
<img width="684" height="348" alt="image" src="https://github.com/user-attachments/assets/2fa3d1f0-65e2-463e-a62a-010b5b538376" />

* **Inicialitzar els serveis de docker:** Per tal d'iniciar i poder fer ús dels serveis de Docker farem un **`docker compose up -d`**, la **`-d`** fa que els contenidors s'executin en segon pla.
* **Token:** Per generar el nostre token utilitzarem la comanda **`docker logs portainer | grep setup_token`** que farà que se'ns mostri per pantalla el token i així poder iniciar sessió

* **Accedir des del navegador:** Per accedir a través del navegador substituirem l'URL actual per posar  **`https://192.168.1.50:9443`**, és a dir, introduir la **IP del nostre servidor** i el **port de Portainer**

* **Iniciar sessió:**Amb l'user admin, la contrasenya que nosaltres vulguem i el **token** generat 
anteriorment, podrem iniciar sessió a Portainer
<img width="891" height="420" alt="image" src="https://github.com/user-attachments/assets/f2560610-960a-4d7f-81fc-33b72141875b" />
