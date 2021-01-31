# Proxmox VE Configuration
## Initial setup
After the installation:

``` bash
vi /etc/apt/sources.list
```

add:

``` bash
deb http://download.proxmox.com/debian buster pve-no-subscription
```

comment out the only line in the following file

``` bash
vi /etc/apt/sources.list.d/pve-enterprise.list
```

update repos and upgrade:

``` bash
apt update && apt upgrade
```

install all required packages:

``` bash
apt install apcupsd lm-sensors fancontrol glusterfs-server glusterfs-client libelf-dev build-essential pve-headers-`uname -r`
```


![PVE Datacenter Dashboard](https://raw.githubusercontent.com/h8pewou/homelab/main/images/homelab_pve_cluster_dashboard.png)