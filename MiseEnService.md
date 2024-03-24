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

## Setup Ansible
#### Create API Token

To generate an API Token for Proxmox in the Proxmox Web UI go to Datacenter -> Permissions -> API Token -> Add .

![image-20240217185303311](assets/image-20240217185303311.png)

```
root@pam!API_MAS_Token
6e6226a1-7921-49ac-9217-51ef0c6b5779
(DGS Local Secret)
```
#### Keygen sur machine ansible

```
[Input]
ssh-keygen

[Output]
Generating public/private rsa key pair.
Enter file in which to save the key (/home/cpnv/.ssh/id_rsa):
Enter passphrase (empty for no passphrase):
Enter same passphrase again:
Your identification has been saved in /home/cpnv/.ssh/id_rsa
Your public key has been saved in /home/cpnv/.ssh/id_rsa.pub
The key fingerprint is:
SHA256:Pi8wbTZbSxPjy3dS0w4Ag3mJC1QI6H05vqg/uaCZ4dM cpnv@Ansible
The key's randomart image is:
+---[RSA 3072]----+
|   ..o.o.+ .     |
|  .   o + =      |
| . .   o o o     |
|  . . + . o .    |
|     o oS. o . . |
|      +.= =   + .|
|. o  o *o* + . + |
|.* E+ . oo+ o . .|
|+.oooo   ... o   |
+----[SHA256]-----+
```

#### Move Pub Key To Client 
```
Ansible Client = VM Proxmox

[Input]
ssh-copy-id root@10.0.0.10

[Test]
Test ssh root@10.0.0.10

[OK]
Ok if no password needed
```

#### Create inventory file
```
[inventory.cfg - Add file and content]

[myhosts]
10.0.0.10 ansible_user=root

[Input]
ansible myhosts -m ping -i inventory.cfg

[Output]
cpnv@Ansible:~$ ansible myhosts -m ping -i inventory.cfg
10.0.0.10 | SUCCESS => {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/bin/python3"
    },
    "changed": false,
    "ping": "pong"
}
cpnv@Ansible:~$

```

#### Check Ansible Installed Modules List
```
[Input]
ansible-galaxy collection list

[Output]
cpnv@Ansible:~$ ansible-galaxy collection list

# /home/cpnv/.local/lib/python3.9/site-packages/ansible_collections
Collection                    Version
----------------------------- -------
amazon.aws                    6.5.0
ansible.netcommon             5.3.0
ansible.posix                 1.5.4
...
vyos.vyos                     4.1.0
wti.remote                    1.0.5
cpnv@Ansible:~$

```

#### Add Proxmoxer Module and Update
```
[ON PROXMOX VM]
apt-get update
apt install pip
pip install proxmoxer
```

### Test : Launch Playbook on Proxmox

```
Proxmox is the Ansible Host/Client

[Input]
ansible-playbook playbook_test.yaml -i inventory.cfg
```

### Test Ping Ansible Hosts with Inventory File
```
ansible myhosts -m ping -i inventory.cfg
```
### Base Files

##### playbook_test.yaml
```yaml
---
- hosts: all
  vars:
    api_password: 'Pa$$w0rd'
  tasks:
  # Clone VM with source vmid and target newid and raw format
  - name: List VMs on Host
    community.general.proxmox_vm_info:
      api_host: MAS
      api_user: root@pam
      api_password: Pa$$w0rd
      api_token_id: root@pam!API_MAS_Token
      api_token_secret: 6e6226a1-7921-49ac-9217-51ef0c6b5779
      node: MAS
```

##### inventory.cfg
```
[myhosts]
10.0.0.10 ansible_user=root
```

##### Ouput on succès
```
[Output]
cpnv@Ansible:~$ ansible-playbook playbook_test.yaml -i inventory.cfg

PLAY [all] *****************************************************************************************************************************************

TASK [Gathering Facts] *****************************************************************************************************************************
ok: [10.0.0.10]

TASK [List VMs on Host] ****************************************************************************************************************************
ok: [10.0.0.10]

PLAY RECAP *****************************************************************************************************************************************
10.0.0.10                  : ok=2    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0

cpnv@Ansible:~$

*No Info about VM's*

```

## Setup Windows Clients

### Windows Server
> Setup before making it a template

#### Setup IP Config PowerShell

```
Get-NetIPInterface | Format-Table

# IP
New-NetIPAddress -InterfaceIndex 12 -IPAddress 192.168.0.1 -PrefixLength 24 -DefaultGateway 192.168.0.5

New-NetIPAddress -InterfaceIndex 5 -IPAddress 10.0.0.13 -PrefixLength 24 -DefaultGateway 10.0.0.2

# DNS
Set-DnsClientServerAddress -InterfaceIndex 12 -ServerAddresses ("10.0.0.1","10.0.0.2")
```

```
[Remove Commands if needed]

# Remove IP
Remove-NetIPAddress -IPAddress 192.168.0.1 -DefaultGateway 192.168.0.5

# Remove DNS
Remove-NetRoute -NextHop "192.168.0.1"
Set-DnsClientServerAddress -InterfaceIndex 12 -ResetServerAddresses
```

#### Firewall Management PowerShell
##### Enable / Disable
```
[Firewall Status]
Get-NetFirewallProfile | Format-Table Name, Enabled

# Disable
Set-NetFirewallProfile -Profile Domain, Public, Private -Enabled False

# Enable
Set-NetFirewallProfile -Profile Domain, Public, Private -Enabled True
```

##### Add Rule
```
# Add ICMPv4 Rule
New-NetFirewallRule -Name 'ICMPv4'

# Rule Status 
Get-NetFirewallRule | Where-Object Name -Like 'ICMPv4'
```

#### Add SSH Service to Windows Server

```
Add-WindowsCapability -Online -Name OpenSSH.Server
Set-Service sshd -StartupType Automatic
Set-Service ssh-agent -StartupType Automatic
Start-Service sshd
Start-Service ssh-agent
```

##### Test SSH from Ansible VM to Windows
```
ssh Administrateur@10.0.0.12
> Yes

This will test if the SSH on Windows is working and adds the SSH Known Host Key to Ansible VM for future use
```

#### Add User "ansible" on Windows with PowerShell
##### Properties
```
user : ansible 
psw : Pa$$w0rd123
description : ansible user
Options: enable 
- `Password never expires` disable 
- `User must change password at next logon
- Add “ansible” user to “administrators” Group
```

##### PowerShell Command
```
New-LocalUser -Name "ansible" -Password (ConvertTo-SecureString "Passw0rd123" -AsPlainText -Force) -Description "ansible user" -PasswordNeverExpires:$false -UserMayNotChangePassword:$true; Add-LocalGroupMember -Group "Administrateurs" -Member "ansible"
```

### Windows Client
L'installation pour le Windows en interface graphique est un peu différente

Dans les setting de la machine client il faut se rendre dans les fonctionnalités facultatives et cliquer sur "Ajouter une fonctionnalité"
![InstallAnsible3](assets/ssh_setup.png)
On peut ensuite taper "SSH" dans la barre de recherche, sélectionner les deux fonctionnalités que l'on souhaite et cliquer sur "Installer".
![InstallAnsible3](assets/ssh_setup2.png)
On peut ensuite attendre que la fonctionnalité s'installe.
![InstallAnsible3](assets/ssh_setup3.png)
Dans le gestionnaire de services, il faut rechercher les services ssh.
![InstallAnsible3](assets/ssh_setup4.png)
Et mettre les services en démarrage "Automatique".
![InstallAnsible3](assets/ssh_setup5.png)

### Ansible Controler VM

##### Install SSHPass
```
sudo apt install sshpass
```

##### Setup Inventory for Windows
```
cpnv@Ansible:~$ nano inventory.cfg

[windows]
WIN-OTM4ETEEIEM ansible_host=10.0.0.12
[windows:vars]
ansible_user=ansible
ansible_password=Passw0rd123
ansible_connection=ssh
ansible_shell_type=cmd

```

##### Windows Playbook Test - Ping
```
cpnv@Ansible:~$ nano playbook_test.yaml

---
- hosts: windows
  vars:
    api_user: 'root@pam'
    api_password: 'Pa$$w0rd'
  tasks:
  - name: win_ping module demo
  hosts: windows
  become: false
  gather_facts: false
  tasks:
    - name: test connection
      ansible.windows.win_ping:

```

```
Execute command :
ansible-playbook -i inventory.cfg playbook_test.yaml
```

```
[Output]

cpnv@Ansible:~$ ansible-playbook -i inventory.cfg playbook_test.yaml
[WARNING]: While constructing a mapping from /home/cpnv/playbook_test.yaml, line 2, column 3, found a
duplicate dict key (hosts). Using last defined value only.
[WARNING]: While constructing a mapping from /home/cpnv/playbook_test.yaml, line 2, column 3, found a
duplicate dict key (tasks). Using last defined value only.

PLAY [windows] *******************************************************************************************

TASK [test connection] ***********************************************************************************
ok: [WIN-OTM4ETEEIEM]

PLAY RECAP ***********************************************************************************************
WIN-OTM4ETEEIEM            : ok=1    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0

---------------------------------------------------------------------------------------------

```

```
Execute command with verbose for more details
ansible-playbook -i inventory.cfg playbook_test.yaml -vvvv
```

```
[Output with verbose will show ansible actions (ping,change hostname, ...)]

changed: [WIN-OTM4ETEEIEM] => {
    "changed": true,
    "elapsed": 87,
    "rebooted": true,
    "unreachable": false
}
```

### Clone and Ping
With the templates created the next test is to clone and ping trough ansible
##### clone-and-ping.yaml
```yaml
---
- hosts: proxmox
  vars:
    api_user: 'root@pam'
    api_password: 'Pa$$w0rd'
    api_host: 'MAS'
    clone_name_srv: 'TemplateWindowsServer'
    clone_name_cli: 'TemplateWindowsClient'
    new_srv_name: 'CloneSrvTest'
    new_cli_name: 'CloneCliTest'
    node: 'MAS'
  tasks:
  - name: Clone VM Server with only source VM name - Linked Clone
    community.general.proxmox_kvm:
      api_user: "{{ api_user }}"
      api_password: "{{ api_password }}"
      api_host: "{{ api_host }}"
      clone: "{{ clone_name_srv }}" # The VM source
      name: "{{ new_srv_name }}"  # The target VM name
      node: "{{ node }}"
      full: no
  - name: Clone VM Cliente with only source VM name - Linked Clone
    community.general.proxmox_kvm:
      api_user: "{{ api_user }}"
      api_password: "{{ api_password }}"
      api_host: "{{ api_host }}"
      clone: "{{ clone_name_cli }}" # The VM source
      name: "{{ new_cli_name }}"  # The target VM name
      node: "{{ node }}"
      full: no
  - name: Pause for 30 sec to wait the linked clone
    ansible.builtin.pause:
      seconds: 30

  - name: Start VM
    community.general.proxmox_kvm:
      api_user: "{{ api_user }}"
      api_password: "{{ api_password }}"
      api_host    : "{{ api_host }}"
      name        : "{{ new_srv_name }}"
      node        : "{{ node }}"
      state       : started
  - name: Start VM
    community.general.proxmox_kvm:
      api_user: "{{ api_user }}"
      api_password: "{{ api_password }}"
      api_host    : "{{ api_host }}"
      name        : "{{ new_cli_name }}"
      node        : "{{ node }}"
      state       : started
  - name: Pause for 2 minutes to wait the VM Start
    ansible.builtin.pause:
      minutes: 3
- hosts: windows
  tasks:
  - name: test connection
    ansible.windows.win_ping:

```
##### inventory.cfg - Physique
```

[ansiblectrl]
10.229.37.201 ansible_user=cpnv

[proxmox]
10.229.37.200 ansible_user=root

[windows]
SRV-Template ansible_host=10.229.37.202
Cli-Template ansible_host=10.229.37.203
[windows:vars]
ansible_user=ansible
ansible_password=Passw0rd123
ansible_connection=ssh
ansible_shell_type=cmd
```

##### Output
![](assets/Output.jpg)

### Ajouter du stockage au Proxmox

```
- Ajouter le disque physique 
- Reboot le serveur
```

Depuis l'interface web aller sur : Datacenter > MAS > Disks > LVM-Thin
![](assets/image-20240320141447108.png)

Créer un nouveau pool
![](assets/image-20240320141540398.png)

Le nouveau stockage apparait sur le menu de gauche
![](assets/image-20240320141731229.png)

#### Déplacer Templates dans le nouveau stockage
Etant donné que on utilise des clones liés, on doit déplacer les templates dans le nouveau stockage on les clones liés seront deployés.
Si on fait des full clone, on pourrait préciser dans le playbook quel stockage utiliser.

Pour les déplacer on ce rend dans : [TemplateName] > Hardware > LMB sur le disque > Disk Action > Move Storage

![](assets/image-20240320143848599.png)

![](assets/image-20240320144230925.png)