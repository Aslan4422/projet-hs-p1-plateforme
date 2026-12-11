# Dossier d'Architecture Technique — P1 Plateforme

## 1. Infrastructure Proxmox & Virtualisation
* **Hyperviseur :** Proxmox VE (fourni par l'établissement).
* **Système d'exploitation :** Debian 12 (Cloud-Init / Template standardisé pour un clonage rapide).
* **Automatisation :** Déploiement et configuration 100 % automatisés via **Ansible** depuis un nœud de contrôle.

## 2. Dimensionnement des Machines Virtuelles (VMs)
* **VM de secours (Livrable fin R1) :**
  * `vm-p1-secours` : 2 vCPU, 4 Go RAM, 30 Go Disque — Héberge Docker Engine + Docker Compose pour permettre à P4 et P5 de déployer dès R1 sans attendre le cluster complet.
* **Cluster K3s (Livrable J2 / fin R2 — 3 nœuds) :**
  * `vm-p1-master-01` : 2 vCPU, 4 Go RAM, 40 Go Disque (Control-plane K3s, Reverse Proxy Traefik, Registre d'images privé).
  * `vm-p1-worker-01` : 2 vCPU, 4 Go RAM, 40 Go Disque (Nœud applicatif P4 / P5).
  * `vm-p1-worker-02` : 2 vCPU, 4 Go RAM, 40 Go Disque (Nœud applicatif P4 / P5).

## 3. Choix logiciels et services
* **Orchestrateur :** **K3s** (distribution Kubernetes légère adaptée aux ressources Proxmox et simple à automatiser avec Ansible).
* **Exposition HTTPS :** **Traefik** (Ingress Controller natif K3s) avec certificats TLS pour exposer les services en HTTPS sur le domaine interne `.hs.local`.
* **Stockage persistant :** Gestion des volumes persistants (Persistent Volumes / PVC) sur le cluster pour assurer la persistance des bases de données (P4) et de l'annuaire/configuration Keycloak (P5).
* **Registre d'images :** **Registry Docker privé (`registry:2`)** interne pour stocker les images des versions sécurisée et vulnérable de l'équipe P4.
* **Durcissement (Hardening) :** Playbook Ansible appliquant le **référentiel CIS Benchmark** (SSH par clé uniquement, désactivation root, pare-feu UFW, Fail2ban, mises à jour automatiques).

## 4. Interfaces et engagements inter-équipes
* **P4 — Portail HS :**
  * *Attendu :* Images Docker (version sécurisée et version failles), ports exposés, variables d'environnement et besoins BDD (début R2).
  * *Fourni :* Accès au registre d'images privé + hébergement sur le cluster et exposition HTTPS sur **`https://portail.hs.local`** (fin R2).
* **P5 — Identité et accès :**
  * *Attendu :* Image Docker, configuration Keycloak + annuaire, ports, variables d'environnement et besoins en stockage persistant (début R2).
  * *Fourni :* Hébergement sur le cluster avec stockage persistant et exposition HTTPS sur **`https://auth.hs.local`** (fin R2), plus intégration SSO pour l'administration de la plateforme.
* **P2 — SOC :**
  * *Attendu :* Liste des agents/collecteurs à installer sur les nœuds, ports et destinations syslog (R1).
  * *Fourni :* Déploiement des agents, remontée des logs système et cluster vers le SIEM et accès en lecture à la supervision (R2).
* **P3 — Audit :**
  * *Attendu :* Document écrit définissant le périmètre d'audit précis (IP cibles, ports, référentiel CIS) signé dès J1.
  * *Fourni :* Compte d'audit en lecture seule sur le cluster, accès sur le périmètre signé et application des correctifs post-audit (R3).
 
  

## 5. Schéma d'architecture

```mermaid
flowchart TB
    subgraph Proxmox["Hyperviseur Proxmox VE — Plateforme P1 (Debian 12 / Ansible)"]
        direction TB
        Secours["vm-p1-secours (Livrable fin R1)<br/>Docker Engine + Docker Compose"]
        
        subgraph K3s["Cluster K3s Durci (Livrable J2 — 3 nœuds)"]
            Master["vm-p1-master-01<br/>Control-plane K3s + Traefik (HTTPS) + Registry"]
            W1["vm-p1-worker-01<br/>Pods P4 & P5 + Stockage persistant"]
            W2["vm-p1-worker-02<br/>Pods P4 & P5 (Haute disponibilité)"]
            Master --- W1
            Master --- W2
        end
    end

    Users(["Utilisateurs / Clients"]) -->|"HTTPS 443 : portail.hs.local & auth.hs.local"| Master
    P4(["Équipe P4 — Portail HS"]) -->|"Push images Docker"| Master
    P5(["Équipe P5 — Identité"]) <-->|"Keycloak + SSO / MFA admin"| K3s
    K3s -->|"Flux Syslog / Agents & Métriques"| P2(["Équipe P2 — SOC"])
    P3(["Équipe P3 — Audit"]) -.->|"Tests CIS Benchmark & Compte audit (R3)"| K3s
```
