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

```

---

### Final playbooks

Start playbooks with : `ansible-playbook -i inventory.cfg -i inventory2.cfg master.yaml -vv`
##### master.yaml
```yaml
---
###################################################################################
# Purpose       :   Master Playbook for MAS 3.2
# Author        :   DGS
# Date          :   20.03.2024
# Version       :   1.0
###################################################################################
- import_playbook: clone-all-modif.yaml
- import_playbook: config-dhcp.yaml
```

##### clone-all-modif.yaml
```yaml
---
- hosts: proxmox
  gather_facts: no
  vars_files:
    - vars.yaml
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
  - name: Clone VM Client with only source VM name - Linked Clone
    community.general.proxmox_kvm:
      api_user: "{{ api_user }}"
      api_password: "{{ api_password }}"
      api_host: "{{ api_host }}"
      clone: "{{ clone_name_cli }}" # The VM source
      name: "{{ new_cli_name }}"  # The target VM name
      node: "{{ node }}"
      full: no
  - name: Clone VM Server App with only source VM name - Linked Clone
    community.general.proxmox_kvm:
      api_user: "{{ api_user }}"
      api_password: "{{ api_password }}"
      api_host: "{{ api_host }}"
      clone: "{{ clone_app_srv }}" # The VM source
      name: "{{ new_app_srv }}"  # The target VM name
      node: "{{ node }}"
      full: no
    when: srvapp_var is match("true")
  - name: Pause for 2 minutes to wait the VM Start
    ansible.builtin.pause:
      minutes: 5
  - name: Start VM Server
    community.general.proxmox_kvm:
      api_user: "{{ api_user }}"
      api_password: "{{ api_password }}"
      api_host    : "{{ api_host }}"
      name        : "{{ new_srv_name }}"
      node        : "{{ node }}"
      state       : started
  - name: Start VM Client
    community.general.proxmox_kvm:
      api_user: "{{ api_user }}"
      api_password: "{{ api_password }}"
      api_host    : "{{ api_host }}"
      name        : "{{ new_cli_name }}"
      node        : "{{ node }}"
      state       : started
  - name: Wait for Proxmox VMs to respond to SSH
    ansible.builtin.wait_for:
      host: "{{ item }}"
      port: 22
      delay: 30
      timeout: 500
      state: started
    retries: 30
    delay: 10
    delegate_to: localhost
    loop:
      - "{{ip_loop}}"
      - "{{ip_loop_2}}"
- hosts: wserver
  gather_facts: no
  vars_files:
    - vars.yaml
  tasks:
  - name: Change the hostname to DC1
    ansible.windows.win_hostname:
      name: "{{ dc_hostname }}"
  - name: Reboot the machine with all defaults
    ansible.windows.win_reboot:
  - name: Wait for Proxmox VMs to respond to SSH
    ansible.builtin.wait_for:
      host: "{{ item }}"
      port: 22
      delay: 10
      timeout: 500
      state: started
    retries: 30
    delay: 10
    delegate_to: localhost
    loop:
      - "{{ ip_loop }}"
  - name: Create Domain
    ansible.windows.win_domain: >
      dns_domain_name="{{ domain_name }}"
      safe_mode_password="{{ recovery_password }}"
  - name: Config DHCP with Powershell
    ansible.windows.win_powershell:
      script: |
        Add-DhcpServerv4Scope -name "MAS32" -StartRange 10.0.0.1 -EndRange 10.0.0.254 -SubnetMask 255.255.255.0 -State Active
        Add-DhcpServerv4ExclusionRange -ScopeID 10.0.0.0 -StartRange 10.0.0.1 -EndRange 10.0.0.15
        Set-DhcpServerv4OptionValue -OptionID 3 -Value 10.0.0.1 -ScopeID 10.0.0.0 -ComputerName SRV-DC1
        Set-DhcpServerv4OptionValue -DnsDomain pipo.miel -DnsServer 10.0.0.12
        Start-Sleep -Seconds 10
  - name: Reboot the machine with all defaults
    ansible.windows.win_reboot:
```

##### config-dhcp.yaml
```yaml
- hosts: wserverdhcp
  gather_facts: no
  vars_files:
    - vars.yaml
  tasks:
  - name: Install DHCP with Powershell
    ansible.windows.win_powershell:
      script: |
        $Username = 'pipo.miel\Administrateur'
        $Password = ConvertTo-SecureString 'Pa$$w0rd' -AsPlainText -Force
        $Credential = New-Object System.Management.Automation.PSCredential($Username, $Password)
        Invoke-Command -ComputerName SRV-DC1 -Credential $Credential -ScriptBlock {
            Add-DhcpServerInDC -DnsName SRV-DC1.pipo.miel -IPAddress 10.0.0.12
        }
  - name: Reboot the machine with all defaults
    ansible.windows.win_reboot:
```

##### vars.yaml
```yaml
# Vars for Proxmox Clients

api_user: 'root@pam' # User of Proxmox API | Web Login User
api_password: 'Pa$$w0rd' # Password of user above
api_host: 'MAS' # API Host Node
clone_name_srv: 'TemplateWindowsServer' # Name of the Windows Server Template
clone_name_cli: 'TemplateWindowsClient' # Name of the Windows Client Template
clone_app_srv: 'TemplateAppli' # Name of the Windows Server for various Apps
srvapp_var: 'false' # True or False if wanting to clone the Apps SRV
new_srv_name: 'CloneSrvTest' # Name of the cloned Windows Server
new_cli_name: 'CloneCliTest' # Name of the cloned Windows Client
new_app_srv: 'CloneAppTest' # Name of the cloned Windows Server for various Apps
node: 'MAS' # Proxmox Node
ip_loop: 10.0.0.12 # IP of the VMs for SSH wait
ip_loop_2: 10.0.0.13 # IP of the VMs for SSH wait

# Vars WIN SRV

dc_hostname: 'SRV-DC1' # Hostname for DC Server
domain_name: 'pipo.miel' # Domain name
recovery_password: 'Pa$$w0rd' # Recovery Password for AD Config
password_admin: 'Pa$$w0rd' # Domain Admin Password
srv_ip: '10.0.0.12'

# Vars DHCP Config
dhcp_start_range: '10.0.0.1' # DHCP Start Range
dhcp_end_range: '10.0.0.254' # DHCP End Range
subnet_mask: '255.255.255.0' # DHCP Mask
scope_id: '10.0.0.0' # ID for Scope
exc_start_range: '10.0.0.1' # Exclusion Start Range
exc_end_range: '10.0.0.15' # Exclusion End Range
dns_server: '10.0.0.2' # DNS Server for DHCP
```

##### inventory.cfg
> Change IPs if needed
```yaml
[ansiblectrl]
10.0.0.11 ansible_user=cpnv

[proxmox]
10.0.0.10 ansible_user=root

[windows]
SRV-Template ansible_host=10.0.0.12
Cli-Template ansible_host=10.0.0.13

[wserver]
SRV-Template ansible_host=10.0.0.12

[wincli]
Cli-Template ansible_host=10.0.0.13

[windows:vars]
ansible_user=ansible
ansible_password=Passw0rd123
ansible_connection=ssh
ansible_shell_type=cmd

[wserver:vars]
ansible_user=ansible
ansible_password=Passw0rd123
ansible_connection=ssh
ansible_shell_type=cmd

[wincli:vars]
ansible_user=ansible
ansible_password=Passw0rd123
ansible_connection=ssh
ansible_shell_type=cmd
```

inventory2.cfg

```yaml
[wserverdhcp]
SRV-DC1 ansible_host=10.0.0.12

[wserverdhcp:vars]
ansible_user=pipo.miel\Administrateur
ansible_password=Pa$$w0rd
ansible_connection=ssh
ansible_shell_type=cmd
```

### Working but not in final playbook

##### Change IP
Start playbooks with : `ansible-playbook -i inventory.cfg change-ip.yaml -vv`
```yaml
---
- hosts: winapp
  gather_facts: no
  vars_files:
    - vars2.yaml
  tasks:
  - name: Chnage ip for server app
    ansible.windows.win_powershell:
      script: |
        New-NetIPAddress -InterfaceIndex {{ip_index}} -IPAddress {{ip_address_app}} -PrefixLength {{ip_mask}} -DefaultGateway {{ip_gateway}} -Confirm:$false
        Start-Sleep -Seconds 10

- hosts: wserver
  gather_facts: no
  vars_files:
    - vars2.yaml
  tasks:
  - name: Chnage ip for server windows
    ansible.windows.win_powershell:
      script: |
        New-NetIPAddress -InterfaceIndex {{ip_index}} -IPAddress {{ip_address_server}} -PrefixLength {{ip_mask}} -DefaultGateway {{ip_gateway}} -Confirm:$false
        Start-Sleep -Seconds 10
```

vars2.yml
```
ip_address_server: 10.0.0.34
ip_address_app: 10.0.0.35
ip_mask: 24
ip_dns: 10.0.0.51
ip_index: 5
ip_gateway: 10.0.0.11
ip_address_app: 10.0.0.35
```

### Debug and unfinished functions

##### DHCP with variables
```yaml
##############################################################################################
### DEBUG & TESTS ############################################################################
##############################################################################################

dc_hostname: 'SRV-DC1' # Hostname for DC Server
domain_name: 'pipo.miel' # Domain name
recovery_password: 'Pa$$w0rd' # Recovery Password for AD Config
password_admin: 'Pa$$w0rd' # Domain Admin Password
srv_ip: '10.0.0.12'

---
- hosts: wserverdhcp
  gather_facts: no
  vars_files:
    - vars.yaml
  tasks:
  - name: Test var ansible in powershell
    ansible.windows.win_powershell:
      script: |
        $Username = "{{ domain_name }}\Administrateur"
        $DomainName = "{{ domain_name }}"
        $FQDN = "{{ dc_hostname }}.{{ domain_name }}"
        
        $Username = "{{ domain_name }}\Administrateur"
        $Password = ConvertTo-SecureString "{{ password_admin }}" -AsPlainText -Force

        $Credential = New-Object System.Management.Automation.PSCredential($Username, $Password)
        Invoke-Command -ComputerName "{{ dc_hostname }}" -Credential $Credential -ScriptBlock {
            Add-DhcpServerInDC -DnsName $FQDN -IPAddress "{{ srv_ip }}"
        }

  - name: Reboot the machine with all defaults
    ansible.windows.win_reboot:

### Script sans vars ###
      script: |
        $Username = 'pipo.miel\Administrateur'
        $Password = ConvertTo-SecureString 'Pa$$w0rd' -AsPlainText -Force
        $Credential = New-Object System.Management.Automation.PSCredential($Username, $Password)

        Invoke-Command -ComputerName SRV-DC1 -Credential $Credential -ScriptBlock {
            Add-DhcpServerInDC -DnsName SRV-DC1.pipo.miel -IPAddress 10.0.0.12
        }

# Tests vars
        $Username = "{{ domain_name }}\Administrateur"
        $FilePath = "C:\{{ dc_hostname }}.{{ domain_name }}.txt"
        New-Item -Path $FilePath -ItemType File | Out-Null
        $Username | Out-File -FilePath $FilePath
```

##### Add Cli to domain

```yaml
---
- hosts: wincli
  gather_facts: false
  tasks:
  - ansible.windows.win_domain_membership:
      dns_domain_name: pipo.miel
      hostname: mydomainclient
      domain_admin_user: Administrateur@pipo.miel
      domain_admin_password: Pa$$w0rd
      domain_ou_path: "OU=Computers,DC=pipo,DC=miel"
      state: domain
    register: domain_state
```

```yaml
  - ansible.windows.win_reboot:
    when: domain_state.reboot_required
```

```yaml
  - name: Change the hostname to Cli1
    ansible.windows.win_hostname:
      name: Cli1

  - name: Reboot the machine with all defaults
    ansible.windows.win_reboot:
```
##### Create new VMBR Network in Proxmox

```yaml
Créer un NIC

- hosts: ansible
  gather_facts: false
  tasks:
  - name: Create network interface on Proxmox node 
      shell: |
	      ip link add dev ens34 type veth
	      ip link set ens34 up 
```

```yaml
- hosts: ansible
  gather_facts: false
  tasks:
  - community.general.proxmox_nic:
      api_host: MAS
      api_user: root@pam 
      api_password: Pa$$w0rd 
      interface: net2 
      bridge: vmbr3 
      tag: 1098 
      state: present
```

