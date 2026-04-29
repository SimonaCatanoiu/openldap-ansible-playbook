# Ansible OpenLDAP Playbook

This repository provisions OpenLDAP on Debian/Ubuntu with:

- secure defaults (no anonymous bind, stronger auth policy)
- TLS (`starttls`, `ldaps`, or `none`)
- optional self-signed PKI generation
- provider/consumer replication
- daily backup with retention
- optional LDAP Account Manager access control

## Scope

The OpenLDAP role handles LDAP core configuration and replication.
The Web UI role is managed separately.

## Requirements

- target hosts: Debian/Ubuntu
- SSH user with sudo privileges
- Ansible >= 2.14 on the control node

## Quick Start

1. Configure inventory in `inventories/example/hosts.yml`.
2. Configure variables in `inventories/example/group_vars/all.yml`.
3. Run:

```bash
ansible-playbook site.yml --ask-vault-pass
```

If you are not using Vault yet:

```bash
ansible-playbook site.yml
```

## SSH Access via Bastion/Jump Host

If your LDAP hosts are behind a bastion (jump host), configure Ansible to tunnel through it.

### Setup

Edit your inventory file (e.g., `inventories/example/hosts.yml`) and uncomment the `ansible_ssh_common_args` line on each host:

```yaml
all:
  vars:
    ansible_ssh_private_key_file: ~/.ssh/id_rsa
  children:
    ldap_servers:
      hosts:
        ldap01.testmydom.org:
          ansible_host: <host_ip>
          ansible_user: ubuntu
          ansible_ssh_common_args: '-o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null -o ProxyCommand="ssh -i ~/.ssh/id_rsa -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null -q -W %h:%p <jumphost_user>@<jumphost_ip>"'
          ldap_replication_enabled: true
          ...
```

Replace:
- `<host_ip>` with actual LDAP host IP
- `<jumphost_ip>` with bastion host IP
- `<jumphost_hosst>` with bastion host user
- `~/.ssh/id_rsa` with your SSH key path if different

### Verification

Test the connection from the control node before running the playbook:

```bash
ssh -i ~/.ssh/id_rsa -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null \
  -o "ProxyCommand=ssh -i ~/.ssh/id_rsa -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null -q -W %h:%p <jumphost_user>@<jumpshost_ip>" \
  <host_user>@<host_ip> whoami
```

If successful, run the playbook normally:

```bash
ansible-playbook site.yml --ask-vault-pass
```

## Inventory Example

```yaml
all:
  children:
    ldap_servers:
      hosts:
        ldap01.testmydom.org:
          ansible_host: 10.10.10.20
          ansible_user: ubuntu
          ldap_replication_enabled: true
          ldap_replication_role: provider
          ldap_webui_enabled: true
        ldap02.testmydom.org:
          ansible_host: 10.10.10.21
          ansible_user: ubuntu
          ldap_replication_enabled: true
          ldap_replication_role: consumer
          ldap_replication_rid: "002"
          ldap_webui_enabled: false
```

## Variables You Must Set

At minimum, set these in `inventories/example/group_vars/all.yml`:

- `ldap_domain`
- `ldap_organization`
- `ldap_admin_password`
- `ldap_replication_bind_password` (when replication is enabled)
- `ldap_webui_enabled` (enable/disable UI role per host)
- `ldap_webui_allowed_cidrs` (HTTPS access allowlist for Web UI)

Use Ansible Vault for all passwords in production.

## LDAP Account Manager (Web UI)

The Web UI role deploys LDAP Account Manager (LAM) behind Apache.

Default behavior:

- HTTPS enabled (`ldap_webui_https_enabled: true`)
- HTTP to HTTPS redirect enabled (`ldap_webui_https_redirect: true`)
- LAM exposed under `ldap_webui_path` (default `/lam`)
- access restricted by `ldap_webui_allowed_cidrs` (plus localhost)

Main variables:

```yaml
ldap_webui_enabled: true
ldap_webui_path: /lam
ldap_webui_https_enabled: true
ldap_webui_https_redirect: true
ldap_webui_server_name: "{{ inventory_hostname }}"

# certificate source for Apache HTTPS
# selfsigned: generated on host if missing
# provided: cert/key must already exist on target host paths
ldap_webui_tls_cert_source: selfsigned   # selfsigned | provided
ldap_webui_tls_cert_file: /etc/ssl/certs/apache-selfsigned.crt
ldap_webui_tls_key_file: /etc/ssl/private/apache-selfsigned.key

ldap_webui_allowed_cidrs:
  - 10.10.0.0/16
```

If `ldap_webui_tls_cert_source: provided`, the role validates that both
`ldap_webui_tls_cert_file` and `ldap_webui_tls_key_file` exist on target hosts and fails fast if they are missing.

## Troubleshooting Hidden no_log Output

Some sensitive tasks use `no_log: true`, so failures can appear as `censored`.
For temporary troubleshooting, enable this in your inventory:

```yaml
ldap_debug: true
```

Meaning:

- `ldap_debug`: disables `no_log` masking across playbook tasks that handle sensitive LDAP/WebUI operations, so you can see the real error output.

After troubleshooting, set it back to `false`.

## TLS Configuration

Two primary user-facing variables:

```yaml
ldap_tls_method: "starttls"          # starttls | ldaps | none
ldap_tls_materials_source: selfsigned # provided | selfsigned
```

### TLS Modes

1. `starttls`: LDAP on 389 with TLS upgrade.
2. `ldaps`: LDAP over TLS on 636.
3. `none`: plain LDAP only (dev/test isolated networks).

### Certificate Sources

1. `provided`

Use existing cert/key/CA files, optionally copied by Ansible:

```yaml
ldap_tls_materials_source: provided
ldap_tls_deploy_materials: true
ldap_tls_cert_src: tls/ldap.crt
ldap_tls_key_src: tls/ldap.key
ldap_tls_ca_src: tls/ca-chain.crt
```

If `ldap_tls_deploy_materials: true`, sources are resolved under `roles/openldap/files/`.

2. `selfsigned`

```yaml
ldap_tls_materials_source: selfsigned
ldap_tls_selfsigned_workdir: /etc/ssl/openldap-tls
```

Behavior in `selfsigned` mode:

- generates a shared CA
- generates a per-host server certificate
- performs generation on LDAP servers (not on the control node)
- deploys resulting files to configured TLS paths

## Replication Configuration

Replication uses provider/consumer topology.

Required variables:

```yaml
ldap_replication_enabled: true
ldap_replication_role: provider   # on provider
ldap_replication_role: consumer   # on consumer
ldap_replication_provider_uri: "ldaps://ldap01.testmydom.org:636"
ldap_replication_rid: "002"      # unique per consumer
```

Dedicated replication bind account (recommended and implemented by default):

```yaml
ldap_replication_bind_dn: "cn=replicator,{{ ldap_base_dn }}"
ldap_replication_bind_password: "<strong-password>"
```

Behavior:

- provider loads `syncprov` module and enables overlay
- provider creates replication bind account automatically when missing
- consumer applies `olcSyncrepl` + `olcUpdateRef`
- base DN and default OUs are created only on standalone/provider nodes

## Backup Configuration

Backup is enabled by default on non-consumer nodes.

Relevant variables:

```yaml
ldap_backup_enabled: true
ldap_backup_dir: /var/backups/openldap
ldap_backup_retention_days: 14
ldap_backup_cron_hour: "2"
ldap_backup_cron_minute: "17"
```

## Logging And Logrotate

The role can route `slapd` logs into a dedicated file and apply a dedicated logrotate policy.

Variables:

```yaml
ldap_logging_to_file_enabled: true
ldap_log_file: /var/log/slapd.log
ldap_log_file_owner: syslog
ldap_log_file_group: adm
ldap_log_file_mode: "0640"

ldap_logrotate_enabled: true
ldap_logrotate_frequency: daily
ldap_logrotate_rotate: 14
ldap_logrotate_compress: true
ldap_logrotate_delaycompress: true
```

Behavior:

- deploys rsyslog rule: `/etc/rsyslog.d/30-slapd.conf`
- deploys logrotate policy: `/etc/logrotate.d/slapd`
- keeps retention clear via `ldap_logrotate_rotate`

## OS-Level Operational Helpers

The OpenLDAP role can deploy helper aliases and scripts on every LDAP host.

Variables:

```yaml
ldap_ops_tools_enabled: true
ldap_ops_profile_path: /etc/profile.d/openldap-tools.sh
ldap_replication_check_script_path: /usr/local/sbin/openldap-check-replication.sh
```

After login (or after running `source /etc/profile.d/openldap-tools.sh`), you get common commands:

- `ldap-search-local` / `ldap-add-local` / `ldap-modify-local` / `ldap-delete-local`
- `ldap-cfg-search` / `ldap-cfg-modify` for `cn=config`
- `ldap-log-tail` for recent `slapd` logs
- `ldap-listeners` to verify 389/636 listeners
- `ldap-repl-check` for on-demand replication checks

Helper summary:

```bash
ldap-help
```

### Replication Check Script (No Cron)

The role deploys `openldap-check-replication.sh` and does not schedule it.
Run manually when needed, typically on consumer nodes:

```bash
LDAP_BIND_PASSWORD='your-repl-bind-password' sudo /usr/local/sbin/openldap-check-replication.sh
```

Optional flags:

```bash
/usr/local/sbin/openldap-check-replication.sh --provider-uri ldaps://ldap01.testmydom.org:636
/usr/local/sbin/openldap-check-replication.sh --bind-dn "cn=replicator,dc=example,dc=com"
/usr/local/sbin/openldap-check-replication.sh --help
```

Exit codes:

- `0`: in sync or not applicable (provider informational mode)
- `1`: execution/configuration error
- `2`: replication mismatch detected

## Security Notes

- default hardening disables anonymous bind
- simple bind protection is enforced when TLS is enabled
- avoid replication without TLS in production
- restrict access to 389/636 to only required clients
- send LDAP logs to centralized monitoring/SIEM
