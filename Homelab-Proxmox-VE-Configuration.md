# Table of Contents
- [Proxmox VE Configuration](#proxmox-ve-configuration)
  * [Installation](#installation)
  * [Initial setup](#initial-setup)
  * [Optional packages](#optional-packages)
  * [Install Realtek 2.5G Ethernet driver](#install-realtek-25g-ethernet-driver)
  * [Install Telegraf](#install-telegraf)
    + [Add influx key and repository](#add-influx-key-and-repository)
    + [Install and enable telegraf](#install-and-enable-telegraf)
    + [Configure telegraf](#configure-telegraf)
    + [Restart telegraf service](#restart-telegraf-service)
  * [Enable InfluxDB metrics](#enable-influxdb-metrics)


# Proxmox VE Configuration
## Installation
Use the [official image](https://www.proxmox.com/en/downloads/category/iso-images-pve).
For best results, install root on a separate disk (a small SSD will do).
> Note: LVM may perform better than ZFS.

## Initial setup
After the installation, login to your new PVE host via ssh and update the apt sources:

``` bash
vi /etc/apt/sources.list
```

Add:

``` bash
deb http://download.proxmox.com/debian buster pve-no-subscription
```

> Visitors from the future: you have to update the repository to your Debian version (e.g., `deb http://download.proxmox.com/debian bullseye pve-no-subscription"`).

Save and quit.

Comment out the only line in the following file

``` bash
vi /etc/apt/sources.list.d/pve-enterprise.list
```

Update repositories and upgrade:

``` bash
apt-get update && apt-get dist-upgrade
```

Reboot if there was a new kernel installed.

## Optional packages

Install further packages:

``` bash
apt install apcupsd lm-sensors fancontrol glusterfs-server glusterfs-client sudo \
unattended-upgrades apt-listchanges libelf-dev build-essential pve-headers-`uname -r`
```

Many of these may be optional for you, the following descriptions may help:
* **apcupsd**: APC UPS management daemon. This can ensure that a controlled shutdown is executed in case if you have prolonged power outage. Additionally we can also pull some power related metrics that can help with alerting and monitoring.
* **lm-sensors**: read thermal metrics (e.g., temperature and fan speed).
* **fancontrol**: utility to manually control fan speeds.
* **glusterfs-server glusterfs-client**: clustered filesystem server and client packages. It's a must have if you plan to use glusterfs.
* **unattended-upgrades**: automatic installation of security upgrades.
* **apt-listchanges**: package change history notification tool
* **libelf-dev build-essential pve-headers-\`uname -r\`**: required to build new kernel modules. You can skip these if all your hardware is supported out of the box.

## Install Realtek 2.5G Ethernet driver

> Skip this step if you do not use this hardware.

> If you are using anything other than r8156 (Vendor ID **0bda** and Product ID **8156**) please follow instructions from [here](https://www.pcsuggest.com/install-rtl8153-driver-linux/).

Install packages required to build the kernel if you have not done so already in the previous step:
``` bash
apt-get install libelf-dev build-essential pve-headers-`uname -r`
```

Get the latest driver [from Realtek](https://www.realtek.com/en/component/zoo/category/network-interface-controllers-10-100-1000m-gigabit-ethernet-usb-3-0-software).

``` bash
wget https://realtek-download.com/wp-content/uploads/2020/10/r8152.53.56-2.14.0.tar
tar xvf r8152.53.56-2.14.0.tar 
cd r8152-2.14.0/
```
> Note: version numbers may differ.

Build the kernel module:
``` bash
make -j2
```

Verify the new module:
``` bash
modinfo ./r8152.ko
```

If everything looks fine, install the module:
``` bash
make install
```

Update the kernel module dependency file:
``` bash
depmod -a
```


Create a new file in modeprobe.d:
```bash
vi /etc/modprobe.d/rtl_usb.conf
```

Add this line and save it:
```
alias usb:v0bdap8156d*dc*dsc*dp*ic*isc*ip*in* r8152
```
> Vendor ID and Product ID may differ if using a different Realtek device.

Update the kernel module dependency file:
``` bash
depmod -a
```

Blacklist the cdc_ether module by editing the following file:
``` bash
vi /etc/modprobe.d/blacklist.conf
```

And adding this line:
```
blacklist cdc_ether
```

Disable USB autosuspend using Grub by editing the following file:
``` bash
vi /etc/default/grub
```

Ensure that the GRUB_CMDLINE_LINUX_DEFAULT value contains usbcore.autosuspend=-1. As an example:
```
GRUB_CMDLINE_LINUX_DEFAULT="usbcore.autosuspend=-1 quiet"
```

Update grub and initramfs and if everything went well, reboot the machine:
``` bash
update-grub
update-initramfs -v -u
shutdown -r now
```


## Install Telegraf

> Skip these steps if you do not plan to use Grafana and the TICK stack. 

> You need an existing InfluxDB instance for this to work.

### Add influx key and repository

``` bash
apt-get install apt-transport-https
wget -qO- https://repos.influxdata.com/influxdb.key | apt-key add - 
source /etc/os-release
test $VERSION_ID = "10" && echo "deb https://repos.influxdata.com/debian buster stable" | tee /etc/apt/sources.list.d/influxdb.list
apt-get update
```

> Visitors from the future: you have to update the repository to your Debian version (e.g., `test $VERSION_ID = "11" && echo "deb https://repos.influxdata.com/debian bullseye stable" | tee /etc/apt/sources.list.d/influxdb.list`).

### Install and enable telegraf

``` bash
apt-get install telegraf
systemctl enable telegraf
```

### Configure telegraf

Edit the telegraf configuration file:
``` bash
vi /etc/telegraf/telegraf.conf
```

Example configuration:
```
[global_tags]
  host = "$HOSTNAME"
[agent]
  interval = "5m"
[[outputs.influxdb]]
# InfluxDB URL and port
  urls = ["http://192.168.1.6:8086"] 
# InfluxDB database name
  database = "servermonitor" 
# InfluxDB user name
  username = "telegraf"
# The user's password
  password = "<your secret password>"
# Use lm-sensors to obtain temperature readings.
[[inputs.temp]]
# Use smartctl to obtain smart metrics (e.g., HDD status, temperature)
[[inputs.smart]]
# You will need to update your sudoers file to make this work
  use_sudo = true
# Use ping to measure network latency
[[inputs.ping]]
# This example contains the network addresses of the other PVE host
  urls = ["pve-storage","pve","192.168.1.2"]
  count = 4
```

Edit the sudoers to enable the smart module
``` bash
vi /etc/sudoers
```

Add the following lines:
```
Cmnd_Alias SMARTCTL = /usr/sbin/smartctl
telegraf  ALL=(ALL) NOPASSWD: SMARTCTL
Defaults!SMARTCTL !logfile, !syslog, !pam_session
```

### Restart telegraf service
``` bash
systemctl restart telegraf 
```
You may want to verify if everything went well:
``` bash
systemctl status telegraf
```


## Enable InfluxDB metrics

> Skip these steps if you do not plan to use InfluxDB. 

> You need an existing InfluxDB instance for this to work.

Login to a PVE cluster node (i.e. the PVE instance which you will use to create the cluster). Click on **Datacenter** on the left and then click **Metric Server**. Click **Add** and then select **InfluxDB**.

* Name: proxmox
* Server: <IP ADDRESS OF YOUR INFLUXDB>
* Enabled: True
* Port: 8089

<p align="center">
  <img src="https://raw.githubusercontent.com/h8pewou/homelab/main/images/homelab_pve_metric_server.png"><br \>
  PVE InfluxDB Metric Server Setup
</p>

