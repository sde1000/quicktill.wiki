Instructions for setting up a quicktill server.

This configuration has the database running on a server, which
provides network boot services to till terminals over a private
network. Although quicktill is installed on the server and can be
started in terminal mode from the command line for testing, the server
doesn't act as a till itself.

These instructions are based on Debian trixie (or the corresponding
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
* If the system is behind NAT, set up port forwarding and/or a SNI proxy so that connections to the till's DNS name ports 80 and 443 are forwarded to the till — this is required if you want to use letsencrypt to obtain a certificate for the till's web interface

# Install the OS

Outside the scope of these instructions!

After the installation you should end up with a user account and also
root access either through `su` or `sudo`. We'll be creating an
additional user account for the till, so don't call the initial
account "till"!

Some editing of configuration files will be required, so install your
editor of choice. (`apt-get --no-install-recommends install emacs-nox`
for me.)

If using trixie on a Raspberry, uninstall cloud-init and the dependencies it has pulled in.

If you encounter DNS problems while setting up a Raspberry, especially
after moving it from one place to another, check:

* Is `/etc/resolv.conf` pointing at the appropriate resolver? It may be safest to point it at your local network's resolver rather than localhost, because of the next item...

* Has ntpsec managed to get the correct time? If the time is set incorrectly then bind9 will refuse to resolve anything that relies on DNSSEC — including the time servers. To fix this, set the time manually and then restart bind9 and ntpsec.

Consider installing [the optional RTC battery](https://www.raspberrypi.com/documentation/computers/raspberry-pi.html#real-time-clock-rtc) if using a Pi 5, and remember to configure battery charging.

# Initial network setup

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
space your site uses, you should be fine. This space is configured in
the till client booting section below.

## systemd-networkd configuration

If you have two network interfaces, you only need to create one
configuration file for systemd-networkd at the moment. If you only
have one network interface and will be using a VLAN for the till
clients, you need an additional configuration file to set up the VLAN
interface.

These files go in `/etc/systemd/network`.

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
ethernet interface. If it isn't, you can give it a stable name;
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
Id=7
```

You will also need to add a line to the Network section of
`10-local.network` to attach the VLAN:

```
[Network]
...
VLAN=tills
```

The systemd-networkd configuration file for the till client network
will be generated automatically when you set up the till client
booting configuration, later in these instructions.

## Forwarding configuration

If the system you are using has systemd-256 or later (eg. Debian 13)
then the forwarding configuration in the generated systemd-networkd
configuration file will not work. If you need the server to foward
connections from the till clients to the outside world, edit
`/etc/systemd/networkd.conf` and add the line `IPv4Forwarding=yes` to
the `[Network]` section. To pick up this configuration change, you
must restart systemd-networkd with `systemctl restart
systemd-networkd` — reloading with `networkctl reload` is not
sufficient.

## nftables configuration

The nftables configuration file `/etc/nftables.conf` will be generated
automatically when you set up the till client booting configuration,
later in these instructions. The default configuration file from the
nftables package is an empty placeholder.

## Stub resolver configuration

You may need to install `systemd-resolved` to continue to have a
functioning stub resolver.

## Activate configuration and reboot

After creating all these files, enable systemd-networkd and nftables,
uninstall or deactivate the default network configuration package, and
reboot:

```
root@till:~# systemctl enable systemd-networkd
[lots of output]
root@till:~# systemctl enable nftables
[a bit of output]
root@till:~# systemctl start systemd-networkd
root@till:~# apt-get --purge remove network-manager modemmanager ifupdown
root@till:~# apt-get --purge autoremove
root@till:~# reboot
```

When you log in again, you can check everything is ok by running
`networkctl`. For example, on a Raspberry with a VLAN configuration:

```
sde@till:~ $ networkctl
IDX LINK  TYPE     OPERATIONAL SETUP     
  1 lo    loopback carrier     unmanaged
  2 eth0  ether    routable    configured
  3 tills vlan     carrier     unmanaged
  4 wlan0 wlan     off         unmanaged

4 links listed.
```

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

# Install quicktill-config

Run `apt-get --purge install quicktill-config`. A number of packages
will be installed, and you will be asked some configuration questions:

* The name of the site (eg. "Rose and Crown")
* The name to use for the till database (eg. "roseandcrown")
* The till's DNS name, for access to its web interface
* Whether you are ready to obtain a certificate through letsencrypt

If you want to be asked further questions, or change any of your
answers, run `dpkg-reconfigure quicktill-config` and you will be asked
additionally:

* The username to use for the user account that will run the till web interface
* The address and prefix length to use for the till client network

A number of packages will be configured automatically, and the till
user account will be created. (By default it is called "till" and has
a disabled password; you could set a password using `passwd` or
install a ssh public key in `/home/till/.ssh/authorized_keys`.

# Install and configure the till software locally

Log in to the till user account.

Run `update-quicktill`. This will install and configure a number of python packages:

* It will create a virtualenv to run the packages in, at ~/venv/
* It will install `quicktill`, `tillweb` and their dependencies
* It will create symlinks for the `quicktill` and `tillweb` commands in `~/.local/bin/`
* It will save the major version of `quicktill` in ~/quicktill-version — subsequent runs of `update-quicktill` won't update to a later version unless you edit this file
* It will set up a package repository to serve the till software to the clients
* It will create the till database and web interface database
* It will create default configurations for the till and web interface in `~/.config/quicktill.toml`, `~/.config/tillweb.toml`, `~/configweb/sitename.py` and `~/web/`
* It will arrange for the web interface to be started automatically

If you will be using the [Xero integration](https://www.xero.com/)
then uncomment `quicktill.xero` from the imports list in
`~/.config/quicktill.toml`.

Edit the site configuration file in `~/configweb/sitename.py`
(substituting for the name as appropriate), either from
[one of the examples](https://github.com/sde1000/quicktill/tree/main/examples)
or from an existing installation.

Check that the till is working locally and can access the database by
running `runtill listusers`.

To update to the latest compatible version of the till software,
re-run `update-quicktill`.

If there is a later, incompatible version available then
`update-quicktill` will notify you. When you are ready to upgrade to
it (and have read the release notes regarding database migrations and
configuration file updates), edit ~/quicktill-version and re-run
`update-quicktill`.

aptly doesn't delete package files by default when they are
superceded. You can do this using `aptly db cleanup`.

# Set up till client booting over the network

Install till-boot using `apt-get install till-boot-pc-amd64
till-boot-rpi-arm64` — this should install the
current boot images and all the additional packages needed to serve
them.

Create `/etc/till-boot/config.toml` from the example in
`/usr/share/doc/till-boot-config/`. Edit as required, following the
comments in the file. The example configuration includes a network
section using `172.31.172.0/24` for the till client network; if you
picked a different RFC1918 address space then change this in the
configuration before continuing.

Run `till-boot-config`; this will create files in `/var/lib/tftpboot/`
to support all your configured till clients. It will also create
`/etc/systemd/network/10-tills.network`, `/etc/nftables.conf` and
`/etc/kea/kea-dhcp4.conf`.

If the `kea-dhcp4-server` package is not installed, install it
now. Choose not to use the `/etc/kea/kea-dhcp4.conf` file from the
package and keep the file we just generated installed.

Run `networkctl reload` to pick up changes to `10-tills.network`,
`systemctl reload nftables` to pick up changes to
`/etc/nftables.conf`, and `systemctl restart kea-dhcp4-server` to pick
up changes to `/etc/kea/kea-dhcp4.conf`.

It should now be possible to boot the till clients over the network.
