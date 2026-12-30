# What an admin does by hand

infra.db says whose VM it is. In Proxmox, a VM is named after its number, `vps-1051`, and its tag says the same as infra.db,
`owner-first.last`: keep this tag, without it nothing changes this VM any more. The VMs made before 26 December 2026 keep
their long name until they are reinstalled.

The list of the members is kept in the admin pages of the panel, tab "Members": paste many addresses at once, or
"Approve" a person who signed in and is not in it. provision reads it, takes 200 new people a day at most, and keeps
a copy in infra.db for the time the panel does not answer, or answers an empty list.

- **Give more to a person:** in the admin pages of the panel, "Limits" of the person, "Quota". They choose the rest. The
  second VM is "address 2" in infra.db. The speed of the disk and of the network of a VM is
  changed in Proxmox, and a reinstall keeps it.
- **Make a VM again:** delete it in Proxmox, then in the admin pages of the panel (it shows "deleted in
  Proxmox") set its customer to "Not assigned". The student chooses the system and the size of a new one, with the
  same number and addresses. A student can do the same with "Delete server".
- **Delete it for good:** first remove the student from the list, then do the same.
- **Delete a whole account:** in the admin pages of the panel, Customers, "Delete". The panel deletes nothing itself: it
  asks this service for each server and each CI runner, also of somebody who is not in the list any more, and the
  account goes when they are gone. A suspended server, one made by hand or one that is being reinstalled stops it
  before anything is deleted, and the panel says which. If this service does not answer in ten minutes the panel says
  so, and "Delete" again goes on.
- **Find whose an address was, for an abuse report:** see [Abuse report](../README.md#abuse-report).
- **Seize a VM, for an abuse report:** in the admin pages of the panel, Servers, click "Suspend". Its owner is blocked at
  once, and this service stops the VM, gives it the tag `seizure`, sets Protection to Yes and Start at boot to No (by hand
  in Proxmox: the same four things). The panel shows it as "Suspended" to its owner, who can do nothing with it and gets no
  other one. An admin can still change it in Proxmox, and start it to look at it.
- **Give it back:** first "Lift suspension" in the panel, then in Proxmox remove the tag and set Protection to No. In this
  order: while it is suspended in the panel, this service seizes it again. The panel alone cannot give a VM back, so that
  someone who steals it cannot either. This service refuses to seize a VM when 5 have the tag already (`MAX_SEIZED`), the ones seized by hand included.
- **Block a student and keep the VM:** remove them from the list, set the customer to "Not assigned", stop the VM.

Do not use "Delete server" in the admin pages: the panel has no right to delete, so it stops the VM and then fails.

[Back to the README](../README.md)
