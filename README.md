## lighthouse-role

This role installs and configures Lighthouse as a static web application served by Nginx.
### Requirements
- Ansible
- Linux host
- Package manager support for `nginx` and `unzip`
- Root privileges for package installation and Nginx configuration
### Role Variables
All variables that can be overridden are stored in `defaults/main.yml`.

| Name | Default Value | Description |
|------|---------------|-------------|
| lighthouse_url | https://github.com/VKCOM/lighthouse/archive/refs/heads/master.zip | URL of the Lighthouse archive. |
| lighthouse_dir | /usr/share/nginx/html/lighthouse | Directory where Lighthouse files will be deployed. |
| lighthouse_nginx_config | /etc/nginx/conf.d/lighthouse.conf | Path to the Nginx config file for Lighthouse. |
### Dependencies
No dependencies.
### Example Playbook

```yaml
- name: Install Lighthouse
  hosts: lighthouse
  become: true
  roles:
    - role: /home/vboxuser/ansible/lighthouse-role
```
### Notes
This role deploys Lighthouse as static files and serves them with Nginx.
### License
Not specified.
### Author Information Role author:
Artur P1rozhkov