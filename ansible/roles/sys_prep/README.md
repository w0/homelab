# Role Name

Prepare systems for use in my homelab.

## Example Playbook

Including an example of how to use your role (for instance, with variables passed in as parameters) is always nice for users too:

    - hosts: servers
      roles:
        - role: sys_prep
          vars:
            sys_prep_packages:
            - curl
            - nfs-common
            - open-iscsi

            sys_prep_authorized_keys:
            - your_ssh_pub_key

            sys_prep_services:
            - iscsid
