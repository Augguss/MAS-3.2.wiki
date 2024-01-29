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
- Deploy WinServer 2022 avec IP fixe et 0 service, utilisé pour le template
- Deploy Client IP fixe
- Playbook Server v1.0 : WinServer 2022 avec IP fixe et WIN.RM setup
- Playbook Client v1.0 : Windows 10 20H2 ou autre IP fixe
- Playbook Server v1.1 : WinServer 2022 avec IP fixe et ajouter AD/DHCP/DNS
- Playbook Client v1.1 : Windows Client avec IP DHCP

```

