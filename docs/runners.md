# CI runners

In the panel, under "CI runners", a member gives the address and the registration token of their project on GitHub,
GitLab, Forgejo or Gitea. This service makes a VM for this runner alone: Debian 13, 2 cores, 4 GB, 30 GB, the tag
`runner` and the tag of its owner, the same firewall as a server. Nobody signs in to it: it has no key and no
console session. A job runs any code, as root with Docker, so a runner is never shared between two people.

At its first start the VM downloads `runner-setup.sh` from the panel and asks it what to run. The panel knows the VM by
its IPv6 address, which the firewall of Proxmox does not let another VM take, and gives the token to this address only,
until the runner says that it is online or that it failed. So the token never goes through Proxmox, and this service
never sees it. The script is in the panel (`web/customer/runner-setup.sh`): a push changes it.

A runner is not a server: it does not count in the quota, and each person has a number of runners that an admin sets
under "Limits" (0 at first: the service is closed for a person until an admin opens it). Here: at most 30 runner VMs at once (`MAX_RUNNERS`), none above 380 GB of memory used
(`MAX_MEMORY`), and a deleted runner counts in `MAX_ERASED`. Its number and its addresses go to the next VM: in
`infra.db` its name is `runner-N`, the number that the panel gave it, and the line is deleted with the VM.

[Back to the README](../README.md)
