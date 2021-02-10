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
apt install apcupsd lm-sensors fancontrol glusterfs-server glusterfs-client\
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

## Install Telegraf

> Skip these steps if you do not plan to use Grafana and the TICK stack. 

> You need an existing InfluxDB instance for this to work.

### Add influx key and repository

``` bash
apt-get install apt-transport-https
wget -qO- https://repos.influxdata.com/influxdb.key | apt-key add - 
source /etc/os-release
test $VERSION_ID = "10" && echo "deb https://repos.influxdata.com/debian buster stable"
tee /etc/apt/sources.list.d/influxdb.list
apt-get update
```

> Visitors from the future: you have to update the repository to your Debian version (e.g., `test $VERSION_ID = "11" && echo "deb https://repos.influxdata.com/debian bullseye stable"`).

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

