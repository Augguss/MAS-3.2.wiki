# Users Story et Test d'acceptations 

## User Story 1

- Création des schémas
- Installation de Proxmox

### Création de plusieurs schémas

- Création d'un schéma logique qui est cohérant avec le projet.
- Création d'un schéma physique qui est cohérant avec le projet
- Création d'un Schéma IP pour l'attribution de range à chaque équipe.

### Install Proxmox

- Accès à la console de login Proxmox avec l'adresse 10.10.10.10 avec un navigateur internet
- Identification avec mon utilisateurs Admin sur la page de login Proxmox

## User Story 2

- Création de la VM Ansible
- Configuration de la VM Ansible
- Test d'un playbook Basique

### Création de la vm Ansible sur Proxmox

- Accès à un Ansible à travers l'interface web de proxmox
- Installation et configurations des outils sur Ansible (Sudo, config réseau)
- Test de la configuration Ansible avec un playbook générique (Create machine linux avec un service)

## User Story 3

### Création d'un playbook (For single User)

- Déploiement d'un Windows server 2022 vierge
- Ajout d'une adresse ip fixe dans la config du Windows server
- Ajout du nom de la machine dans le déploiement Windows server 2022 (AD-Equipe1)
- Ajout du rôle ADDS dans le déploiement Windows server 2022
- Ajout de la création d'un domaine "Equipe1.local" dans le déploiement  Windows server 2022
- Ajout du rôle DHCP dans le déploiement Windows server 2022
- Ajout de la création de pool "Equipe1" dans le DHCP (IP range : 192.168.0.100-110)

## User Story 4

### Création d'un playbook (For multiple User)

- Déploiement de plusieurs Windows server 2022 vierge
- Ajout d'une adresse ip fixe dans déploiement de plusieurs Windows server 2022 (192.168.0.100 pour l'équipe 1, 192.168.0.110 pour l'équipe 2, etc ...)
- Ajout du nommage de la machine dans le déploiement de plusieurs Windows server 2022 (AD-Equipe1, AD-Equipe2, etc ...)
- Ajout de la création d'un domaine différent pour chaque Infrastructure (Exemple: Equipe1.local pour l'équipe 1, Equipe2.local pour l'équipe 2, etc ...)
- Ajout de la création de pool différente pour chaque Infrastructure (Exemple: 192.168.0.101 à 192.168.0.109 pour l'équipe 1, 192.168.0.111 à 192.168.0.119 pour l'équipe 2, etc ...)

## User Story 5

### Création d'un playbook en fonction d'infrastructure de différents modules

> Reste a définir

- SEC
- DEPL
- ...
