# Proxmox: rights, isolation, systems, rescue

## Rights

It sees everything, and only changes the VMs of the pool `customers`. On a node:

    pveum role add Provision --privs "Pool.Audit VM.Allocate VM.Audit VM.PowerMgmt VM.Config.CDROM VM.Config.CPU VM.Config.Cloudinit VM.Config.Disk VM.Config.HWType VM.Config.Memory VM.Config.Network VM.Config.Options"
    pveum role add ProvisionStorage --privs "Datastore.AllocateSpace Datastore.Audit"
    pveum role add ProvisionNetwork --privs "SDN.Use"
    pveum user add provision@pve
    pveum acl modify / --users provision@pve --roles PVEAuditor
    pveum acl modify /pool/customers --users provision@pve --roles Provision
    pveum acl modify /storage/proxmox-storage --users provision@pve --roles ProvisionStorage
    pveum acl modify /sdn/zones/localnetwork/vmbr0/4020 --users provision@pve --roles ProvisionNetwork
    pveum user token add provision@pve provision --privsep 0

The group that isolates the students, checked before each creation. The neighbour discovery of IPv6
is accepted before these rules, so the gateway stays reachable:

    G=/cluster/firewall/groups
    pvesh create $G --group student-isolation
    pvesh create $G/student-isolation --type out --action DROP --enable 1 --dest 10.0.0.0/8,172.16.0.0/12,192.168.0.0/16,100.64.0.0/10,169.254.0.0/16
    pvesh create $G/student-isolation --type out --action DROP --enable 1 --dest 2a0c:b641:891:1::/64,fe80::/10

## Adding a system

The same name goes in `update-images.sh`, in `SYSTEMS` of `provision/settings.py`, and in `SYSTEMS` of the
panel, <https://github.com/tekitup-net/pve-panel>. Start it once before offering it.

## The rescue system

A member whose VM no longer starts asks for the rescue mode in the panel. The VM then starts from a CD,
[SystemRescue](https://www.system-rescue.org), with its disk left as it is, and shows a screen in the place of its
serial port. Back to normal, it has its boot order and its serial port again. Nothing is needed inside the VM.

The CD is one file, `proxmox-storage:iso/systemrescue.iso`. To put it there, or to replace it with a newer one: in
Proxmox, storage `proxmox-storage`, "ISO Images", "Download from URL", with the address and the SHA-256 that the
download page of SystemRescue gives, and `systemrescue.iso` as the file name. The storage must have "ISO image" among
its contents. Try it once on a VM of yours before telling the members.

[Back to the README](../README.md)
