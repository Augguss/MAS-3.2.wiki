# PV Meetings

### 22.01.2024

---

```
M. WULLIAMOZ - défini en tant que Product Owner 

Idées :
Ansible Deploy Infra Windows
- Deploy Infra Simple - AD DHCP DNS
- Ajout de Services plus tard
- Plusieurs Instances, 1 par élève
- 1 Proxmox pour la classe, 5 instances
- Déjà fait un truc similaire dans un des modules a M. Rotten pour des container proxmox Linux

Prévoir User Stroy Relativement Simples et indépendantes

1. Deploy Templates
2. Deploy Config IP
3. Deploy Services
4. Deploy Infra Personalisés

User Story 1 Exemple: 

Proxmox logé, création vm, proxmox ansibelisé aussi ?

Infra de Base :
AD - Core, user dedans test
Client - Avec Outils RDP

Proxmox physique possible 256 Gb

~ 4 Sprints, 1 sprint sur 2 semaines

---
To Do after Meeting
[x] Demander un nouvel IceScrum a M. Glassey
[x] Créer GitHub Repo for Wiki / Playbooks

```

---
### 29.01.2024

```
Parler avec M.Willamoz, PO de MAS3.2.
Méthodoligie d'approche pour les user story, refaire un sorte de schéma de flux pour les étapes.

Etapes :
- Schémas
- Proxmox VMWare
- Ansible Proxmox VM
- Créer WinServer 2022 avec IP fixe et AD,DHCP,DNS service pas configurés, utilisé pour le template
WIN.RM setup
- Deploy Client IP fixe
- Playbook Server v1.0 : WinServer 2022 avec IP fixe cloné depuis le template
- Playbook Client v1.0 : Windows 10 20H2 ou autre IP fixe cloné depuis le template

```

---
### 05.02.2024
```
Review Workflow
Modifié ^

Clone lié pour un déploiement plus rapide

Connecté avec RDP sur machine client avec RSAT, 
Windows Core : 1 AD, DHCP Service, 
Windows Client : Dans le domaine avec user + outils RSAT

User Story Config AD/DHCP a ajouter
1 playbook par service, testé 1 a 1 et fusionés a la fin
```

---

### 19.02.2024

```
Séparer en plusieurs cartes tout les "En tant que ..."
Déplacer dans "Description"

Tests d'acceptation niveau technicien
1 schééma logique / 1 physique
Pourquoi Schéma ? Voir IP, nom de machine, services, voir ports etc

Template IP fixe, modifié après dans le playbook
IP/Masque/GW - Fixe 1 seul test - Settings réseau fixe
Ping depuis Ansible

Clone machine template
après powershell pour config

Modification playbook role AD, dans le playbook template
Installé dans le template mais pas configuré
Configuré après dans le playbook avec powershell

Test WinSRV après clone
bon nom, ip, service ad, dhcp, installé : 2 user story 1 par service

US Clone

Modification du playbook pour AD/DHCP -> Dans le template 
Configuration du rôle playbook -> New US

```

---

### 26.02.2024

```
Ajouter cartes dans le backlog, entre 4 sprint
Wifi comme pour MAS to add

Sprint 1 : 
Install Proxmox

Sprint 2 : 
Install Ansible
Templates Serveur et Client

Réseau déploiement avec IP Fixe
A la fin du playbook on change l'IP fixe avec un nouvelle IP, meme pour Client

US pour Sprint 2 : 4,5,6,12,13

A la fin de semaine, bien d'avoir les template ok et un clonage qui ce ping avec les IP du HostOnly

```

---
### 04.03.2024

```
Démo de l'état du srv physique + validation cartes
Fin du sprint 2, début sprint 3

Discussion suite du projet ne nécessite pas winrm (Solution de déploiement par SSH / Powershell semble fonctionner)
Si fonctionne pas pour la suite, risque possible

```

---
### 11.03.2024

```
US ajoutés 
Réseau en plus pour les VM
Création de réseaux playbookisé

Trouver amélioration pour les pauses, ansible when
Gather Facts : no ?

Modifier addresse IP templates, 10.0.0.0/24
SRV-Template ansible_host=10.0.0.12
Cli-Template ansible_host=10.0.0.13

Add US : Réseau HS playbook

Ajouter template serveur applicatif
Clone à choix
Template SRV-APP : 
variable <SRV-NAME> : true/false
0 service juste une IP

NEW US : 
Sortir variables, mettre dans un include puis éditer selon ce qui est voulu
https://docs.ansible.com/ansible/latest/collections/ansible/builtin/include_vars_module.html

Ajouter une carte de fusion de playbook, pour chaque sprint

```

---
### 18.03.2024

```
Carte Add Client to Domaine
Changement de serveur

Ajouter commentaires au fichier vars.yaml

*Sprint 5*
US playbook fusioné - quel résultat final attendu
US New Serveur Physique
US Changer IP réseau Host-Only + new VMBR

Créer VMBR
Migrer machines VMBR1 -> VMBR H-O
Changer IP

Examen individuel Semaine COM - Questions Infra

Faire coresspondre les tâches US aux Stand Up Meetings, savoir qui a fait quoi

Stockage : Nouveau Storage
Refaire les clones des machines originales -> Stocker dans le nouveau disques
Hardware > Select Disk > Disk Action > Move storage

```

---
### 25.03.2024

```
Discussion sur le projet
Démo de M.Willamoz de son infrastructure
```