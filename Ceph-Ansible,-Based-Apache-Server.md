### Parker, Oliver, Abijah

## Relevant Assigned IPs and hostnames:
controller01-parker: 10.0.5.90 

ansible01-parker: 10.0.5.91  

ceph01-parker: 10.0.5.16 

ceph02-parker: 10.0.5.17

## Our cluster:
| Monitor      | Manager | OSDs |
| ----------- | ----------- | ----------- |
| ceph01-parker      | ceph02-parker       | ansible01-parker       |
|    |         | ceph01-parker        |
|       |        | ceph02-parker       |  

**From the official ceph documentation (https://docs.ceph.com/en/mimic/start/intro/):**  
Monitors: A Ceph Monitor (ceph-mon) maintains maps of the cluster state, including the monitor map, manager map, the OSD map, and the CRUSH map. These maps are critical cluster state required for Ceph daemons to coordinate with each other. Monitors are also responsible for managing authentication between daemons and clients. At least three monitors are normally required for redundancy and high availability.  

Managers: A Ceph Manager daemon (ceph-mgr) is responsible for keeping track of runtime metrics and the current state of the Ceph cluster, including storage utilization, current performance metrics, and system load. The Ceph Manager daemons also host python-based plugins to manage and expose Ceph cluster information, including a web-based dashboard and REST API. At least two managers are normally required for high availability.  

Ceph OSDs: A Ceph OSD (object storage daemon, ceph-osd) stores data, handles data replication, recovery, rebalancing, and provides some monitoring information to Ceph Monitors and Managers by checking other Ceph OSD Daemons for a heartbeat. At least 3 Ceph OSDs are normally required for redundancy and high availability.  
## Instructions
Follow the **Automation with Ansible** lab until you are about to install Webmin on the target systems. The following is a link to that lab: [Ansible Automation Lab](https://docs.google.com/document/d/1-u8_N5nHMSmyXe9ZNLX6zxYon4WXxQjeyp0wT7TuJeI/edit#heading=h.qt02ywaf56w2)


At this point, you should have an ubuntu 20.04 LTS based controller, and two CentOS 7 target systems.


Using the instructions provided in that same lab, add two additional CentOS 7 target systems to the network using the IPs, and hostnames assigned in the IP table.


Next run `git clone -b stable-6.0 https://github.com/ceph/ceph-ansible.git --recursive`


Next, we configured the `ceph-ansible` configuration files as seen in the project GitHub and as highlighted below:

After that we populated a 'inventory' file with the following information:
```
```

After this, we ran the playbook from inside the `ceph-ansible` directory and ran `site-container.yml`.


Now the installation is complete, and the dashboard will be accessible, in our case **http://ceph02-parker:8000**

### Client configuration
Then we used the UI to create a pool including our three nodes.

## Issues we had:
VShpere did not like us. ceph01 was unreachable despite firewall rules being set, by ansible. This was solved by a system reboot from the controller and ceph01. 

Typo in group names in the `inventory` file. 

Undefined `monitoring_address` variable in the ansible configuration file under `monitoring options`. 

Attempted to run `ansible-playbook` in the wrong directory 

When the pool is created, use replicated, auto-scaler on 

**NEED 3 OSD's** (1 OSD per 1 raw hard drive, no partitions)

## Pros:
- Very robust, and redundant 

- Very scalable 

- Ansible makes setup much easier 

- Has a web accessed Dashboard

## Con’s:
- Complicated compared to other solutions 

- Resource hungry 

- Documentation is sub-par (normal and ansible)

## Sources:
## Reflection- :