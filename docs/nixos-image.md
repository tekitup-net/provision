# The NixOS image

NixOS publishes no image that reads cloud-init, so we build ours, on a computer with Nix and KVM:

    nix-build nixos-image.nix
    scp result/nixos.qcow2 root@NODE:/mnt/pve/proxmox-storage/import/nixos-26.11.qcow2

It follows nothing of `student-vendor.yaml`, which is written for the other systems: the user `student`, the
session on the console, the text shown at sign-in, and the guest agent that only starts when cloud-init has
finished, are in `student-nixos.nix`. Keep that text the same as in `student-vendor.yaml`.

To try an image before it replaces the one in use, start it with QEMU and a disk named `cidata` that holds
`user-data`, `meta-data`, `network-config` and `vendor-data`, as Proxmox makes them.

[Back to the README](../README.md)
