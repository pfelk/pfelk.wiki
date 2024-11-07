## 🅰️ Hostnames Enrichment - 45-enhanced_private.pfelk

### subdomain 
The [45-enhanced_private.pfelk](https://raw.githubusercontent.com/pfelk/pfelk/refs/heads/main/etc/pfelk/conf.d/45-enhanced_private.pfelk) subdomain names are added based on the `source.ip` and/or `destination.ip` field(s) which performers a dictionary lookup within the file located at the following: `/etc/pfelk/databases/private-hostnames.csv`

- The dictionary (`/etc/pfelk/databases/private-hostnames.csv`) may be amended at anytime and does not require a logstash restart 
  - Default contents of [private-hostnames.csv](https://raw.githubusercontent.com/pfelk/pfelk/main/etc/pfelk/databases/private-hostnames.csv) only contain the header.
    ```
    "IP","Hostname"
    ```
  - Below is an example of an amended [private-hostnames.csv](https://raw.githubusercontent.com/pfelk/pfelk/main/etc/pfelk/databases/private-hostnames.csv) file with three lookup values
    ```
    "IP","Hostname"
    "192.168.0.1", "OPNsense"
    "192.168.0.2", "Laptop"
    "192.168.0.3", "Computer"
    ```
  - This would yield the following new field
    - `host.hostname` when an `source.ip` or `destination.ip` matched one of those specified in the [private-hostnames.csv](https://raw.githubusercontent.com/pfelk/pfelk/main/etc/pfelk/databases/private-hostnames.csv) file
      - Example: 192.168.0.2 would yield the value of "Laptop" for field `source.subdomain` or `destination.subdomain`


## 🅱️ Private GeoIP Enrichment 
The [45-enhanced_private.pfelk](https://raw.githubusercontent.com/pfelk/pfelk/refs/heads/main/etc/pfelk/conf.d/45-enhanced_private.pfelk) GeoIP values are user defined.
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

The above (default) will add those fields, if the `source.ip` or `destination.ip` field exist and is a private IP address