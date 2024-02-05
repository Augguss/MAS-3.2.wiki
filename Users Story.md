# Users Story et Test d'acceptations 

## User Story 1 : Création de plusieurs schémas

Tâches :
- Création d'un schéma logique qui est cohérant avec le projet.
- Création d'un Schéma IP pour l'attribution de range à chaque équipe.

Test d'acceptations :
- En tant qu'administrateur réseau je souhaite pouvoir visualiser mon infrastructure grâce un schéma logique.
- En tant qu'administrateur réseau je souhaite pouvoir consulter une liste de toutes mes IP disponible et savoir lesquelles sont utilisé pour quoi.
## User Story 2 : Installations de Proxmox

Tâches :
- Installation de Proxmox
- Configurations réseau
- Configurations des logins

Test d'acceptations :
- En tant qu'administrateur je souhaite pouvoir accèder à la console de login Proxmox avec l'adresse 10.0.0.10 avec un navigateur internet
-  En tant qu'administrateur je souhaite pouvoir m'identification avec mon utilisateur admin sur la page de login Proxmox

## User Story 3 : Installation de la VM Ansible

Tâches :
- Création de la VM Ansible
- Configurations réseau
- Configurations des logins
- Test d'un playbook Basique

Test d'acceptations :
- En tant qu'administrateur je souhaite pouvoir accèder à mon Ansible à travers l'interface web de Proxmox
- En tant qu'administrateur je souhaite pouvoir utiliser des outils de base sur Ansible (Sudo, config réseau)
- En tant qu'administrateur je souhaite pouvoir tester la configuration Ansible avec un playbook générique (Create machine linux avec un service)


---
## User Story 4 : Création d'un playbook pour le déploiement d'un Windows Server 2022 (For single User)

Tâches :
- Déploiement d'un Windows server 2022 vierge avec un playbook
- Ajout d'une adresse IP fixe dans la config du Windows server avec un playbook
- Ajout du nom de la machine dans le déploiement Windows server 2022 avec un playbook (Ex: AD-Equipe1)
- Créer un template

Test d'acceptations :
- En tant qu'administrateur je souhaite avoir un playbook qui est capable d'installer une machine Windows Server 2022.
- En tant qu'administrateur je souhaite que ma machine Windows server ai une IP fixe en 192.168.1.100
- En tant qu'administrateur je souhaite que ma machine Windows server ai un masque de sous-réseau en /24
- En tant qu'administrateur je souhaite que ma machine Windows server ai une gateway en 192.168.1.1
- En tant qu'administrateur je souhaite que ma machine Windows soit nommé AD-Equipe1
## User Story 5 : Modification du playbook pour ajouter le rôle AD (For single User)

Tâches : 
- Ajout du rôle ADDS dans le déploiement Windows server 2022 avec un playbook
- Ajout de la création d'un domaine "MAS1loc" dans le déploiement Windows server 2022 avec un playbook

Test d'acceptations :
- En tant qu'administrateur je souhaite que ma machine Windows server ai le rôle ADDS lors de la fin du déploiement.
- En tant qu'administrateur je souhaite que ma machine Windows server ai un domaine nommé "MAS1loc" déjà créer et configurer lors de la fin du déploiement.
## User Story 6 : Modification du playbook pour ajouter le rôle DHCP (For single User)

Tâches :
- Ajout du rôle DHCP dans le déploiement Windows server 2022 avec un playbook
- Ajout de la création de pool "Equipe1" dans le DHCP (IP range : 192.168.1.100-110) avec un playbook

Test d'acceptations :
- En tant qu'administrateur je souhaite que ma machine Windows server ai le rôle DHCP lors de la fin du déploiement.
- En tant qu'administrateur je souhaite que ma machine Windows server ai une pool avec une étendue de 192.168.1.100-110 et qu'elle soit nommé "Pool equipe1" lors de la fin du déploiement.
## User Story 7 : Création d'un second playbook pour le déploiement d'un Windows Server 2022 (For multiple User)

Tâches :
- Déploiement de plusieurs Windows server 2022 vierge avec un playbook
- Ajout d'une adresse ip fixe dans déploiement de plusieurs Windows server 2022 avec un playbook (192.168.0.100 pour l'équipe 1, 192.168.0.110 pour l'équipe 2, etc ...)
- Ajout du nommage de la machine dans le déploiement de plusieurs Windows server 2022 avec un playbook (AD-Equipe1, AD-Equipe2, etc ...)

Test d'acceptations :
- En tant qu'administrateur je souhaite que mon playbook soit capable de déployer plusieurs Windows Server 2022 en un déploiement.
- En tant qu'administrateur je souhaite que mes machines Windows aille chacune leurs IP dans leurs réseau (Ex : Equipe 1 = 192.168.1.10, Equipe 2 = 192.168.2.10, etc ...).
-  En tant qu'administrateur je souhaite que mes machines Windows soit nommé différemment (Ex: AD-Equipe1, AD-Equipe2, etc ...)
## User Story 8 : Modification du second playbook pour ajouter le rôle AD et DHCP (For multiple User)

Tâches :
- Ajout de la création d'un domaine différent pour chaque Infrastructure avec un playbook (Exemple: Equipe1.local pour l'équipe 1, Equipe2.local pour l'équipe 2, etc ...)
- Ajout de la création de pool différente pour chaque Infrastructure avec un playbook (Exemple: 192.168.1.101 à 192.168.1.109 pour l'équipe 1, 192.168.1.111 à 192.168.1.119 pour l'équipe 2, etc ...)

Test d'acceptations :
- En tant qu'administrateur réseau je souhaite que les pools DHCP soit dans un réseau différent.
- En tant qu'administrateur réseau je souhaite que mes domaines soit tous différents.

## User Story 9 : Créer une machine Client

## User Story 10 : Template Serveur/Client

Tests d'acceptations :
- En tant que .. avoir connexion internet
- IP
- RSAT
- 
