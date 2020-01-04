### Example for www1
* sudo apt update
* sudo apt upgrade
* sudo apt autoremove
* sudo vi /etc/hosts
```
127.0.0.1	localhost

# The following lines are desirable for IPv6 capable hosts
::1	ip6-localhost	ip6-loopback
fe00::0	ip6-localnet
ff00::0	ip6-mcastprefix
ff02::1	ip6-allnodes
ff02::2	ip6-allrouters
ff02::3	ip6-allhosts
127.0.1.1	www1	
```
* sudo vi /etc/hostname
```
www1
```
* sudo hostname www1
* sudo vi /etc/netplan/50-cloud-init.yaml
```
network:
    version 2
    ethernets:
        enp0s3:
            dhcp4: true
            match:
                macaddress: 02:83:96:c1:64:f9
            set-name: enp0s3
        enp0s8:
            dhcp4: no
            addresses: [10.10.30.10/24]
            routes:
              - to: 10.0.0.0/8
                via: 10.10.30.1
```
* sudo netplan apply
* sudo apt install nginx
### Example for www2
* sudo apt update
* sudo apt upgrade
* sudo apt autoremove
* sudo vi /etc/hosts
```
127.0.0.1	localhost

# The following lines are desirable for IPv6 capable hosts
::1	ip6-localhost	ip6-loopback
fe00::0	ip6-localnet
ff00::0	ip6-mcastprefix
ff02::1	ip6-allnodes
ff02::2	ip6-allrouters
ff02::3	ip6-allhosts
127.0.1.1	www2
```
* sudo vi /etc/hostname
```
www2
```
* sudo hostname www2
* sudo vi /etc/netplan/50-cloud-init.yaml
```
network:
    version 2
    ethernets:
        enp0s3:
            dhcp4: true
            match:
                macaddress: 02:83:96:c1:64:f9
            set-name: enp0s3
        enp0s8:
            dhcp4: no
            addresses: [10.10.30.11/24]
            routes:
              - to: 10.0.0.0/8
                via: 10.10.30.1
```
* sudo netplan apply
* sudo apt install nginx
### Verification commands
* sudo netstat -rvn
* sudo ifconfig
* sudo netstat -an