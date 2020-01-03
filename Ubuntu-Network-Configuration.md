### Example for c1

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
            addresses: [10.10.10.10/24]
            routes:
              - to: 10.0.0.0/8
                via: 10.10.10.1

```

* sudo netplan apply

### Verification commands

* sudo netstat -rvn
* sudo ifconfig