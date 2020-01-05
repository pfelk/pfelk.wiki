# Configuring (pfSense/OPNsense) + Elasticstack 
## Table of Contents
- [Disable Swap](#swap)
- [Date/Time](#time)

## Swap
#### - Disabling Swap
If Elasticsearch (Elasticstack) is the only service running; there should be no need to have swap enabled.
```
sudo swapoff -a
```
## Time
#### - Configuration Date/Time Zone
The box running this configuration will reports firewall logs based on its clock.  The command below will set the timezone to Eastern Standard Time (EST).  To view available timezones type `sudo timedatectl list-timezones`
```
sudo timedatectl set-timezone EST
```
