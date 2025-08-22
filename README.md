# Oracle 19c Installation on OpenShift Virtualization 4.19

This repository automates the installation of Oracle 19c on a RHEL 9 VM running inside OpenShift Virtualization 4.19.

## Prerequisites
- OpenShift 4.19+ with CNV enabled
- RHEL 9 ISO and VM prepared
- Oracle 19c binaries (LINUX.X64_193000_db_home.zip placed under `files/`)

## Usage
```bash
ansible-playbook playbooks/prepare_os.yml
ansible-playbook playbooks/install_oracle.yml
ansible-playbook playbooks/create_database.yml
```

## Notes
- Update `inventory.ini` with your VM IP/hostname.
- Place the Oracle 19c zip file manually under `files/`.
