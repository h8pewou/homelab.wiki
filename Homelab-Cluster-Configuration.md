# Table of Contents
- [High level design](#high-level-design)
- [Corosync configuration steps](#corosync-configuration-steps)
  * [Create a two node PVE cluster](#create-a-two-node-pve-cluster)
  * [Add a quorum device](#add-a-quorum-device)
- [Gluster configuration steps](#gluster-configuration-steps)
  * [Before you begin](#before-you-begin)
  * [Create a GlusterFS volume](#create-a-glusterfs-volume)
    + [Execute on all Proxmox VE nodes:](#execute-on-all-proxmox-ve-nodes-)
      - [Partition your target disk](#partition-your-target-disk)
      - [Create a new filesystem on your partition](#create-a-new-filesystem-on-your-partition)
      - [Mount the new filesystem](#mount-the-new-filesystem)
      - [Ensure that you have the storage IP addresses added to your hosts file](#ensure-that-you-have-the-storage-ip-addresses-added-to-your-hosts-file)
    + [Execute on one of the nodes](#execute-on-one-of-the-nodes)
  * [Add your GlusterFS volume to Proxmox VE](#add-your-glusterfs-volume-to-proxmox-ve)
- [Create Highly Available Virtual Machines](#create-highly-available-virtual-machines)
  * [Ensure that your VM is created or migrated to your GlusterFS volume](#ensure-that-your-vm-is-created-or-migrated-to-your-glusterfs-volume)
  * [Create a PVE Cluster High Availability Group](#create-a-pve-cluster-high-availability-group)
  * [Add a virtual machine to the High Availability group:](#add-a-virtual-machine-to-the-high-availability-group-)




# High level design
![Homelab Cluster Design Diagram](https://raw.githubusercontent.com/h8pewou/homelab/main/images/homelab_cluster.PNG)

# Corosync configuration steps
## Create a two node PVE cluster
Use one of the following URLs to create a two node cluster:
* [Official instructions](https://pve.proxmox.com/wiki/Cluster_Manager)
* [Serve The Home instructions](https://www.servethehome.com/building-a-proxmox-ve-lab-part-2-deploying/)


<p align="center">
  <img width="600" src="https://raw.githubusercontent.com/h8pewou/homelab/main/images/homelab_pve_cluster_dashboard.png"><br \>
  PVE Cluster Dashboard
</p>

## Add a quorum device
A two node cluster is not highly available. Simple glitches could lead to losing quorum a.k.a. a split brain situation. You want to have an uneven number of nodes. A cost effective solution is to use a corosync quorum device.
Once your two node cluster is up and running, follow these instructions: 
* [Corosync External Vote Support](https://pve.proxmox.com/wiki/Cluster_Manager#_corosync_external_vote_support)

**TLDR** version:

> Reading the documentation and understanding the quorum device limitations can save you from a lot of headache. 

On the Arbiter device:
```bash
apt install corosync-qnetd
```
On all cluster nodes:
``` bash
apt install corosync-qdevice
```
On one of the cluster nodes:
``` bash
pvecm qdevice setup <QDEVICE IP ADDRESS>
```

# Gluster configuration steps
## Before you begin
Setting up gluster for home use is very simple as long as you understand the following limitations:
* Gigabit shared connections may compromise the performance of your cluster file system. Dedicated multigig netowrking is strongly recommended. I've used a dedicated 2.5Gbe connection. To stay within the budget this had to be connected via USB 3. This is generally not recommended. Having that said, this still provides acceptable performance for home use, peaking around 300 MB/s.

<p align="center">
  <img src="https://raw.githubusercontent.com/h8pewou/homelab/main/images/homelab_multigig_peak.png" width="600"><br \>
  Peak bandwidth during VM disk migration to GlusterFS
</p>

* Self healing will take a long time, even if you use multiple threads (see instructions below).
* The instructions below will not setup any redundancy besides the replication in GlusterFS. In this configuration, two failing disks in the same volume will lead to data loss. You can tackle this by adding more disks and using RAID as an example.
  * Alternatively you can also add more cluster nodes (with more disks) to further improve availability and reduce the chance of data loss. Having three nodes also negates the need of an arbiter machine, thus making the setup more straightforward for both PVE and Gluster. 
  * These setups can be wildly different from the one described below. I strongly recommend you to read and understand the [Setting up GlusterFS Volumes](https://docs.gluster.org/en/latest/Administrator-Guide/Setting-Up-Volumes/) page.

## Create a GlusterFS volume
### Execute on all Proxmox VE nodes:

#### Partition your target disk
Use fdisk -l to pick the right disk. This tutorial will use /dev/sda, you may need to change that.
``` bash
fdisk -l
```
> Failing to select the right disk may lead to sad results.

Use fdisk to delete all partitions from the disk:
``` bash
fdisk /dev/sda
```
Enter **d** until you get rid of all existing partitions and then enter **w**.

Alternatively, zero the first 40M of the disk for good measure:
``` bash
dd if=/dev/zero of=/dev/sda bs=4M count=10
```

Create a new partition on your disk:
``` bash
fdisk /dev/sda
```
Enter **g** to create a GPT partion table. Enter **n** for new partion and accept the default values for size to use the entire disk. Enter **w** to writhe changes.

Example:

```
# fdisk /dev/sda

Welcome to fdisk (util-linux 2.34).
Changes will remain in memory only, until you decide to write them.
Be careful before using the write command.

Device does not contain a recognized partition table.
The size of this disk is 3.7 TiB (4000787030016 bytes). DOS partition table format cannot be used on drives for volumes larger than 2199023255040 bytes for 512-byte sectors. Use GUID partition table format (GPT).

Created a new DOS disklabel with disk identifier 0x6dad69de.

Command (m for help): gpt
Created a new GPT disklabel (GUID: 18443CD6-BB93-8943-A712-3FE35D21A6C8).

Command (m for help): n
Partition number (1-128, default 1): 
First sector (2048-7814037134, default 2048): 
Last sector, +/-sectors or +/-size{K,M,G,T,P} (2048-7814037134, default 7814037134): 

Created a new partition 1 of type 'Linux filesystem' and of size 3.7 TiB.

Command (m for help): w
The partition table has been altered.
Calling ioctl() to re-read partition table.
```


If everything goes well fdisk -l /dev/sda should display something like this:

```
Disk /dev/sda: 447.1 GiB, 480103981056 bytes, 937703088 sectors
Disk model: SPCC Solid State
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disklabel type: gpt
Disk identifier: C79CBFF2-F76E-FF42-A06D-3D608F2E3A1F

Device     Start       End   Sectors   Size Type
/dev/sda1   2048 937703054 937701007 447.1G Linux filesystem
```

#### Create a new filesystem on your partition

Once you have your new partition, use mkfs.xfs to create a new filesystem:
``` bash
mkfs.xfs -f -i size=512 -L gluster_ssd0 /dev/sda1
```
#### Mount the new filesystem

Now that you have your new filesystem, add a new entry to your fstab and get it mounted.

Get your partition's UUID:
``` bash
blkid /dev/sda1
```
The output will look something like this: 
```
/dev/sda1: LABEL="gluster_ssd0" UUID="28b3506c-ebe4-4327-b1a4-61e76693cb9e" TYPE="xfs" PARTUUID="4e0fd8df-4f93-af4e-84a0-35e5159b0831"
```
Copy the UUID value and add a new line to your fstab:
``` bash
vi /etc/fstab 
```
It should look similar to this:
```
UUID=28b3506c-ebe4-4327-b1a4-61e76693cb9e /gluster/ssd0 xfs defaults 0 2
```
Create a directory for your new mount point and then mount it:
``` bash
mkdir -p /gluster/ssd0
mount /gluster/ssd0
```

#### Ensure that you have the storage IP addresses added to your hosts file

Add your storage network IP addresses with unique host names to your hosts file:
``` bash
vi /etc/hosts
```
Example:
```
# Proxmox VE storage IPs
192.168.99.1 pve-storage
192.168.99.2 pve-lite-storage
# Thin arbiter and Quorum device
# this host may not need to be on your storage network
192.168.84.86 nexbox
```

#### Enable and start the glusterd service

``` bash
systemctl start glusterd
systemctl enable glusterd
```

### Execute on one of the nodes
> TODO: Add thin arbiter instructions. Further reading: [A 'Thin Arbiter' for glusterfs replication](https://archive.fosdem.org/2020/schedule/event/sds_gluster_thin_arbiter/attachments/slides/4110/export/events/attachments/sds_gluster_thin_arbiter/slides/4110/gluster_thin_arbiter_fosdem_2020.pdf) by [Ravishankar N](https://twitter.com/itisravi).

Run peer probe:
``` bash
gluster peer probe pve-lite-storage
gluster peer probe pve-storage
```

Make sure that you have your new filesystem mounted on both of the nodes and execute the following commands on one of them:

``` bash
gluster volume create gluster_ssd0 transport tcp replica 2 pve-storage:/gluster/ssd0 pve-lite-storage:/gluster/ssd0 force
gluster volume start gluster_ssd0
gluster volume status
```
If everything went well, you will see something similar to this:
```
Status of volume: gluster_ssd0
Gluster process                             TCP Port  RDMA Port  Online  Pid
------------------------------------------------------------------------------
Brick pve-storage:/gluster/ssd0             49153     0          Y       1186
Brick pve-lite-storage:/gluster/ssd0        49153     0          Y       3217
Self-heal Daemon on localhost               N/A       N/A        Y       1206
Self-heal Daemon on 192.168.99.2            N/A       N/A        Y       3241

Task Status of Volume gluster_ssd0
------------------------------------------------------------------------------
There are no active volume tasks
```

You may also want to set the self healing daemon max threads to more than 1. Running self healing on a single thread may result in significant performance penalties. Here is an example for 4 threads:
``` bash
gluster volume set gluster_ssd0 cluster.shd-max-threads 4
```
If you need further tuning to speed up self healing, head over to: [What is the best method to improve self heal performance on replicated or disperse volumes on Red Hat Gluster Storage? ](https://access.redhat.com/solutions/882233)


Repeat these steps if you want to create further GlusterFS volumes: [Create a GlusterFS volume](#create-a-glusterfs-volume)

## Add your GlusterFS volume to Proxmox VE
Login to a PVE cluster node. Click on **Datacenter** on the left. Select **Storage** under Datacenter. Click **Add** and select **GlusterFS**. Populate the following fields, then click **Add**:

* ID: gluster_ssd0 _<-- this is how its going to be referenced under PVE storage, it does not have to match the volume name_
* Server: pve-storage _<-- one of the cluster node's storage hostname_
* Second Server: pve-lite-storage _<-- the other cluster node's storage hostname_
* Volume name: gluster_ssd0 _<-- GlusterFS volume name_
* Content: _select all relevant entries (select all if unsure)_
* Nodes: All (no restrictions)
* Enable: Checked

Example:
<p align="center">
  <img src="https://raw.githubusercontent.com/h8pewou/homelab/main/images/homelab_pve_gluster_volume.png"><br \>
  GlusterFS Volume Setup in PVE
</p>

Once completed, you should see your first GlusterFS volume added to your PVE cluster. 

# Create Highly Available Virtual Machines

## Ensure that your VM is created or migrated to your GlusterFS volume

Creating a VM using GlusterFS is fairly straightforward, just select a GlusterFS volume during the initial VM creation wizard. 

Migrating an existing VM to GlusterFS is very simple as well, select the disk under **Hardware** and click **Move disk**, then select your GlusterFS volume.

<p align="center">
  <img src="https://raw.githubusercontent.com/h8pewou/homelab/main/images/homelab_pve_vm_on_glusterfs.png"><br \>
  GlusterFS disk setup in a PVE VM
</p>
 
## Create a PVE Cluster High Availability Group
Login to a PVE cluster node. Click on **Datacenter** on the left. Expand **HA** and click on **Groups**. Click **Create** in Groups and then name your HA group in **ID**. You will need to select your PVE nodes (at least two). 

Official description for the remaining options:

> * nofailback: <boolean> (default = 0
>   * The CRM tries to run services on the node with the highest priority. If a node with higher priority comes online, the CRM migrates the service to that node. Enabling nofailback prevents that behavior.
> * restricted: <boolean> (default = 0)
>   * Resources bound to restricted groups may only run on nodes defined by the group. The resource will be placed in the stopped state if no group node member is online. Resources on unrestricted groups may run on any cluster node if all group members are offline, but they will migrate back as soon as a group member comes online. One can implement a preferred node behavior using an unrestricted group with only one member.

<p align="center">
  <img src="https://raw.githubusercontent.com/h8pewou/homelab/main/images/homelab_pve_ha_group.png"><br \>
  PVE High Availability Group Setup
</p>

## Add a virtual machine to the High Availability group:
Login to a PVE cluster node. Click on **Datacenter** on the left. Select **HA** and click **Add** under Resources.

* VM: <VM ID> _<-- typically 3 digits (e.g., 100)_
* Group: amazing_group _<-- name of the HA group you just created_
* Comments: _<-- it's a good practice to add the hostname of your VM here, thank me later_

<p align="center">
  <img src="https://raw.githubusercontent.com/h8pewou/homelab/main/images/homelab_pve_ha_add_vm.png"><br \>
  Adding a VM to a PVE High Availability Group
</p>

At this point you will want to learn more about the remainder of the options [here](https://pve.proxmox.com/pve-docs/chapter-ha-manager.html#_configuration). 

Understanding the states will be important when operating your cluster:

> * started
>   * The CRM tries to start the resource. Service state is set to started after successful start. On node failures, or when start fails, it tries to recover the resource. If everything fails, service state it set to error.
> * stopped
>   * The CRM tries to keep the resource in stopped state, but it still tries to relocate the resources on node failures.
> * disabled
>   * The CRM tries to put the resource in stopped state, but does not try to relocate the resources on node failures. The main purpose of this state is error recovery, because it is the only way to move a resource out of the error state.
> * ignored
>   * The resource gets removed from the manager status and so the CRM and the LRM do not touch the resource anymore. All Proxmox VE API calls affecting this resource will be executed, directly bypassing the HA stack. CRM commands will be thrown away while there source is in this state. The resource will not get relocated on node failures. 