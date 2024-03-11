Documents de mise en service du projet.

# Installation d'un Proxmox

Une fois que l'installation est lancé un assistant va apparaître, on peut accepter la licence sans problème.

![installproxmox](assets/Installproxmox1.png)

On choisi le disque dur sur laquelle on souhaite installer l'os proxmox :

![installproxmox2](assets/Installproxmox2.png)

Pour ce qui est de la configuration du temps et de la zone il faut mettre les paramètres suivant :
- Switzerland
- Europe/Zurich
- Swiss-French

![installproxmox3](assets/Installproxmox3.png)

Pour ce qui est de la configuration du réseau il faut mettre :
- Management interface : *Votre carte ethernet qui est connecté au WAN
- FQDN : MAS.local
- IP Adress : 10.0.0.10/24
- Gateway : 10.0.0.2
- DNS Server : 10.0.0.2

![installproxmox4](assets/Installproxmox4.png)

Une fois tous les paramètres configurer on peut ppuyer sur install :

![installproxmox](assets/Installproxmox5.png)

On peut ensuite accéder a notre interface web grâce à l'ip qui est affiché à la fin de l'installation :

![installproxmox](assets/Installproxmox6.png)

Accès depuis le Web :

![installproxmox](assets/Installproxmox7.png)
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

Update the machine :
```
sudo apt update
sudo apt upgrade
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

## Playbook Windows server

Setup Template 

Changement de l'ip :
```

```

Ajout des rôles :
```
Install-WindowsFeature DHCP -IncludeManagementTools
Install-WindowsFeature DNS -IncludeManagementTools
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
```

```
Get-NetIPInterface

Index 4 Ethernet IPv4
```

## Preparation pour le client windows 

```
# Upgarde Powershell in 5.1 and .Net Framwork
[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12
$url = "https://raw.githubusercontent.com/jborean93/ansible-windows/master/scripts/Upgrade-PowerShell.ps1"
$file = "$env:temp\Upgrade-PowerShell.ps1"
$username = "Administrator"
$password = "Password"

(New-Object -TypeName System.Net.WebClient).DownloadFile($url, $file)
Set-ExecutionPolicy -ExecutionPolicy Unrestricted -Force

&$file -Version 5.1 -Username $username -Password $password -Verbose

#Set Execution Policy to default
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Force

#Remove auto-Logon
$reg_winlogon_path = "HKLM:\Software\Microsoft\Windows NT\CurrentVersion\Winlogon"
Set-ItemProperty -Path $reg_winlogon_path -Name AutoAdminLogon -Value 0
Remove-ItemProperty -Path $reg_winlogon_path -Name DefaultUserName -ErrorAction SilentlyContinue
Remove-ItemProperty -Path $reg_winlogon_path -Name DefaultPassword -ErrorAction SilentlyContinue

Create a new certificate 

New-SelfSignedCertificate -DnsName "server.domain.test" -CertStoreLocation "cert:\LocalMachine\My"


```
## Install SSH on Windows Client

Dans les setting de la vm client il faut se rendre dans les fonctionnalités facultatives et cliquer sur "Ajouter une fonctionnalité"

![InstallAnsible3](assets/ssh_setup.png)

On peut ensuite taper "SSH" dans la barre de recherche, sélectionner les deux fonctionnalités que l'on souhaite et cliquer sur "Installer".

![InstallAnsible3](assets/ssh_setup2.png)

On peut ensuite attendre que la fonctionnalité s'installe.

![InstallAnsible3](assets/ssh_setup3.png)

Dans le gestionnaire de services, il faut rechercher les services ssh.

![InstallAnsible3](assets/ssh_setup4.png)

Et mettre les services en démarrage "Automatique".

![InstallAnsible3](assets/ssh_setup5.png)

