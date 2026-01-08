# Atelier Sécurité des Endpoints et Supervision SIEM

## Étude de cas multi-OS (Linux & Windows) avec Wazuh

---

## Table des matières

1. [Introduction](#introduction)
2. [Architecture du laboratoire](#architecture-du-laboratoire)
3. [Mise en place de l'infrastructure AWS](#mise-en-place-de-linfrastructure-aws)
4. [Installation et configuration de Wazuh](#installation-et-configuration-de-wazuh)
5. [Déploiement des agents](#déploiement-des-agents)
6. [Scénarios de démonstration](#scénarios-de-démonstration)
7. [Analyse des résultats](#analyse-des-résultats)
8. [Conclusion](#conclusion)

---

## Introduction

Ce projet présente la mise en œuvre d'une plateforme complète de supervision et de protection de la sécurité basée sur **Wazuh**, combinant les approches **SIEM (Security Information and Event Management)** et **EDR (Endpoint Detection and Response)**, déployée sur **AWS Learner Lab**.

L'objectif est de démontrer comment les solutions SIEM et EDR sont utilisées conjointement pour détecter, analyser et répondre aux menaces dans un environnement Cloud réel, en couvrant trois axes majeurs de la cybersécurité :

- **Endpoint Security et Hardening**
- **Identity and Access Management (IAM)**
- **Security Monitoring et Threat Detection**

---

## Architecture du laboratoire

### Composants de l'infrastructure

L'architecture mise en place comprend trois instances EC2 au sein d'un VPC AWS :

- **EC2-1 (Wazuh-Server)** : Serveur Ubuntu hébergeant Wazuh All-in-One (Manager + Indexer + Dashboard)
- **EC2-2 (Linux-Client)** : Client Ubuntu avec agent Wazuh
- **EC2-3 (Windows-Client)** : Client Windows Server avec agent Wazuh

### Flux de communication

- **Agents → Wazuh Server** : Port 1514/TCP
- **Enrôlement des agents** : Port 1515/TCP
- **Accès Dashboard Web** : Port 443/TCP (HTTPS)

---

## Mise en place de l'infrastructure AWS

### Création des Security Groups

La première étape consiste à créer des Security Groups pour contrôler le trafic réseau entre les instances.

#### Security Group pour Wazuh Server

![Configuration du Security Group Wazuh](docs/01-Create%20Security%20Group%20for%20WAZUH.png)

**Règles Inbound configurées :**
- Port 22/TCP depuis l'IP de l'administrateur (SSH)
- Port 443/TCP depuis l'IP de l'administrateur (Dashboard)
- Port 1514/TCP depuis le Security Group des clients (communication agents)
- Port 1515/TCP depuis le Security Group des clients (enrôlement)

#### Security Group pour les clients

![Configuration du Security Group Clients](docs/02-Create%20Security%20Group%20for%20Clients(Ubuntu%20and%20Windows).png)

**Règles Inbound configurées :**
- Port 22/TCP pour le client Linux (SSH)
- Port 3389/TCP pour le client Windows (RDP)

### Configuration des instances EC2

#### Instance Type sélectionné

![Type d'instance](docs/03-Instance%20Type.png)

Pour assurer des performances optimales, l'instance Wazuh Server utilise un type **t3.large** avec 30GB de stockage.

#### Wazuh Server

![Configuration Wazuh Server](docs/04-WAZUH%20server%20select%20os%20image%20and%20name.png)

**Spécifications :**
- OS : Ubuntu 22.04 LTS
- Type : t3.large
- Stockage : 30GB

![Interface AWS EC2](docs/05-Interface%20AWS%20-%20EC2.png)

#### Création des clés d'accès

![Création des paires de clés](docs/06-Create%20pair%20keys.png)

Des paires de clés SSH ont été créées pour sécuriser l'accès aux instances.

#### Attribution du Security Group

![Attribution Security Group](docs/07-Attribute%20the%20Security%20Group%20to%20Wazuh%20Server.png)

![Configuration stockage](docs/08-Storage%20Configuration%20for%20Wazuh%20server%2030Gb.png)

#### Connexion au serveur Wazuh

![Connexion SSH Wazuh](docs/09-Connecting%20to%20wazuh%20server%20with%20ssh.png)

#### Client Linux

![Configuration Linux Client](docs/10-Configure%20Linux%20Client%20Instance%20with%20ubuntu.png)

![Type et clés Linux Client](docs/11-Configure%20instance%20type%20and%20key%20pair%20for%20Linux%20Client.png)

![Paramètres réseau Linux](docs/12-Configure%20Network%20Settings%20for%20Linux%20Client.png)

![Connexion Linux Client](docs/13-Connecting%20to%20LINUX%20Client.png)

**Spécifications :**
- OS : Ubuntu 22.04 LTS
- Type : t2.micro
- Stockage : 8GB (par défaut)

#### Client Windows

![Configuration Windows Client](docs/14-Configure%20Windows%20Client%20Instance.png)

![Type et clés Windows](docs/15-Confifure%20instance%20type%20and%20keys%20for%20Windows%20Client.png)

![Paramètres réseau Windows](docs/16-Configure%20Network%20Settings%20for%20Windows.png)

![Connexion Windows Client](docs/17-Connecting%20to%20Windows%20Client.png)

**Spécifications :**
- OS : Windows Server 2025
- Type : t2.medium
- Stockage : 30GB

---

## Installation et configuration de Wazuh

### Mise à jour du système

Sur le serveur Wazuh-Server, la première étape consiste à mettre à jour le système Ubuntu.

![Mise à jour du système](docs/18-Update%20%26%20Upgrade%20Wazuh%20Server.png)

```bash
sudo apt update && sudo apt -y upgrade
```

### Installation de Wazuh All-in-One

L'installation se fait via le script officiel fourni par Wazuh.

![Installation Wazuh](docs/19-Instalaltion%20of%20WAZUH.png)

```bash
curl -sO https://packages.wazuh.com/4.7/wazuh-install.sh
sudo bash wazuh-install.sh -a
```

Le script génère automatiquement les identifiants d'accès au dashboard (utilisateur admin et mot de passe).

### Vérification des services

Après l'installation, il est crucial de vérifier que tous les composants fonctionnent correctement.

#### Wazuh Manager

![Statut Wazuh Manager](docs/20-Check%20wazuh%20manager%20status.png)

```bash
sudo systemctl status wazuh-manager
```

#### Wazuh Indexer

![Statut Wazuh Indexer](docs/21-Check%20Wazuh%20Indexer%20Status.png)

```bash
sudo systemctl status wazuh-indexer
```

#### Wazuh Dashboard

![Statut Wazuh Dashboard](docs/22-Check%20Wazuh%20Dashboard%20Status.png)

```bash
sudo systemctl status wazuh-dashboard
```

### Accès au Dashboard

Une fois tous les services actifs, le dashboard Wazuh est accessible via HTTPS.

![Accès Dashboard 1](docs/23-Access%20Wazuh%20server%20Dashboard.png)

![Accès Dashboard 2](docs/24-Acrres%20Wazuh%20Dashboard.png)

---

## Déploiement des agents

### Déploiement de l'agent Linux

Le déploiement des agents se fait directement depuis l'interface Wazuh Dashboard.

![Déploiement nouvel agent](docs/24-Deploy%20New%20Agent.png)

![Déploiement Linux 1](docs/25-Deploy%20agent%20for%20linux1.png)

![Déploiement Linux 2](docs/26-Deploy%20agent%20for%20Linux2.png)

![Déploiement Linux 3](docs/27-Deploy%20agent%20for%20Linux3.png)

**Étapes de déploiement :**

1. Accéder à "Agents management → Deploy new agent"
2. Sélectionner le système d'exploitation (Linux/Ubuntu)
3. Configurer l'adresse IP du serveur Wazuh
4. Copier et exécuter les commandes générées sur le client

![Agent Linux actif](docs/28-Linux%20Agent%20Runned%20Successfully.png)

L'agent Linux est maintenant actif et communique avec le serveur Wazuh.

### Déploiement de l'agent Windows

Le processus est similaire pour le client Windows, mais s'effectue via PowerShell.

![Déploiement Windows 1](docs/29-Deploy%20Windows%20agent1.png)

![Déploiement Windows 2](docs/30-Deploy%20Windows%20agent2.png)

![Déploiement Windows 3](docs/31-Deploy%20Windows%20agent3.png)

**Étapes de déploiement :**

1. Accéder à "Agents management → Deploy new agent"
2. Sélectionner Windows comme système d'exploitation
3. Exécuter les commandes PowerShell en mode administrateur
4. Vérifier le service "Wazuh Agent" dans les services Windows

![Agent Windows actif](docs/32-Windows%20Agent%20runned%20successfully.png)

L'agent Windows est maintenant actif et envoie les événements de sécurité au serveur Wazuh.

---

## Scénarios de démonstration

### Scénario 1 : Attaque par force brute SSH (Linux)

Pour simuler une tentative d'intrusion, plusieurs connexions SSH ont été effectuées avec des identifiants invalides.

![Attaque brute force SSH](docs/33-Attack%20with%20brute%20force%20on%20SSH.png)

```bash
ssh fakeuser@IP_LINUX_CLIENT
# Répété 5-10 fois avec de mauvais mots de passe
```

#### Détection par Wazuh

![Détection brute force](docs/34-Wazuh%20Detect%20ssh%20brute%20force%20-%20Mittre%20ATT%26CK.png)

Wazuh a immédiatement détecté les tentatives d'authentification échouées et les a classées selon le framework MITRE ATT&CK. Les alertes générées montrent :

- Le nombre de tentatives échouées
- L'adresse IP source
- La classification selon MITRE ATT&CK (Credential Access)

### Scénario 2 : Élévation de privilèges (Linux)

Ce scénario simule une élévation de privilèges non autorisée.

![Test escalade de privilèges](docs/35-Testing%20escalate%20privilege.png)

```bash
sudo su
```

#### Détection par Wazuh

![Détection mouvement latéral](docs/36-Wazuh%20detect%20Lateral%20Movement.png)

Wazuh a détecté l'utilisation de la commande sudo et l'a classée comme un mouvement latéral potentiel, permettant aux analystes SOC de surveiller les changements de privilèges.

### Scénario 3 : Modification de fichier sensible (Linux)

Modification du fichier système critique /etc/passwd pour tester le File Integrity Monitoring.

![Test modification fichier](docs/37-Test%20edit%20sensitive%20file.png)

```bash
echo "test" | sudo tee -a /etc/passwd
```

#### Détection par Wazuh

![Détection accès credentials](docs/38-Wazuh%20detect%20Credentials%20Access.png)

Wazuh a immédiatement alerté sur la modification d'un fichier sensible, classant cet événement comme une tentative d'accès aux credentials (MITRE ATT&CK).

### Scénario 4 : Tentatives de connexion échouées (Windows)

Simulation de tentatives de connexion RDP avec des mots de passe incorrects.

![Test mot de passe incorrect](docs/39-Test%20Entering%20wrong%20password.png)

#### Détection par Wazuh

![Détection attaque Windows](docs/40-Wazuh%20detect%20attack%20on%20my%20windows%20machine.png)

Les événements Windows Security (Event ID 4625 - Failed logon) ont été remontés et analysés par Wazuh, permettant la détection de tentatives d'intrusion.

### Scénario 5 : Création d'utilisateur avec privilèges administrateur (Windows)

Création d'un nouvel utilisateur local avec des privilèges administrateur.

![Création utilisateur admin](docs/41-Creating%20new%20user%20with%20administator%20privilege.png)

```powershell
net user labuser P@ssw0rd! /add
net localgroup administrators labuser /add
```

#### Détection par Wazuh

![Détection persistence](docs/42-Wazuh%20detect%20persistence%20and%20lateral%20movement.png)

Wazuh a détecté la création du compte et son ajout au groupe Administrateurs, classant ces actions comme :
- Persistence (maintien de l'accès)
- Lateral Movement (mouvement latéral)

Ces événements sont critiques pour détecter la création de backdoors administratifs.

---

## Analyse des résultats

### Synthèse des détections

L'ensemble des scénarios démontre l'efficacité de la plateforme Wazuh pour :

1. **Détecter les tentatives d'intrusion** : Les attaques par force brute SSH et RDP ont été immédiatement identifiées
2. **Surveiller les élévations de privilèges** : Tous les usages de sudo et les modifications de groupes ont été tracés
3. **Protéger l'intégrité des fichiers** : Les modifications de fichiers sensibles ont déclenché des alertes FIM
4. **Identifier les comportements suspects** : Les créations de comptes et modifications de privilèges ont été corrélées

### Mapping MITRE ATT&CK

Chaque alerte a été automatiquement mappée aux tactiques et techniques du framework MITRE ATT&CK :

- **Credential Access** : Tentatives de brute force, modifications de /etc/passwd
- **Privilege Escalation** : Utilisation de sudo, ajout d'utilisateurs aux administrateurs
- **Persistence** : Création de comptes utilisateurs privilégiés
- **Lateral Movement** : Mouvements entre comptes et élévations de privilèges

### Valeur opérationnelle pour un SOC

Cette implémentation démontre comment un SOC moderne peut :

- Centraliser les événements de sécurité multi-OS (Linux et Windows)
- Corréler les événements pour identifier des chaînes d'attaque
- Classer automatiquement les menaces selon des frameworks reconnus
- Réduire le temps de détection et de réponse aux incidents

---

## Conclusion

Ce projet a permis de mettre en place avec succès une plateforme SIEM/EDR complète basée sur Wazuh dans un environnement AWS. Les résultats obtenus démontrent :

### Points clés

1. **Architecture scalable** : L'infrastructure déployée sur AWS permet une extension facile vers d'autres systèmes
2. **Détection multi-couches** : Combinaison de SIEM (corrélation d'événements) et EDR (surveillance des endpoints)
3. **Visibilité complète** : Supervision simultanée des environnements Linux et Windows
4. **Alignement avec les standards** : Utilisation du framework MITRE ATT&CK pour la classification des menaces

### Compétences développées

- Configuration d'infrastructure Cloud sécurisée (VPC, Security Groups)
- Déploiement et administration d'une solution SIEM/EDR
- Analyse d'événements de sécurité et threat hunting
- Compréhension des tactiques, techniques et procédures (TTPs) des attaquants

### Perspectives d'amélioration

Pour aller plus loin, il serait pertinent de :

- Intégrer Sysmon pour une télémétrie Windows enrichie
- Configurer des règles de corrélation personnalisées
- Mettre en place des playbooks de réponse automatisée
- Implémenter la détection de menaces avancées (threat hunting)

---

**Réalisé dans le cadre de l'atelier Sécurité des Endpoints et Supervision SIEM**

**Technologies utilisées :** AWS EC2, Wazuh 4.7, Ubuntu 22.04, Windows Server 2025