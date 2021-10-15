Instructions for setting up quicktill to run locally on Ubuntu 20.04

# Before starting

Recommendations:

* Find the MAC address of the new system and set up DNS, DHCP etc. so that it will have a name and static IP address

# Install Ubuntu

1. Run the "legacy" server installer (`ubuntu-20.04.1-legacy-server-amd64.iso`)
2. Install the server system ("Install Ubuntu Server" at the GRUB menu)
3. First user account should *not* be the till account; suggest the person who will be administering the till. (Will have full `sudo` access.)
4. Suggest you choose "Guided — use entire disk" in the partitioner
5. "Install security updates automatically" is probably a good idea
6. Choose "PostgreSQL database" and "OpenSSH server" in the software selection popup. If a label printer will be connected locally, choose "Print server" as well.
7. Boot the new system; you should get a login prompt very quickly. Log in using the user account you created during installation.
8. You may want to set a root password using `sudo passwd`, for logging in as root directly / via `su`
9. If upgrating, import ssh host keys from `/etc/ssh_host_*` from the old system
10. Update packages using `apt-get update`, `apt-get dist-upgrade` and `apt-get --purge autoremove` as root
11. Reboot
12. I recommend the rest of the installation be done over ssh from another system, for the convenience of cut-and-paste from your web browser!
