### Example for c1
* sudo apt update
* sudo apt upgrade
* sudo apt autoremove
* sudo apt install w3m
* sudo apt install ansible
* sudo apt install sshpass
* sudo vi /etc/hosts
```
127.0.0.1	localhost

# The following lines are desirable for IPv6 capable hosts
127.0.0.1	c1
127.0.1.1	vagrant.vm	vagrant

# The following lines are desirable for IPv6 capable hosts
::1     localhost ip6-localhost ip6-loopback
ff02::1 ip6-allnodes
ff02::2 ip6-allrouters
```
* sudo vi /etc/hostname
```
c1
```
* sudo hostname c1
* sudo vi /etc/netplan/01-netcfg.yaml

```
network:
  version: 2
  ethernets:
    eth0:
      dhcp4: true
    eth1:
      addresses: [10.10.10.10/24]
      routes:
        - to: 10.0.0.0/8
          via: 10.10.10.1
```

* sudo netplan apply

### Verification commands

* sudo netstat -rvn
* sudo ifconfig
* cd /home/vagrant/share
    * ansible all -m ping
* w3m 10.10.30.10