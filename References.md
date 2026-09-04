# References

## Ansible Control Node

See [Ansible Control Node](https://docs.ansible.com/projects/ansible/latest/network/getting_started/basic_concepts.html#control-node).

## Ansible Collections

The Ansible Collections and their included custom modules and roles that are showcased.

- [cloudcodger.assorted_apt](https://github.com/cloudcodger/assorted_apt) collection roles.
  - [cloudcodger.assorted_apt.ansible_control_node](https://github.com/cloudcodger/assorted_apt/blob/main/roles/ansible_control_node/README.md)
  - [cloudcodger.assorted_apt.cloud_init_reboot](https://github.com/cloudcodger/assorted_apt/blob/main/roles/cloud_init_reboot/README.md)
  - [cloudcodger.assorted_apt.initial_apt_update](https://github.com/cloudcodger/assorted_apt/blob/main/roles/initial_apt_update/README.md)
  - [cloudcodger.assorted_apt.syncthing_config](https://github.com/cloudcodger/assorted_apt/blob/main/roles/syncthing_config/README.md)
  - [cloudcodger.assorted_apt.syncthing_install](https://github.com/cloudcodger/assorted_apt/blob/main/roles/syncthing_install/README.md)
- [cloudcodger.proxmox_client](https://github.com/cloudcodger/proxmox_client) collection roles.
  - [cloudcodger.proxmox_client.cloud_init](https://github.com/cloudcodger/proxmox_client/blob/main/roles/cloud_init/README.md)
- [cloudcodger.proxmox_openssh](https://github.com/cloudcodger/proxmox_openssh) collection roles.
  - [cloudcodger.proxmox_openssh.datacenter](https://github.com/cloudcodger/proxmox_openssh/blob/main/roles/datacenter/README.md)
- [cloudcodger.proxmox_ve](https://github.com/cloudcodger/proxmox_ve) collection roles.
  - [cloudcodger.proxmox_ve.apt](https://github.com/cloudcodger/proxmox_ve/blob/main/roles/apt/README.md)
  - [cloudcodger.proxmox_ve.authorized_keys](https://github.com/cloudcodger/proxmox_ve/blob/main/roles/authorized_keys/README.md)
  - [cloudcodger.proxmox_ve.cluster](https://github.com/cloudcodger/proxmox_ve/blob/main/roles/cluster/README.md)
  - [cloudcodger.proxmox_ve.upload](https://github.com/cloudcodger/proxmox_ve/blob/main/roles/upload/README.md)

## Cloud-Init Images

[Cloud-init](https://cloudinit.readthedocs.io/en/latest/) is the industry standard multi-distribution method for cross-platform cloud instance initialization. It is supported across all major public cloud providers, provisioning systems for private cloud infrastructure, and bare-metal installations.

[PVE](#pve) includes [Cloud-init support](https://pve.proxmox.com/wiki/Cloud-Init_Support) that requires special [Cloud-Init images](Alerts#cloud-init-images).

## Homebrew

The [Homebrew](https://brew.sh/) package manager.

## Inventory Aliases

There are many ways to define Ansible variables used in playbooks. The `local_aliases.yml` files demonstrate a unique way of creating multiple playbooks that all run on `localhost` but require different values for the same variables. This is done by using aliases.

Notice how `ansible_python_interpreter` has been set to `"{{ ansible_playbook_python }}"` for `localhost` and to `{{ lookup('env', 'VIRTUAL_ENV' ) }}/bin/python"` for `local_pve_remove` (in `lab-miminal`). This shows two different ways to avoid a warning message about the auto selected interpreter when it isn't set. Setting this by referencing the `VIRTUAL_ENV` may not be the cleanest method but was left in here as an option and because it was the first method that was used in creating the showcase.

All of the alias hostnames start with `local_` to emphasize the fact that they really reference `localhost`.

## Inventory Basics

The [How to build your inventory](https://docs.ansible.com/projects/ansible/latest/inventory_guide/intro_inventory.html) page contains the instructions on how to create a basic YAML file that will be called a static inventory file in this Wiki. To differenciate it from the dynamic inventory that uses a [plugin](#inventory-plugin).

## Inventory directory

The [Organizing inventory in a directory](https://docs.ansible.com/projects/ansible/latest/inventory_guide/intro_inventory.html#inventory-directory) describes this setup.

The `group_vars` and `host_vars` often found at the same level as the playbook are located in this directory. As well as dynamic and static inventory files.

## Inventory Plugin

The [community.proxmox.proxmox](https://docs.ansible.com/projects/ansible/latest/collections/community/proxmox/proxmox_inventory.html) dynamically reads the inventory from a [PVE](#pve) server. For a [PVE](#pve) cluster, this generates an inventory for the entire cluster.

## LXC Container Templates

[PVE](#pve) creates LXC containers from [templates](https://pve.proxmox.com/wiki/Linux_Container#pct_supported_distributions). These must already exist on the [PVE](#pve) node on which the CT is being created.

## Multipass

[Canonical Multipass](https://multipass.run/) provides the ability to create an Ubuntu VM on a system running MacOS. It supports other host operating systems, but this showcase only looked at running it on a Mac.

## PVE

[Proxmox Virtual Environment (PVE)](https://www.proxmox.com/en/proxmox-virtual-environment/overview).

## PVE UI

The [PVE UI](https://pve.proxmox.com/wiki/Graphical_User_Interface) is accessed by pointing a browser at the URL https://$YOURIPADDRESS:8006/. Where `$YOURIPADDRESS` is either a hostname, FQDN, or IP address. For example, https://gadget1:8006/ or https://192.168.6.220:8006/.

## VMID Numbering

The showcase repository follows a numbering convention for the static VMIDs defined. For each CT or VM where a VMID is configured, the VMID is determined using the IP address of the guest machine. They all start with `6` (the third octet) followed by a 0 padded three digit number matching the forth octet. For example, the IP `192.168.6.8` becomes VMID `6008` and `192.168.6.61` becomes VMID `6061`. For guest systems that use DHCP, the VMID is set to the next available number (starting at `100`) that [PVE](#pve) finds available.

## VSCodium

The [VSCodium](https://formulae.brew.sh/cask/vscodium) editor was used for this project in order to avoid telemetry data collected by the Microsoft propriatary [Visual Studio Code](https://code.visualstudio.com/). Any editor or integrated development environment (IDE) can be used in its place.

On a Mac, it can be installed using.

```bash
brew install --cask vscodium
```
