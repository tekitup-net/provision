<p align="center">
  <a href="https://tekitup.net">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/tekitup-net/website/main/docs/logo-dark.png">
      <img src="https://raw.githubusercontent.com/tekitup-net/website/main/docs/logo-light.png" alt="TekitUp" width="240">
    </picture>
  </a>
</p>

<p align="center">
  <b>provision: the service that makes the servers of the members.</b><br>
  A member asks in the <a href="https://panel.tekitup.net">panel</a>. A few seconds later their VM exists in Proxmox,<br>
  with its addresses, its firewall and the system they chose.
</p>

<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/Python-standard%20library%20only-3776AB">
  <img alt="Proxmox VE" src="https://img.shields.io/badge/Proxmox%20VE-API-E57000">
  <img alt="NixOS" src="https://img.shields.io/badge/deployed%20with-NixOS-5277C3">
</p>

<p align="center">
  <a href="#how-it-works">How it works</a> ·
  <a href="#limits">Limits</a> ·
  <a href="#quick-start">Quick start</a> ·
  <a href="#abuse-report">Abuse report</a> ·
  <a href="#documentation">Documentation</a>
</p>

## Why

The panel is on the Internet, so it has no right to create or delete a VM. It only writes what a member asks.
This service, on a machine that nobody reaches from outside, does the work in Proxmox, and checks its own
maximums: they hold even if the panel is stolen.

## What a member gets

| | |
|---|---|
| **A server** | Ubuntu 26.04, Debian 13, AlmaLinux 10 or NixOS 26.11, with the size they want within their quota, and their public SSH keys if they want. |
| **A reinstall** | The VM is erased and made again with the same number, addresses, network card, size and speed. |
| **Another size, a deletion** | The number and the addresses of a deleted VM stay theirs, for their next one. |
| **The rescue mode** | A VM that no longer starts is started from a rescue CD, its disk left as it is, then on its own disk again. See [Proxmox](docs/proxmox.md#the-rescue-system). |
| **A CI runner** | A VM for one runner alone, for a project on GitHub, GitLab, Forgejo or Gitea. See [CI runners](docs/runners.md). |
| **A link** | Two members connect their VMs under "Sharing": each VM can open connections to the IPv6 address of the other. All the other VMs stay isolated from them. A VM made by hand is not in `infra.db`: add the two rules by hand. |

Each person has a quota for all their VMs together: 4 cores, 8 GB of memory and 80 GB of disk. The panel checks it.

## How it works

| | |
|---|---|
| **1. Ask** | The service asks the panel, over SSH, what people want, and waits there until someone asks for something. |
| **2. Reserve** | `infra.db` gives the VM its number and its addresses. They stay with the person for good: an old address always leads to the same person. |
| **3. Make** | The VM is made in Proxmox with the system the member chose. `student-vendor.yaml` is what cloud-init does in it. |
| **4. Isolate** | Each VM gets its firewall, and the group `student-isolation` is checked before each creation. |
| **5. Try again** | A failure is tried again after 1, 2, 4... up to 60 minutes. A VM that is not finished has the tag `provisioning` and is not in the panel. A restart loses nothing. |

> [!IMPORTANT]
> `/var/lib/provision/infra.db` says who has which VM number and addresses. It is the only copy: Proxmox must
> back up this VM. Without it the service does not start, because it would give the same addresses again.

## Limits

The maximums of `provision/settings.py`, whatever the panel asks:

| Setting | Value | What it limits |
|---|---|---|
| `MAX_ERASED` | 20 a day | VMs erased, reinstalled or deleted, for everybody |
| `MAX_ERASED_ONE` | 6 a day | of these, for the VMs of one person: one person cannot use up the day of everybody |
| `MAX_MEMORY` | 380 GB | memory used on the three nodes. Above it only first VMs are made, and the member reads that there is no room: two nodes must be able to run everything while the third one is updated |
| `MAX_SIZE` | 16 cores, 64 GB, 500 GB | one VM |
| `MAX_SERVERS` | 5 | VMs of one person |
| `MAX_EXTRA` | 60 | VMs that are not the first one of a person, for everybody |
| `MAX_LINKS` | 30 | pairs of connected VMs, for everybody |
| `MAX_RUNNERS` | 30 | VMs of CI runners at once |
| `MAX_RESCUED` | 10 | VMs on the rescue system at once |
| `MAX_SEIZED` | 5 | suspended VMs at once, the ones seized by hand included |
| `MAX_ADDED` | 200 a day | new people in the list of members |

## Quick start

```sh
python3 -m unittest          # the whole service, against a fake Proxmox and a fake panel
journalctl -fu provision     # on provision-fr-mlh1: what it does
```

It needs Python 3 and nothing else.

## Where things are

| File | What is in it |
|---|---|
| `provision/` | The service, started with `python3 provision`. Each file is one part of it |
| `provision/settings.py` | What a VM is made of, and the maximums |
| `provision/service.py` | The loop: it asks the panel what people want, does it, and waits for the next one who asks |
| `provision/servers.py`, `runners.py`, `links.py` | What is done for a server, for a CI runner, and for two VMs that talk to each other |
| `provision/machine.py` | One VM in Proxmox, with its firewall |
| `provision/proxmox.py` | The API of Proxmox, and the room left on the nodes |
| `provision/ledger.py` | `infra.db`, with all its SQL |
| `provision/panel.py` | The orders given to the panel over SSH |
| `test_provision.py` | The tests |
| `student-vendor.yaml`, `runner-vendor.yaml` | What cloud-init does in a new VM, and in the VM of a CI runner. Copy them to the snippets of `proxmox-storage` |
| `update-images.sh` | Downloads the systems. Run it on a node of Proxmox each month: a new VM does not upgrade its packages at its first start (`ciupgrade`), so it only has the fixes that its image has |
| `nixos-image.nix`, `student-nixos.nix` | The NixOS image, which nobody publishes, and the `configuration.nix` that the student finds in it. See [The NixOS image](docs/nixos-image.md) |

## Abuse report

The address of a server never goes to somebody else: `infra.db` says whose it is, for good.

```sh
sudo sqlite3 /var/lib/provision/infra.db "SELECT user_id, vmid, assigned_at FROM assignments WHERE '2a0c:b641:891:1::17' IN (ipv4_address, ipv6_address)"
```

| What the report gives | Where to look |
|---|---|
| The address of a server | `infra.db` on provision-fr-mlh1, with the command above |
| A name or a port of the gateway, today | The Gateway tab of the admin pages of the panel |
| Anything in the past, also the address of a CI runner, which goes to the next one | The audit log of the panel, with the command below. It keeps a line for five years, with the address of a deleted account |
| Our shared IPv4 address, 191.96.88.119 (191.96.88.65 until 27 December 2026) | The connections kept on flow-fr-mlh1, for one year |

On panel-fr-mlh1, with the address, the name or the port:

```sh
sudo sqlite3 /var/lib/pve-panel/panel.db "SELECT created_at, action, vmid, detail, (SELECT email FROM users WHERE id = user_id) FROM audit_log WHERE detail LIKE '%2a0c:b641:891:1:%'"
```

To seize the VM, and to give it back: [What an admin does by hand](docs/admin.md).

## Documentation

| | |
|---|---|
| [What an admin does by hand](docs/admin.md) | give more to a person, make a VM again, delete an account, seize a VM and give it back |
| [CI runners](docs/runners.md) | what a runner VM is, and how its token reaches it without going through Proxmox |
| [Proxmox](docs/proxmox.md) | the rights of the service, the group that isolates the VMs, adding a system |
| [The NixOS image](docs/nixos-image.md) | how it is built and tried |

## Deploying

The machine `provision-fr-mlh1` runs one commit of this repository. Its number and its hash are in
`nixos-configurations/provision-fr-mlh1/source.nix` of [`tiu-nix-config`](https://github.com/tekitup-net/tiu-nix-config),
with the service itself (`provision.nix`) and a test that runs it on two machines against the orders of the
panel (`nixos-tests/provision.nix`). After a push here, put the new commit and its hash there: the push of
`tiu-nix-config` is what deploys.
