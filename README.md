# Root SSH authorized keys

Manage root's SSH public keys on hosts where root's home is `/root`.
The role enforces `root:root` ownership, mode `0700` on `/root/.ssh` and
`0600` on an existing `authorized_keys` file, even when no keys change.

## Setup

Place this repository under `roles/ansible_roles_authorized_keys`.
From the playbook directory, install the collection on the Ansible controller.

```sh
ansible-galaxy collection install -r roles/ansible_roles_authorized_keys/requirements.yml
```

Managed hosts need root privileges and OpenSSH's `ssh-keygen` in PATH
to validate keys in both modes. Store public keys on the controller.
Each file must contain at least one public key, with one key per line.
The role ignores blank lines and comments during validation.

## Add keys

Save this example as `site.yml` and put the public keys in `files/`
beside it. Replace `servers` with your inventory group.

```yaml
- hosts: servers
  become: true
  roles:
    - role: ansible_roles_authorized_keys
      enabled_keys:
        - "{{ playbook_dir }}/files/admin.pub"
        - "{{ playbook_dir }}/files/backup.pub"
```

By default, `ssh_reset: false` preserves unrelated keys.
The default `enabled_keys: []` leaves key contents untouched and skips
creating a missing key file. Directory and existing file permissions still apply.

## Replace the key set

**Reset removes unlisted keys**, including the connection key if omitted.
Include every key you need, keep a recovery session open and verify a new
login before closing it. A valid fingerprint alone cannot confirm login access.

Preview the reset on one host, then apply it after reviewing the diff.

```sh
ansible-playbook site.yml --limit server1 --tags public-sshkeys -e ssh_reset=true --check --diff
ansible-playbook site.yml --limit server1 --tags public-sshkeys -e ssh_reset=true
```

Reset rejects an empty list. In either mode, missing, empty or comment-only
files and entries rejected by `ssh-keygen -lf -` stop the run before key
installation. Validation also runs in check mode.
