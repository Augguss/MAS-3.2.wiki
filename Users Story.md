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
- En tant qu'administrateur je souhaite pouvoir accéder à la console de login Proxmox avec l'adresse 10.0.0.10 avec un navigateur internet
-  En tant qu'administrateur je souhaite pouvoir m'identification avec mon utilisateur admin sur la page de login Proxmox

## User Story 3 : Installation de la VM Ansible

Tâches :
- Création de la VM Ansible
- Configurations réseau
- Configurations des logins
- Test d'un playbook Basique

Test d'acceptations :
- En tant qu'administrateur je souhaite pouvoir accéder à mon Ansible à travers l'interface web de Proxmox
- En tant qu'administrateur je souhaite pouvoir utiliser des outils de base sur Ansible (Sudo, config réseau)
- En tant qu'administrateur je souhaite pouvoir tester la configuration Ansible avec un playbook générique (Create machine linux avec un service)

---
## User Story 4 : Création d'un Template pour le déploiement d'un Windows Server 2022

Tâches :
- Déploiement d'un Windows server 2022 vierge avec un playbook
- Ajout d'une adresse IP fixe dans la config du Windows server 
- Ajout du nom de la machine dans le déploiement Windows server 2022 (Ex: AD-Equipe1)
- Template crée sur Proxmox
- Deploy Windows Remote Management - WIN.RM

Test d'acceptations :
- En tant qu'administrateur je souhaite avoir un playbook qui est capable d'installer une machine Windows Server 2022.
- En tant qu'administrateur je souhaite que ma machine Windows server ai une IP fixe en 192.168.1.100
- En tant qu'administrateur je souhaite que ma machine Windows server ai un masque de sous-réseau en /24
- En tant qu'administrateur je souhaite que ma machine Windows server ai une gateway en 192.168.1.1
- En tant qu'administrateur je souhaite que ma machine Windows soit nommé AD-Equipe1

## User Story 5 : Création d'un Template pour le déploiement d'un Windows Client 22H2

Tâches :
- Déploiement d'un Windows Client 22H2
- Ajout d'une adresse IP fixe dans la config du Windows
- Ajout du nom de la machine dans le déploiement Windows server 2022 avec un playbook (Ex: AD-Equipe1)
- Template crée sur Proxmox
- Deploy Windows Remote Management - WIN.RM

Test d'acceptations :
- En tant qu'administrateur je souhaite avoir un playbook qui est capable d'installer une machine Windows Server 2022.
- En tant qu'administrateur je souhaite que ma machine Windows server ai une IP fixe en 192.168.1.110
- En tant qu'administrateur je souhaite que ma machine Windows server ai un masque de sous-réseau en /24
- En tant qu'administrateur je souhaite que ma machine Windows server ai une gateway en 192.168.1.1
- En tant qu'administrateur je souhaite que ma machine Windows soit nommé AD-Equipe1

---

## User Story 6 : Test de connectivité entre VM

Tâches :
- Tester la connectivité entre les 2 machines qui vont servir de Template

Tests d'acceptations : 
- En tant qu'administrateur je souhaite que la machine Windows serveur et Windows client communiquent par IP Serveur : 192.168.1.100 | IP Client : 192.168.1.110

## User Story 7 : Modification du playbook pour ajouter le rôle AD 

Tâches : 
- Ajout du rôle ADDS dans le déploiement Windows server 2022 avec un playbook
- Ajout de la création d'un domaine "MAS1loc" dans le déploiement Windows server 2022 avec un playbook

Tests d'acceptations :
- En tant qu'administrateur je souhaite que ma machine Windows server ai le rôle ADDS lors de la fin du déploiement.
- En tant qu'administrateur je souhaite que ma machine Windows server ai un domaine nommé "MAS1loc" déjà créer et configurer lors de la fin du déploiement.
## User Story 8 : Modification du playbook pour ajouter le rôle DHCP 

Tâches :
- Ajout du rôle DHCP dans le déploiement Windows server 2022 avec un playbook
- Ajout de la création de pool "Equipe1" dans le DHCP (IP range : 192.168.1.100-110) avec un playbook

Test d'acceptations :
- En tant qu'administrateur je souhaite que ma machine Windows server ai le rôle DHCP lors de la fin du déploiement.
- En tant qu'administrateur je souhaite que ma machine Windows server ai une pool avec une étendue de 192.168.1.100-110 et qu'elle soit nommé "Pool equipe1" lors de la fin du déploiement.

---
## User Story 9 : Fusion de tout les playbook

Tâches :
- Mettre en commun toute les playbook en 1 seul
- Corriger les erreurs du yaml

Tests d'acceptations : 
- En tant qu'administrateur je souhaite que tout les playbooks soient mis en commun pour n'en faire que 1
- Vérifier que il n'y a pas de problème au lancement du playbook final de création des 2 machines
- Vérifier leur configuration une fois le playbook terminé
