Instructions for setting up a quicktill server.

This configuration has the database running on a server, which
provides network boot services to till terminals over a private
network. Although quicktill is installed on the server and can be
started in terminal mode from the command line for testing, the server
doesn't act as a till itself.

These instructions are based on Debian bookworm (or the corresponding
release of Raspberry Pi OS Lite) but should be possible to adapt for
other operating systems if required.

Server hardware requirements:

* Any computer or VM, ideally with at least 4Gb RAM
* One or two real or virtual Ethernet interfaces
* Reliable storage (*don't* use a SD card with a Raspberry! Use SSD or NVMe)

Client hardware requirements:

* amd64 PC or arm64 Raspberry
* Tested with an ACR-122U or ACR-1252U NFC reader; should also work with other CCID-compatible readers although the instructions for turning off the "beep" may be different.
* Assumes you have a touchscreen connected, although could also work with a matrix keyboard or a keyboard/mouse combo.
* Assumes an Epson TM-T20, Epson TM-U220 or Aures ODP-333 receipt printer. Other receipt printers may also work.

Network requirements:

* If the server has a single Ethernet port, a VLAN for the clients tagged on the server port of the switch and native on the client ports
* If the server has multiple Ethernet ports, just a network switch for the clients connected to one of the ports

# Before starting

Recommendations:

* Find the MAC address of the new system and set up DNS, DHCP etc. so that it will have a name and static IP address

# Install the OS

Outside the scope of these instructions!

After the installation you should end up with a user account and also
root access either through `su` or `sudo`. We'll be creating an
additional user account for the till, so don't call the initial
account "till"!

Some editing of configuration files will be required, so install your
editor of choice. (`apt-get --no-install-recommends install emacs-nox`
for me.)

# Set up networking

We will be using systemd-networkd for network configuration, and
nftables for firewalling and NAT. If this isn't the default on your OS
(which is likely — on plain Debian it's ifupdown and on Raspberry Pi
OS or Ubuntu it's NetworkManager) then put the systemd-networkd
configuration files in place, enable and start systemd-networkd and
nftables, uninstall the default network configuration package and
reboot.

You need some private RFC1918 address space for the till client
network. I've arbitrarily picked
[172.31.172.0/24](https://www.chiark.greenend.org.uk/ucgi/~ijackson/cam-grin?id=810c9d6ada648a10)
for these instructions; you could pick another range but you would
have to make this change in all the configuration files that mention
it. As long as it doesn't conflict with any other RFC1918 address
space your site uses, you should be fine.

## systemd-networkd configuration

You need two configuration files for systemd-networkd if you have two
network interfaces. If you only have one network interface you need a
third file as well, to set up the VLAN interface. These files all go
in `/etc/systemd/network`.

The local network configuration file is very simple. Substitute your
network interface name for `enp1s0` as required. We call this file
`10-local.network`:

```
[Match]
Name=enp1s0

[Link]
RequiredForOnline=yes

[Network]
Description=Pub local network
DHCP=yes
```

(If your network interface is called `eth0` or similar [eg. on
Raspberry] then systemd-networkd will whinge that it is a potentially
unpredictable interface name. That's ok, as long as it is the only
ethernet interface. If it isn't, you can match the interface in a
different way [eg. by MAC address] and/or also give it a stable name;
[see the systemd-networkd manual for
details](https://www.freedesktop.org/software/systemd/man/latest/systemd-networkd.html).)

If you have a single ethernet port and are using a tagged VLAN for the
till client network, you need another configuration file to set up the
VLAN interface. This is `10-tills.netdev`; substitute the VLAN ID you
have chosen in the VLAN section:

```
[NetDev]
Name=tills
Kind=vlan

[VLAN]
Id=3
```

You will also need to add a line to the Network section of
`10-local.network` to attach the VLAN:

```
[Network]
...
VLAN=tills
```

The till client network configuration file is slightly more
involved. Again, substitute the client network interface name for
`enp2s0` as required; if using a VLAN then use interface name
`tills`. This is `10-tills.network`:

```
[Match]
Name=enp2s0

[Link]
RequiredForOnline=yes
ActivationPolicy=always-up

[Network]
Description=Tills network
DHCP=no
Address=172.31.172.1/24
Address=172.31.172.2/24
IPForward=ipv4
IPv6AcceptRA=false
LinkLocalAddressing=no
ConfigureWithoutCarrier=yes
IgnoreCarrierLoss=yes
```

## nftables configuration

We need a simple nftables configuration to enable NAT for the till
client network (if required — if the tills don't need to contact any
external services you can omit this).

This goes in `/etc/nftables.conf`, and you will need to substitute
network interface names if you changed them above:

```
#!/usr/sbin/nft -f

flush ruleset

# Combined IPv4 and IPv6
table inet filter {
    chain input {
        type filter hook input priority filter; policy drop;
	ct state invalid drop
	ct state {established, related} accept
	# Drop connections to loopback not coming from loopback
	iif != lo ip daddr 127.0.0.1/8 drop
	# Accept loopback
	iif lo accept
	# Accept these on all interfaces
	ip protocol icmp accept
	meta l4proto ipv6-icmp accept
	tcp dport { 22, 80, 443 } accept
	# Accept everything from the tills network
	iif enp2s0 accept
	# Reject everything else politely
	reject with icmp type admin-prohibited
    }
    chain forward {
        type filter hook forward priority filter; policy drop;
	# Only forward from/to the tills network
	ip saddr 172.31.172.0/24 accept
	ip daddr 172.31.172.0/24 accept
    }
    chain output {
        type filter hook output priority filter; policy accept;
    }
}

# IPv4 NAT for tills network, outputting to the network on enp1s0
table nat {
    chain prerouting {
        type nat hook prerouting priority filter; policy accept;
    }

    chain postrouting {
        type nat hook postrouting priority srcnat; policy accept;
	ip saddr 172.31.172.0/24 oifname "enp1s0" masquerade
    }
}
```

If you need to open ports for any reason, you can add to the input
chain, for example:

```
	# Accept database connections from ur.i.individualpubs.co.uk
	tcp dport 5432 ip saddr 172.30.53.129/32 accept
```

## Activate configuration and reboot

After creating all these files, enable systemd-network and nftables,
uninstall or deactivate the default network configuration package, and
reboot:

```
root@till:~# systemctl enable systemd-networkd
[lots of output]
root@till:~# systemctl enable nftables
[a bit of output]
root@till:~# systemctl start systemd-networkd
root@till:~# apt-get --purge remove network-manager modemmanager ifupdown
root@till:~# reboot
```

When you log in again, you can check everything is ok by running
`networkctl`. For example, on a Raspberry with a VLAN configuration:

```
sde@till:~ $ networkctl
IDX LINK  TYPE     OPERATIONAL SETUP     
  1 lo    loopback carrier     unmanaged
  2 eth0  ether    routable    configured
  3 tills vlan     routable    configured
  4 wlan0 wlan     off         unmanaged

4 links listed.
```

You can check that the nftables ruleset has been loaded by running
`nft list ruleset`:

```
root@till:/home/sde# nft list ruleset
table inet filter {
	chain input {
		type filter hook input priority filter; policy drop;
		ct state invalid drop
[etc.]
```

If `nft list ruleset` does not output the rules you put in
`/etc/nftables.conf` then you can find out what the problem is by
running `journalctl -xeu nftables.service` and once you have fixed it,
you can try again by running `systemctl start nftables.service`.

# Add the quicktill repository

Put the following in `/etc/apt/trusted.gpg.d/quicktill-repo.asc`:

```
-----BEGIN PGP PUBLIC KEY BLOCK-----

mQGNBF+1RAABDADf1ShTPOBMZCocpniMNTgBkEoktMrQTp6m6cTx+jyfl8Tt7/k3
PE1mOeFF5a6Cfkz5xIbE/05x8V9+ix2qOj3Z/g6WpHBhCWEkB6Sfx2s8G5rSGJin
ip2MO3ieYpwbrRVT5BkL12zb4+mZ45UqywrRBoJGii60jcFQu/cG0qAC6pRsxgXg
IPSo1wqgl6RAr6Q/6j4wDv/B0EOPkxexjLP08SHbGBIbaqkMyGinC9ztWt2HnLu6
pTJDfSXX1zxv88rABEp9n2P99oo7h476AbG6TGmkSqCDRzcFV0ELpUvZ7eV1SNRH
eSW74QcKuJXx+SWnbb7gVKWlnhxvWOhCoE0U1/iCUnbDimS/wmyBPmMRq/tlfuW4
ANeHaneo02QFpSlSN4LctHOnh0pur/v0TUnfzyyybUSw0+j/E8tIcINOJAd4Q5Ca
zoIFtwuNUbsaGarkPoifL+IZfymDVwCMdoU1y+VZ/OdJ8tXNv+K4749M4TAQh4Nz
gtLFXclvdTnh9G0AEQEAAbQ4UXVpY2t0aWxsIHJlcG9zaXRvcnkgc2lnbmluZyBr
ZXkgPHN0ZXZlQGFzc29ydGVkLm9yZy51az6JAdQEEwEKAD4WIQTKFvDXC5y5b3+W
R502+MldnVZUvgUCX7VEAAIbAwUJEswDAAULCQgHAwUVCgkICwUWAwIBAAIeAQIX
gAAKCRA2+MldnVZUvgbfC/wN/Y2+6dvFxIGSbjJka3/jkXdckGjvmYabZMNeSD2a
C5lV5MLfDj5QsGVTznNNR7YuwZJswRK2LJEUsEzs9v7lFRxyVbYRb8nZviv3SqAV
adyimApnmJXFxM8CbvMYHTvnJXWiLts3Xiktg0zi48AN9ZQb4EfCclqNbJzt6HNJ
hBsyr1UzJfzZMob6T35v/eS6GczdoyTlg4ff4QQtoaHmsdG/pO4W9bYbpLKfieLv
vEzeKo8f2bqgFgA6TJo0yPC+CgLoBpTDyoclhagTwWu0Jseb3cehTuUIkRh0qNl2
dy63W4nfwjuubfgs58s/zsLu79Dw3bU29lF9bv6CUHuC1khRHEbTenoSKVCANrWu
eR8RUEopAqrAel9TlPVpOc2ZqVlliNg3WgNbHusRJP/lodJn5a6E/wDg75OCaFUN
4PXIn5t1xUFyRMUxtPcGioS3nA+Xa5nEJZKztjIhG+4USKh15qhEn+PvrJD4iOPu
s7K9z0AlSZTF80D8a7HE5k4=
=WsZn
-----END PGP PUBLIC KEY BLOCK-----
```

Put the following in `/etc/apt/sources.list.d/quicktill.list`:

```
deb http://quicktill.assorted.org.uk/software tills main
```

Check that `apt-get update` doesn't complain about keys, etc.

# Create the till user

This user will own the postgresql database and its home directory will
be the location of the till configuration file.

```
root@till:~# adduser till
Adding user `till' ...
Adding new group `till' (1001) ...
Adding new user `till' (1001) with group `till (1001)' ...
Creating home directory `/home/till' ...
Copying files from `/etc/skel' ...
New password: 
Retype new password: 
passwd: password updated successfully
Changing the user information for till
Enter the new value, or press ENTER for the default
	Full Name []: Till user
	Room Number []: 
	Work Phone []: 
	Home Phone []: 
	Other []: 
Is the information correct? [Y/n] 
Adding new user `till' to supplemental / extra groups `users' ...
Adding user `till' to group `users' ...
```

If the till home directory `/home/till/` doesn't have global read
permissions, add them using `chmod 755 /home/till`. This is needed for
the web server that we install later to be able to serve the till
configuration from `/home/till/configweb/` to the clients.

As the till user, create `/home/till/.local/bin/` which we will use later.

# Install ntpsec

Run `apt-get --purge install ntpsec`. If systemd-timesyncd was
installed, it will be removed.

The default configuration of ntpsec should work fine — it will keep
local system time synchronised with the network, and will also provide
time service to the till clients.

To check it is working, run `ntpq -c sysinfo` and check the output
looks sensible.

# Install and configure postgresql

Run `apt-get install postgresql`.

## postgresql network configuration

The default postgresql installation doesn't wait for the network to be
fully configured before starting postgresql. If you are going to
specify a particular network interface for postgresql to listen on in
its configuration file (instead of `*`), you must add the following to
`/etc/systemd/system/postgresql@.service.d/override.conf` (which you
can do with `systemctl edit postgresql@.service` if you find that
easier):

```
[Unit]
Wants=network-online.target
After=network-online.target
```

Edit `/etc/postgresql/15/main/postgresql.conf` (or possibily a
different number, depending on the version of postgresql
installed). Change the `listen_addresses` setting to `*` if you are
going to access the database over the network (eg. if the till web
interface is hosted on a different system), or to
`localhost,172.31.172.1` (or whichever client network you picked
earlier) otherwise. Make sure the `listen_addresses` configuration
line isn't commented out!

Edit `/etc/postgresql/15/main/pg_hba.conf` and add a line similar to
the following at the end; substitute the database name you will be
using in your installation for "dbname":

```
host dbname all 172.31.172.0/24 trust
```

If you will be accessing the database over the network, add suitable
`pg_hba.conf` lines to permit that access as well.

Now restart postgresql using `systemctl restart postgresql.service`.

## postgresql configuration for till user

As root, run the following:

```
root@till:~# su - postgres
postgres@till:~$ createuser -d -e till
```

When logged in as `till` you should now be able to create and drop
databases.

# Install and configure the till software locally

## Till configuration as root user

The till software package is currently `quicktill24`; by the time you
read this there may be a later version. Install it.

You should probably also install `apgdiff`, which is required for the
"checkdb" till command.

Decide on a name for your till database and configuration
(eg. `haymakers` or `emf`).

Create `/etc/quicktill/` and put the following in
`/etc/quicktill/configurl`, substituting your name for `mysite`:

```
file:///home/till/configweb/mysite.py
```

If you will be using the [Xero integration](https://www.xero.com/)
then put the following in `/etc/quicktill/default-imports`:

```
quicktill.xero
```

## Till configuration as till user

Log in as the `till` user and create `/home/till/configweb/`.

Create the till configuration file in `/home/till/configweb/mysite.py`
(substituting name as appropriate).

Create the till database by running `createdb mysite`. Populate it
with `runtill syncdb`, or restore a dump from a previous installation.

Check that the till is working locally and can access the database by
running `runtill listusers`.

# Install and configure aptly

aptly is used to manage a local repository of packages for the till
clients: the till boot images don't include the till software, so they
download it from the server on boot and then again at regular
intervals to pick up any updates. Install it with `apt-get install
aptly`, and configure it while logged in as the `till` user.

Import the key for the quicktill repository (the same one shown above)
using the command `gpg --no-default-keyring --keyring trustedkeys.gpg
--import` with the key as stdin.

Create the aptly mirror:

```
aptly mirror create \
  -filter='!Name (~ till-boot-.*)' \
  upstream-tills http://quicktill.assorted.org.uk/software tills main
```

Create a local repository to hold the packages being loaded by the
till clients:

```
aptly repo create tills
```

Publish the repository:

```
aptly publish repo \
  -distribution=tills \
  -architectures=amd64,arm64 \
  -skip-signing \
  tills
```

Create an executable file `/home/till/.local/bin/update-netboot.sh`
with the following contents (edit the quicktill package version as
required):

```
#!/bin/bash

aptly mirror update upstream-tills
aptly repo import upstream-tills tills quicktill24
aptly publish update --skip-signing tills
```

Now whenever you run this script, the local repository will be updated
with the latest versions of the packages you specified.

aptly doesn't delete package files by default when they are
superceded. You can do this using `aptly db cleanup`.

# Install and configure nginx

Install nginx with `apt-get install nginx`.

Create `/etc/nginx/sites-available/tillweb` with the following contents:

```
# Nginx configuration file for tillweb

# Put in /etc/nginx/sites-available and make a symlink to it in
# /etc/nginx/sites-enabled.

# This assumes that the till configuration files to be served up are
# in /home/till/configweb

# No local Django service is installed

server {
    listen 80 default_server;
    listen [::]:80 default_server;

    server_name localhost;

    location /till-boot {
        alias /var/lib/tftpboot;
    }

    location /software {
        alias /home/till/.aptly/public;
    }

    location / {
        root /home/till/configweb;
    }
}
```

Delete the symlink `/etc/nginx/sites-enabled/default` and create a
symlink from `/etc/nginx/sites-enabled/tillweb` to
`/etc/nginx/sites-available/tillweb`.

Reload the nginx configuration using `systemctl reload nginx`

# Install and configure bind

Install using `apt-get install bind9`.

Edit `/etc/bind/named.conf.options`; add two `acl` entries at the top,
and then in the `options` section add an `allow-recursion` line:

```
acl tills { 172.31.172.0/24; };
acl local { 127.0.0.1; ::1; };
[...]
options {
[...]
        allow-recursion { tills; local; };
};
```

Load the new configuration using `rndc reload`.

# Install and configure till-boot and supporting services

Install till-boot using `apt-get install till-boot-pc-amd64
till-boot-rpi-arm64` — this should install the current boot images and
all the additional packages needed to serve them.

Edit `/etc/exports` and add the following line to serve the till boot
images:

```
/usr/share/till-boot	*(ro,no_subtree_check,all_squash)
```

Run `exportfs -a` to activate this configuration.

Create a directory `/var/lib/tftpboot/` and edit
`/etc/default/tftpd-hpa` to set `TFTP_DIRECTORY=/var/lib/tftpboot`.

Create `/etc/till-boot/config.toml` from the example in
`/usr/share/doc/till-boot-config/`. Edit as required, following the
comments in the file.

# Set up the DHCP server

We currently use isc-dhcp-server. I know it's obsolete, but I don't
have a suitable isc-kea configuration yet. (But I'm going to be
working on it, so I won't put too much effort into this section now!)

* Install isc-dhcp-server (which will fail to start)

* Edit `/etc/default/isc-dhcp-server`; set `INTERFACESv4="tills"` (or
  whichever interface name you used) and **comment out**
  `INTERFACESv6=""` (otherwise it will try to start the DHCPv6 server,
  and fail)

Use the following as the template for `/etc/dhcp/dhcpd.conf` (replace
network addresses if you picked a different range earlier):

```
# dhcpd.conf
#
# Sample configuration file for ISC dhcpd
#
# Attention: If /etc/ltsp/dhcpd.conf exists, that will be used as
# configuration file instead of this file.
#

option arch code 93 = unsigned integer 16;
option space ipxe;
option ipxe-encap-opts code 175 = encapsulate ipxe;
option ipxe.no-pxedhcp code 176 = unsigned integer 8;

# option definitions common to all supported networks...
default-lease-time 600;
max-lease-time 7200;

# The ddns-updates-style parameter controls whether or not the server will
# attempt to do a DNS update when a lease is confirmed. We default to the
# behavior of the version 2 packages ('none', since DHCP v2 didn't
# have support for DDNS.)
ddns-update-style none;

# If this DHCP server is the official DHCP server for the local
# network, the authoritative directive should be uncommented.
authoritative;

# The tills subnet
subnet 172.31.172.0 netmask 255.255.255.0 {
  option routers 172.31.172.1;
  option broadcast-address 172.31.172.255;
  option domain-name-servers 172.31.172.1;
  range 172.31.172.201 172.31.172.250;
}

# PC-based tills
group {
  if exists user-class and option user-class = "iPXE" {
    option ipxe.no-pxedhcp 1;
    filename = concat ("http://172.31.172.1/till-boot/", concat (host-decl-name, ".ipxe"));
  } elsif option arch = 00:07 {
    filename "ipxe.efi";
  } else {
    filename "ipxe.pxe";
  }

  next-server 172.31.172.1;

  # Example PC till client:
  host festival1 {
    hardware ethernet 00:22:4D:DA:D8:BE;
    fixed-address 172.31.172.11;
  }
}

# Raspberry-based tills
group {
  option vendor-encapsulated-options 6:1:3:a:4:0:50:58:45:9:14:0:0:11:52:61:73:70:62:65:72:72:79:20:50:69:20:42:6f:6f:74:ff; # "Raspberry Pi Boot"
  option vendor-class-identifier "PXEClient";
  option tftp-server-name "172.31.172.1";

  # Example Raspberry till client:
  host pi4-1 {
    hardware ethernet DC:A6:32:7E:1A:E3;
    fixed-address 172.31.172.51;
  }
}
```
