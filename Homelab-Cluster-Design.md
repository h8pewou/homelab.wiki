![Homelab Cluster Design Diagram](https://raw.githubusercontent.com/h8pewou/homelab/main/images/homelab_cluster.PNG)

# Corosync
# Gluster
Setting up gluster for home use is very simple as long as you understand the following limitations:
* Gigabit shared connections may compromise the performance of your cluster file system. Dedicated multigig netowrking is strongly recommended. I've used a dedicated 2.5Gbe connection. To stay within the budget this had to be via USB 3. This still provides acceptable performance for home use, peaking around 300 MB/s. ![Multigig Peak](https://raw.githubusercontent.com/h8pewou/homelab/main/images/homelab_multigig_peak.png)
* The instructions provided in this wiki will not scale very well.
* Rebalancing will take a long time (minutes-hours), even if you use multiple threads.

Suggested reading: [A 'Thin Arbiter' for glusterfs replication](https://archive.fosdem.org/2020/schedule/event/sds_gluster_thin_arbiter/attachments/slides/4110/export/events/attachments/sds_gluster_thin_arbiter/slides/4110/gluster_thin_arbiter_fosdem_2020.pdf) by [Ravishankar N](https://twitter.com/itisravi).