## Especificacions maquina virtual

| Especificacions | maquina virtual |
| :--- | :--- |
| **Procesadors** | 2 |
| **RAM** | 4 |
| **Capacitat** | 25Gb |

Per poder dur a terme la instal·lació correctament, és molt important activar el servei **SSH** durant l'instalació. En cas contrari, a conseqüència, s'haurà d'instal·lar manualment més tard mitjançant comandes.

Ja quan hagi finalitzat l'instalacio d'Ubuntu server, haurem d'executar aquestos 2 scripts:

**·curl -fsSL https://get.docker.com -o get-docker.sh**
<br>
**·sudo sh ./get-docker.sh --dry-run**
