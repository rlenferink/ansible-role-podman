# podman Ansible role

This role describes podman related tasks that are managed via Ansible.

## Role variables

* `container_registry_credentials`: Credentials to store in `~/.docker/config.json` (default = `{}`).
* `podman_users`: Users for which the podman functionality (e.g. podman-socket) will be enabled (default = `[]`).
* `podman_install_podman_docker`: Install the podman-docker package (default = `false`).
* `podman_install_compose`: Install the podman-compose package (default = `false`).

In addition to the above variables, variables ending in `__podman_users` will be merged.

See the [`defaults/main.yml`](./defaults/main.yml) for a more extensive description per variable.

## Examples

```yaml
# ansible/host_vars/node1/podman.yml
node1__podman_users:
  - podman
```
