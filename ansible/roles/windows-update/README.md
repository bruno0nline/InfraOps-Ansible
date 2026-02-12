# Windows Update Automation

This Ansible Role is used to install **Windows Server updates** (tested on Windows Server 2019) automatically using the `win_updates` module.  
It includes automatic reboot (optional) and generates a local update log on the target server.

<br>

[![Ansible Version](https://img.shields.io/badge/ansible-7.3.0%20+-623CE4.svg?logo=ansible)](https://github.com/ansible/ansible)
[![Author](https://img.shields.io/badge/Developed%20by-Bruno%20Mendes%20Augusto-blue)](https://github.com/seu-usuario)<br>

---

## Requirements

* Ansible 7.3.0+
* Control node with `pywinrm` installed:

```bash
pip install pywinrm
WinRM enabled and configured on the target Windows hosts.

Target OS:
Windows Server 2016

Windows Server 2019 ✅ (tested)

Windows Server 2022


Role Variables
--------------

These variables are defined in defaults/main.yml and can be overridden:

win_update_categories:
  - SecurityUpdates
  - CriticalUpdates

win_update_reboot: true

You can override them in the playbook or via extra-vars (-e) if needed.

Templates
------------

This role uses a template to generate a log file with applied updates.

📝 File generated: C:\temp\ansible\update\ansible-update-log.txt
📄 Template file: templates/update_log.txt.j2

Sample log content:

Atualizações aplicadas em 2025-03-26 - 10:22:00
Host: winserver01
Atualizações:
- KB5053596: 2025-03 Cumulative Update for Windows Server 2019
Reiniciado: True

Dependencies
------------

[]

Example Playbook
----------------

- name: Atualizar servidores Windows
  hosts: windows
  gather_facts: no
  roles:
    - role: windows-update
      vars:
        win_update_categories:
          - SecurityUpdates
        win_update_reboot: true

Or use tags to organize multiple roles in your main playbook:

- name: Main Playbook
  hosts: windows
  gather_facts: no
  roles:
    - { role: windows-update, tags: ["windows-update"] }

Then run it with:

ansible-playbook -i inventory/hosts main.yml --tags windows-update

License
-------

BSD This module is licensed under the MIT License.
Please see the LICENSE file for full details.

Author Information
------------------

Bruno Mendes Augusto
Especialista em Infraestrutura, Cloud AWS, Automação e Ansible.
📍 Ibirité – MG 🇧🇷
🔗 GitHub: https://github.com/seu-usuario
🔗 LinkedIn: https://linkedin.com/in/seu-usuario
