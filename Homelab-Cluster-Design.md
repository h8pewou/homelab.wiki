![Homelab Cluster Design Diagram](https://raw.githubusercontent.com/h8pewou/homelab/main/images/homelab_cluster.PNG)

# Corosync
## Create a two node PVE cluster
Use one of the following URLs to create a two node cluster:
* [Official instructions](https://pve.proxmox.com/wiki/Cluster_Manager)
* [Serve The Home instructions](https://www.servethehome.com/building-a-proxmox-ve-lab-part-2-deploying/)
## Add a quorum device
A two node cluster is not highly available. Simple glitches could lead to losing quorum a.k.a. a split brain situation. You want to have an uneven number of nodes. A cost effective solution is to use corosync's quorum device solution.
Once your two node cluster is up and running, follow these instructions: 
* [https://pve.proxmox.com/wiki/Cluster_Manager#_corosync_external_vote_support](https://pve.proxmox.com/wiki/Cluster_Manager#_corosync_external_vote_support)

Here is a TLDR version:

On the external device:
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

# Gluster
## Before you begin
Setting up gluster for home use is very simple as long as you understand the following limitations:
* Gigabit shared connections may compromise the performance of your cluster file system. Dedicated multigig netowrking is strongly recommended. I've used a dedicated 2.5Gbe connection. To stay within the budget this had to be via USB 3. This still provides acceptable performance for home use, peaking around 300 MB/s. <img src="https://raw.githubusercontent.com/h8pewou/homelab/main/images/homelab_multigig_peak.png" width="600">
* The instructions provided in this wiki will not scale very well.
* Rebalancing will take a long time (minutes-hours), even if you use multiple threads.

## Get started
### Execute on all Proxmox VE nodes:
Use fdisk -l to pick the right disk. This tutorial will use /dev/sda, you may need to change that.
``` bash
fdisk -l
```
> Failing to select the right disk may lead to sad results.

Use fdisk to delete all partitions from the disk:
``` bash
fdisk /dev/sda
```
Enter **b** until you get rid of all existing partitions and then enter **w**.

Alternatively, zero the first 40M of the disk for good measure:
``` bash
dd if=/dev/zero of=/dev/sda bs=4M count=10
```

Create a new partition on your disk:
``` bash
fdisk /dev/sda
```
Enter **g** to create a GPT partion table. Enter **n** for new partion, then select **p** for primary. Accept the default values for size and then enter **w** to writhe changes.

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

Once you have your new partition, use mkfs.xfs to create your new filesystem:
``` bash
mkfs.xfs -f -i size=512 -L gluster_ssd0 /dev/sda1
```

Now that you have your new filesystem, add a new entry to your fstab and get it mounted:
Get your partitions UUID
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
Create a directory for your ne mount point and then mount it:
``` bash
mkdir -p /gluster/ssd0
mount /gluster/ssd0
```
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
# this host does not need to be on your storage network
192.168.84.86 nexbox
```

### Execute on one of the nodes
> TODO: Add thin arbiter instructions.
Do you have your new filesystem mounted on both of the nodes? If yes, execute the following commands on one of them:
``` bash
gluster volume create gluster_ssd0 transport tcp replica 2 pve-storage:/gluster/ssd0 pve-lite-storage:/gluster/ssd0 force
gluster volume start gluster_ssd0
gluster volume status
```
If everything went well you will see something similar to this:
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

Further reading: [A 'Thin Arbiter' for glusterfs replication](https://archive.fosdem.org/2020/schedule/event/sds_gluster_thin_arbiter/attachments/slides/4110/export/events/attachments/sds_gluster_thin_arbiter/slides/4110/gluster_thin_arbiter_fosdem_2020.pdf) by [Ravishankar N](https://twitter.com/itisravi).

### Repeat these if you want to create further GlusterFS volumes