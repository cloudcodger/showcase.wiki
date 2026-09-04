# Launch a new PVE Cluster

Directions for creating a `lab` [PVE](References#pve) cluster with three nodes named `gadget1`, `gadget2` and `gadget3`.

This assumes a working and configured [Ansible Control Node](Ansible-Control-Node) and that all [prerequisites](Home#prerequisites) have been met.

Steps:

1. [Install PVE](#install-pve)
2. [Update inventory](#update-inventory)
3. [Acquire Images](#acquire-images)
4. [Create SSH key](#create-ssh-key)
5. [Configure SSH access](#configure-ssh-access)
6. [Install Ansible Collections](#ansible-collections)
7. [Run playbook](#run-playbook)

### Objective:

- Configure APT repositories for No-Subscription and update [PVE](References#pve) nodes.
- Configure `authorized_keys` for `root` to include (and remove) desired SSH public keys.
- Configure the nodes into a [PVE](References#pve) cluster named `lab`.
- Upload Cloud-init image files to [PVE](References#pve) nodes.

### Showcased roles

- `cloudcodger.proxmox_ve.apt`
- `cloudcodger.proxmox_ve.authorized_keys`
- `cloudcodger.proxmox_ve.cluster`
- `cloudcodger.proxmox_ve.upload`
- `cloudcodger.proxmox_openssh.datacenter`

The links to [Ansible Collections](References#ansible-collections).

Regarding the [cloudcodger.proxmox_ve.upload](References#ansible-collections) role variables. These have been configured to `lookup` the files that exist with the assumption that all [Cloud-Init image](References#cloud-init-images) end with `.qcow2`, all ISO images end in `.iso` and all [LXC templates](References#lxc-container-templates) end with `.zst`. If you would like to change what gets uploaded, either edit the [`lab-minimal/group_vars/proxmox_hosts.yml`](https://github.com/cloudcodger/showcase/blob/main/lab-minimal/group_vars/proxmox_hosts.yml) file to set specific lists or update the contents of the `files` directory before running the playbook. Keep in mind that this does not remove any files on the [PVE](References#pve) nodes and only uploads new or changed files.

# Install PVE

First install the [PVE](References#pve) software on the machines that will be your lab environment. For experimentation purposes, these could be VMs. Keep track of the `root` password set during the installation process as this will be needed when [configuring SSH access](#configure-ssh-access).

The showcase uses the hostnames of `gadget1`, `gadget2` and `gadget3` for the three [PVE](References#pve) nodes.

# Update Inventory

Make sure the IP addresses in [`lab-minimal/pve.yml`](https://github.com/cloudcodger/showcase/blob/main/lab-minimal/pve.yml) are correct for the [PVE](References#pve) nodes.

# Acquire Images

Download any [cloud-init images](References#cloud-init-images), ISO images and [LXC container templates](References#lxc-container-templates) you want uploaded to the [PVE](References#pve) node during the [Run playbook](#run-playbook) step. These are listed in the `upload_cloud_init_files`, `upload_iso_images` and `upload_lxc_templates` variables respectively.  To simplify things, these are set in the [`lab-minimal/group_vars/proxmox_hosts.yml`](https://github.com/cloudcodger/showcase/blob/main/lab-minimal/group_vars/proxmox_hosts.yml) file, where it looks up the existing files by the extention for each of the types.

The `acquire.yml` playbook will download the images and templates listed in the `loop` values for each task. Update the playbook with the desired items before running it.

This step can be skipped if the desired files already exist in the `files` directory. Make sure you have any files to be uploaded by the `cloudcodger.proxmox_ve.upload` role. This playbook runs on `localhost`, which does not require an inventory. However, this will produce the messages

> [WARNING]: No inventory was parsed, only implicit localhost is available

> [WARNING]: provided hosts list is empty, only localhost is available. Note that the implicit localhost does not match 'all'

Providing an inventory file with `-i` prevents these warning messages. The `local_aliases.yml` from any of the [Inventory directories](References#inventory-directory) can be used for this command.

```bash
ansible-playbook -i basic/local_aliases.yml acquire.yml
```

```bash
ansible-playbook -i lab/local_aliases.yml acquire.yml
```

# Create SSH key

If an `ed25519` type SSH key hasn't been created yet, create one. The file name needs to match the one in [`lab-minimal/group_vars/proxmox_hosts.yml`](https://github.com/cloudcodger/showcase/blob/main/lab-minimal/group_vars/proxmox_hosts.yml). Otherwise the `lookup` will fail.

```bash
ssh-keygen -t ed25519 -N "" -f ~/.ssh/showcase_ed25519
```

The `-N` sets an empty passphrase which is OK for a lab and using one is left up to the reader.

# Configure SSH access

The `known_hosts.yml` playbook, with the [specific inventory file](Alerts#specific-iventory-file) `lab-minimal/pve.yml`, will scan each host and add the SSH `hostkey` to `~/.ssh/known_hosts` file on the [Ansible Control Node](Ansible-Control-Node).

```bash
ansible-playbook -i lab-minimal/pve.yml known_hosts.yml -e group_name=proxmox_hosts
```

Set up passwordless SSH access to the [PVE](References#pve) nodes by configuring an SSH key pair for the `root` user. The recommended method of doing this is to use `ssh-copy-id`. Substitue IP addresses if name resolution isn't configured.

```bash
ssh-copy-id -i ~/.ssh/showcase.pub root@gadget1
```

```bash
ssh-copy-id -i ~/.ssh/showcase.pub root@gadget2
```

```bash
ssh-copy-id -i ~/.ssh/showcase.pub root@gadget3
```

Alternatively, the`pve_authorized_keys.yml` playbook, with the [specific inventory file](Alerts#specific-iventory-file) `lab-minimal/pve.yml`, will add the configured SSH keys. The `-k` will cause Ansible to prompt for the password that was set during the [install](#install-pve). This option was not mentioned in the [PVE Launch Node](#PVE-Launch-Node) page because of a [pmxcfs](Alerts#proxmox-cluster-file-system) limitation.

```bash
ansible-playbook -k -i lab-minimal/pve.yml pve_authorized_keys.yml
```

This entire step could also be skipped by adding `-k --ssh-common-args='-o StrictHostKeyChecking=accept-new'` to the command when [running the playbook](#run-playbook). This option was also not mentioned in the [PVE Launch Node](#PVE-Launch-Node) page because of the [pmxcfs](Alerts#proxmox-cluster-file-system) limitation. As well as the fact that `pve_node.yml` doesn't call the `cloudcodger.proxmox_ve.authorized_keys` role, for the same reason, and would then require the `-k` option with every execution of `ansible-playbook` until you set up passwordless SSH access.

# Ansible Collections

The `pve.yml` playbook requires multiple collections and roles. If not done as part of creating the [Ansible Control Node](Ansible-Control-Node), install them using the `requirements.yml` file.

```bash
ansible-galaxy collection install -r requirements.yml
```

# Run playbook

Run the `pve_cluster.yml` Ansible playbook with the [specific inventory file](Alerts#specific-iventory-file) `lab-minimal/pve.yml`. This must be able to [validate certificates](Alerts#validate-certs) on the [PVE](References#pve) nodes. The [PVE Certificates](PVE-Certificates) page describes one method of configuring them.

```bash
ansible-playbook -i lab-minimal/pve.yml pve_cluster.yml
```

# Playbook Contents

This playbook demonstrates the [showcased roles](#showcased-roles) in two plays. Described here.

## The configure hosts play

The first play runs on each [PVE](References#pve) node in the `proxmox_hosts` group (set in `lab-minimal/pve.yml`) with settings in `lab-minimal/group_vars/proxmox_hosts.yml`.

Roles executed:

- `cloudcodger.proxmox_ve.apt` to:
  - update the APT repositories
  - run `apt dist-upgrade`
  - `reboot` the [PVE](References#pve) node if needed

- `cloudcodger.proxmox_ve.cluster` to:
  - create the [PVE](References#pve) cluster
  - join other [PVE](References#pve) nodes to the cluster

- `cloudcodger.proxmox_ve.authorized_keys` to:
  - update `~/.ssh/authorized_keys` file for the `root` user
  - runs after the cluster role because of the [pmxcfs](Alerts#proxmox-cluster-file-system) limitation

- `cloudcodger.proxmox_ve.upload` to:
  - upload cloud-init images
  - upload ISO images
  - upload template images

## Configure Datacenter play

The second play runs on `local_pve_datacenter` (an alias for `localhost` in `lab-minimal/local_aliases.yml`) with settings in `lab-minimal/host_vars/local_pve_datacenter.yml`.

Role executed:

- The `cloudcodger.proxmox_openssh.datacenter` role will:
  - Create a `.pve_secrets` directory on the control node.
  - Update the `local` storage allowed content, so `images` is included.
  - Create `Administrator` and `Auditor` groups, users, tokens, and permission ACLs. Storing token secrets in the `.pve_secrets` directory.
