# Ansible Role: Rsync server


[![Actions Status](https://github.com/bulch/ansible-role-rsync-server/actions/workflows/ci.yml/badge.svg)](https://github.com/bulch/ansible-role-rsync-server/actions) [![Actions Status](https://github.com/bulch/ansible-role-rsync-server/actions/workflows/release-github.yml/badge.svg)](https://github.com/bulch/ansible-role-rsync-server/actions)

[![Ansible Role](https://img.shields.io/ansible/role/61117?style=for-the-badge)](https://galaxy.ansible.com/bulch/rsync_server/) [![Ansible Role Downloaded](https://img.shields.io/ansible/role/d/61117?style=for-the-badge)](https://galaxy.ansible.com/bulch/rsync_server/)

Setup rsync as a server.

## Requirements

None.

## Supported platforms

- Ubuntu 22.04 (jammy)
- Ubuntu 24.04 (noble)
- Ubuntu 26.04 (resolute)


## Role install

```bash
ansible-galaxy role install bulch.rsync_server
```

## Role Variables

Default variables in file [defaults/main.yml](defaults/main.yml)

```yaml
---
# defaults file for rsync_server
rsync_config_file: "/etc/rsyncd.conf"
rsync_config_port: 873
rsync_server_timeout: 300
rsync_server_max_connections: 2
rsync_packages:
  - rsync
rsync_config_manage: []
```


## Example Playbook

```yaml
---
- name: Example Playbook
  hosts: all
  strategy: debug
  become: yes
  pre_tasks:
    - name: Update apt cache.
      apt: update_cache=yes cache_valid_time=600
      when: ansible_os_family == 'Debian'
      changed_when: false
  vars_files:
    - vars/secrets.yml
  roles:
    - rsync_server
  vars:
    rsync_config_manage:
      - name: "example-storage"
        configs:
          comment: "Example storage"
          path: "/var/www/example-storage"
          hosts_allow: ["*"]
        secrets:
          user: "{{ my_secret_rsync_user }}"
          password: "{{ my_secret_rsync_password }}"
```

Optional per-share keys:

- `configs`: `path`, `comment`, `hosts_allow`, `excludes`, `readonly`, `list`, `chroot`, `uid`, `gid`, `owner`, `group`, `mode`
- `secrets`: `user`, `password`, `filepath`, `owner`, `group`, `mode`

Rsync list for test

```bash
RSYNC_PASSWORD=068tg5jLVv4 rsync --list-only rsync://9D0EeojsHCU@localhost:873/example-storage
```

## License

MIT

## Author Information

This role was created in 2022 by [bulch](https://bulch.ru), <bulch@bulch.ru>
