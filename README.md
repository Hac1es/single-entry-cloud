# Cloud Provisioning Playbook

Provision AWS EC2 or OpenStack Nova instances with one simple Ansible command and consistent inputs.

Demo: [Link](https://drive.google.com/file/d/1t8E_5B0g0WazCEzAtNvvUPTjRtanrsCZ/view?usp=drive_link)

## Overview

- Inputs: `platform` (`aws`|`openstack`) and `flavor` (`small`|`medium`|`large`).
- Defaults live in `group_vars/all.yml` (images, flavors, network, security groups, keys).
- Single entrypoint: `site.yml` selects the right role per platform.

## Install

```bash
python -m venv .venv
. .venv/bin/activate
pip install ansible
ansible-galaxy collection install -r requirements.yml
```

## Configure

- AWS: set env vars or `aws configure` (optionally `AWS_PROFILE`).
- OpenStack: `source ./admin-openrc.sh` (WSL/Git Bash on Windows recommended).

## Run

- AWS (small):
  ```bash
  ansible-playbook site.yml -i localhost, -c local -e "platform=aws flavor=small"
  ```
- OpenStack (medium):
  ```bash
  source ./admin-openrc.sh
  ansible-playbook site.yml -i localhost, -c local -e "platform=openstack flavor=medium"
  ```
- Overrides & verbosity:

  ```bash
  ansible-playbook site.yml -i localhost, -c local -e "platform=aws flavor=large aws.region=us-west-2" -vvv

  ansible-playbook site.yml -i localhost, -c local -e "platform=openstack flavor=small openstack.key_name=mykey"
  ```

## Folder Structure

```
Provisioning_Playbook/
├─ admin-openrc.sh
├─ ansible.cfg
├─ requirements.yml
├─ site.yml
├─ group_vars/
│  └─ all.yml
└─ roles/
   ├─ ec2.yml
   └─ nova.yml
```
