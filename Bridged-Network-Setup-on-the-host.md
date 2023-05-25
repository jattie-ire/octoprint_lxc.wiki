The network configuration file typically resides here: /etc/netplan/00-installer-config.yaml

```yaml
# This is the network config written by 'subiquity'
network:
  ethernets:
    eno1: {}
  bridges:
    br0:
      dhcp4: true
      interfaces:
        - eno1
  version: 2
```
This is the minimum setup required to create a bridged network on the LXC hosting server setup.