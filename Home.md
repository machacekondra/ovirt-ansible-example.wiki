Welcome to the ovirt-ansible-example wiki!

This wiki will will go through playbooks created in this repository and explain how to setup environment.

# Requirements
Since oVirt Ansible modules are not yet part of the offical Ansible modules. We host them in this repository in _library_ directory. These modules needs some helper utilities, which will be part of the Ansible as well in near future, but for now, we need to use these helper utilities from external upstream library called [ovirt-ansible](https://pypi.python.org/pypi/ovirt-ansible). So before using the modules please install this library as follows:

```bash
$ pip install ovirt-ansible
``` 

Once our utilities will be part of the Ansible project, this step won't be needed. To check current status see [this](https://github.com/ansible/ansible/pull/17364) PR.

# Environment preparation
First we need to clone the git repository:
```bash
$ git clone git@github.com:machacekondra/ovirt-ansible-example.git
```

## Examples structure
```
├── inventory
│   └── hosts
├── library
│   ├── ovirt_auth.py
│   ├── ovirt_clusters.py
│   ├── ovirt_datacenters.py
│   ├── ovirt_groups.py
│   ├── ovirt_hosts.py
│   ├── ovirt_networks.py
│   ├── ovirt_nics.py
│   ├── ovirt_permissions.py
│   ├── ovirt_snapshots.py
│   ├── ovirt_storage_domains.py
│   ├── ovirt_templates.py
│   └── ovirt_users.py
├── playbooks
│   ├── destroy_demo.yml
│   ├── library -> ../library
│   ├── ovirt_password.yml
│   └── setup_demo.yml
```

Examples structure may be familiar to you if you ever run any Ansible examples. The _library_ directory contains all oVirt modules, which we will be using. _inventory_ directory contains _hosts_ file, which we will be using as our static inventory file. And finally _playbooks_ directory, this directory contains our example playbooks.

## Modules documentation
Modules documentation is rebuild with every commit to this repository and can be found [here](http://ovirt-ansible-modules.readthedocs.io/en/latest/_modules/list_of_All_modules.html)

# oVirt Playbooks guide
This paragraph will finally go you through the playbooks and what they does.

## Create vault with oVirt password
First we need to create vault with oVirt user password, so we don't use this password in plaintext. There is tool which make it easy for your, just enter this command:
```bash
$ ansible-vault create  ovirt_password.yml
```
This will fire up your editor. Create there _password_ variable with password of your _admin@internal_ user:
```yaml
password: MySuperPasswordOfAdminAtInternal
```
Next it will ask your for a vault password and then it creates _ovirt_password.yml_ file, with your vault.

## Modify _inventory/hosts_
Now you need to modify _inventory/hosts_ file, to reflect your needs.

_ovirt_ section is the name of the group the hosts that will be used to execute the playbook. In my case I use local machine. _ovirt:vars_ section defines variable used in the playbook, you have to mainly change the _URL_ to URL of your oVirt.
```
[ovirt]
localhost ansible_connection=local ansible_user=root

[ovirt:vars]
url=https://ondra.local/ovirt-engine/api
ca_file=/etc/pki/ovirt-engine/ca.pem
```

## Playbook _setup_demo.yml_
This playbook contains tasks which will setup the oVirt environment, assuming that you have already your oVirt installed.

First line of playbook is yaml magic. Second line describes what the playbook does. The third line specifies the hosts which will be used. For the oVirt deployment it must be a host which has `ovirt-anisble` library installed and must reach the oVirt machine.
```yaml
---
- name: Setup oVirt environment
  hosts: ovirt
```

First task will include our password of the oVirt API user and stores it in _password_ variable.
```yaml
- name: Include oVirt password
  no_log: true
  include_vars: ovirt_password.yml
```

Second task will obtain the SSO token using _ovirt_auth_ module using varibales which we degined in _inventory/hosts__ file. The SSO token will be revoked at the always at the end, even if some playbook will fail. As we are using Ansible _block_ feature. The _ovirt_auth_ module will create an _ovirt_auth_ fact, which contain the SSO token, which we will be using later on in all modules. See [_ovirt_auth_](http://ovirt-ansible-modules.readthedocs.io/en/latest/_modules/ovirt_auth_module.html) module documentation for more information.
```yaml
- block
    - name: Obtain SSO token
      no_log: true
      ovirt_auth:
        url: "{{ url }}"
        username: "{{ username }}"
        password: "{{ password }}"
        ca_file: "{{ ca_file }}"
    ...another tasks...
  always:
    - name: Revoke the SSO token
      ovirt_auth:
        state: absent
        ovirt_auth: "{{ ovirt_auth }}"
```

### Execute the playbook
To execute the playbook run following command from the cloned repository directory:
```bash
$ ansible-playbook -i inventory/hosts playbooks/setup_demo.yml --ask-vault-pass
Vault password: 

PLAY [Setup oVirt environment] *************************************************

TASK [setup] *******************************************************************
ok: [localhost]

TASK [Include oVirt password] **************************************************
ok: [localhost]
.....
```
It will ask you for the password of the vault and then execute the playbook. The output will look 