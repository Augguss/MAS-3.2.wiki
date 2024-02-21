### First Tests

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

