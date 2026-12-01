# Enterprise Port Hardening & Vulnerability Audit Lab

Laboratorio pratico di **Cybersecurity (Red & Blue Team)** basato su **Docker Compose**.  
L'obiettivo del progetto è simulare un audit di sicurezza su un web server interno aziendale utilizzando **Kali Linux** e **Nmap**, individuare i rischi di esposizione e applicare le relative contromisure di **Hardening** in ottica enterprise.

---

## Architettura del Lab

Il laboratorio orchestra due container su una rete Docker dedicata (`enterprise-net` - `172.29.0.0/24`):

| Ruolo | Container | Immagine | Indirizzo IP | Scopo |
| :--- | :--- | :--- | :--- | :--- |
| **Auditor / Attacker** | `lab-kali` | `kalilinux/kali-rolling` | `172.29.0.10` | Ricognizione e scansione porte con Nmap |
| **Target Server** | `lab-server` | `nginx:alpine` | `172.29.0.20` | Web server aziendale simulato |

---

## Fase 1: Scenario Iniziale e Audit (Red Team)

Nella configurazione iniziale, il server web presenta due criticità tipiche degli ambienti non messi in sicurezza:
1. **Esposizione esterna non necessaria:** La porta `8080` è mappata direttamente sull'host (`ports: - "8080:80"`), rendendo il servizio raggiungibile dall'esterno.
2. **Information Disclosure (Banner Grabbing):** Nginx espone di default il proprio numero di versione esatto negli header HTTP (`Server: nginx/1.31.10`).

### Comando di ricognizione eseguito
```bash
nmap -sV -sC -p- 172.29.0.20
```

### Prova visiva (Pre-Remediation)
![Scansione Nmap Pre-Remediation](images/nmap_prima.png)

**Rischio Enterprise:** Conoscere la versione esatta del software consente a un attaccante di ricercare exploit mirati (CVE) specifici per quella release.

---

## Fase 2: Remediation & Hardening (Blue Team)

Per mitigare i rischi individuati sono state applicate due contromisure:

1. **Disabilitazione del Banner di versione (`nginx_hardened.conf`):**  
   Aggiunta della direttiva `server_tokens off;` per nascondere il numero di versione di Nginx nelle risposte HTTP e nelle pagine di errore.
2. **Segmentazione di rete (`docker-compose.yml`):**  
   Rimozione della direttiva `ports: - "8080:80"` per chiudere l'esposizione diretta verso l'host esterno, limitando l'accesso alla sola rete interna segmentata.

---

## Fase 3: Verifica Post-Remediation

Dopo aver applicato le modifiche con `docker compose up -d`, la scansione di verifica conferma la riduzione della superficie d'attacco:

```bash
nmap -sV -sC -p 80 172.29.0.20
```

### Prova visiva (Post-Remediation)
![Scansione Nmap Post-Remediation](images/nmap_dopo.png)

---

## Avvio rapido del Lab

```bash
# 1. Clona il repository
git clone https://github.com
cd Enterprise-Port-Hardening-Lab

# 2. Avvia i container
docker compose up -d

# 3. Installa Nmap su Kali ed esegui la scansione
docker exec -it lab-kali bash -c "apt update && apt install -y nmap"
docker exec -it lab-kali nmap -sV -sC -p 80 172.29.0.20
```

---

## Key Skills Demonstrated
* **Vulnerability Assessment & Recon:** Scansione porte e rilevamento servizi/versioni tramite Nmap.
* **Web Server Hardening:** Mitigazione di *Information Disclosure* (Banner Grabbing) su Nginx (`server_tokens off`).
* **Network Segmentation:** Isolamento dei container tramite bridge network dedicata e riduzione della superficie d'attacco esterna.
* **Container Orchestration & IaC:** Gestione dichiarativa dell'infrastruttura e delle configurazioni sicure tramite Docker Compose.
