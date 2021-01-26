## 🅰️ Hostnames Enrichment - 49-enhanced_private.conf

### Hostname - Lines #9-34
The [49-enhanced_private.conf](https://raw.githubusercontent.com/pfelk/pfelk/master/etc/logstash/conf.d/49-enhanced_private.conf) hostnames are added based on the `client.ip` field which performers a dictionary lookup within the file located at the following: `/etc/logstash/conf.d/databases/private-hostnames.csv`

- The dictionary (`/etc/logstash/conf.d/databases/private-hostnames.csv`) may be amended at anytime and does not require a logstash restart 
  - Default contents of [private-hostnames.csv](https://raw.githubusercontent.com/pfelk/pfelk/master/etc/logstash/conf.d/databases/private-hostnames.csv) only contain the header.
    ```
    "IP","Hostname"
    ```
  - Below is an example of an amended [private-hostnames.csv](https://raw.githubusercontent.com/pfelk/pfelk/master/etc/logstash/conf.d/databases/private-hostnames.csv) file with three lookup values
    ```
    "IP","Hostname"
    "192.168.0.1", "OPNsense"
    "192.168.0.2", "Laptop"
    "192.168.0.3", "Computer"
    ```
  - This would yield the following new field
    - `host.hostname` when an `client.ip` matched one of those specified in the [private-hostnames.csv](https://raw.githubusercontent.com/pfelk/pfelk/master/etc/logstash/conf.d/databases/private-hostnames.csv) file
      - Example: 192.168.0.2 would yield the value of "Laptop" for field `host.hostname`
  - Line #34 would then process the `host.hostname` field and merge it with the user defined domain name creating a `host.name` field
    - Example: `replace => { "[host][name]" => "%{[host][hostname]}.pfelk.dev" }` change `pfelk.dev`, as desired
      - Example: 192.168.0.2 would yield the value of "Laptop" for field `host.hostname` and `Laptop.pfelk.dev` for the `host.name` field


## 🅱️ Private GeoIP Enrichment - Lines #39-44
The [49-enhanced_private.conf](https://raw.githubusercontent.com/pfelk/pfelk/master/etc/logstash/conf.d/49-enhanced_private.conf) GeoIP values are user defined.
```
          "[client][as][organization][name]" => "pfelk"
          "[client][geo][location]" => "32.309, -64.813" 
          "[client][geo][city_name]" => "City" 
          "[client][geo][country_name]" => "Country"
          "[client][geo][region_name]" => "State"
          "[client][geo][country_iso_code]" => "US"
```

Amend the values as desired which are currently set as follows:
- client.as.organiztion.name = `pfelk`
- client.geo.location = `32.309, -64.813`
- client.geo.city_name = `City`
- client.geo.country_name = `Country`
- client.geo.region_name = `State`
- client.geo.country_iso_code = `US`

The above (default) will add those fields, if the `client.ip` field exist and is a private IP address