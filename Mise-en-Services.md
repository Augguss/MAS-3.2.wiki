Documents de mise en service du projet.

# Installation d'un Proxmox
# Installation d'Ansible

## Uploader son image Debian

Dans l'interface du Proxmox, dérouler votre serveur et cliquer sur "local(pve)", il faut ensuite cliquer sur "Upload".

![InstallAnsible1](assets/Ansible/InstallAnsible1.png)

sélectionner votre image Debian qui se trouve sur votre pc et cliquer sur "Upload".

![InstallAnsible2](assets/Ansible/InstallAnsible2.png)

L'image est maintenant sur le disque du Proxmox.
## Créer une machine virtuelle Ansible sur Proxmox
### Comment créer une machine ?

Sur votre Proxmox il faut faire un clique droit sur votre serveur et cliquer sur "Create VM" sur le menu qui s'affiche.
![InstallAnsible3](assets/Ansible/InstallAnsible3.png)

Dans l'onglet OS il faut prendre l'ISO qui vient d'être télécharger sur le serveur Proxmox.
![InstallAnsible4](assets/Ansible/InstallAnsible4.png)

### Paramètre de la VM  et installation de debian:
- OS : Debian 11.6 Bulleseye
- Name : Ansible
- Disk :
	- Storage : local-lvm
	- Disk Size : 40 Gb
- CPU :
	- Sockets : 1
	- Cores : 1
- Memory : 2 GB

Fin de la configuration de la machine virtuelle. On peut ensuite lancer l'installation de Debian sur la nouvelle machine virtuelle. (Faire une installation basique de Debian sans interface graphique avec les paramètres suivant).
- Nom de la machine : Ansible
- IP : 10.0.0.11
- Masque de sous-réseau : 255.255.255.0
- Utilisateurs : cpnv

### Installations des utilitaire de base

Installation de sudo et ajout de cpnv dans le groupe sudo (A faire avec le compte Root):
```
apt install sudo
sudo usermod -aG sudo cpnv
```

Installation de openssh-server :
```
sudo apt install openssh-server
```

## Install Ansible

Documentation : 
- https://docs.ansible.com/ansible/latest/installation_guide/intro_installation.html

Installation du paquet pip :
```
sudo apt install pip
```
Installation d'Ansible :
```
pip install ansible
```
Upgrade Ansible :
```
pip install pip --upgrade
```