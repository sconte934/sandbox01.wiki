### Example for fw1
1. curl -s https://deb.frrouting.org/frr/keys.asc | sudo apt-key add -
2. FRRVER="frr-stable"
3. echo deb https://deb.frrouting.org/frr $(lsb_release -s -c) $FRRVER | sudo tee -a /etc/apt/sources.list.d/frr.list
4. sudo apt update && sudo apt install frr frr-pythontools
5. sudo vi /etc/hosts
```
127.0.0.1	localhost

# The following lines are desirable for IPv6 capable hosts
::1	ip6-localhost	ip6-loopback
fe00::0	ip6-localnet
ff00::0	ip6-mcastprefix
ff02::1	ip6-allnodes
ff02::2	ip6-allrouters
ff02::3	ip6-allhosts
127.0.1.1	fw1	
```
6. sudo vi /etc/hostname
```
fw1
```
7. sudo hostname fw1
8. sudo vi /etc/frr/daemons
```

```
9. sudo vtysh
```
```