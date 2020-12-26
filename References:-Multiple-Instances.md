# Multiple Instances 
A configuration intended to monitor multiple instances should make revision within the ```01-inputs.conf``` and ```02-types.conf```

## 01-inputs.conf

Lines 3-24 are depicted below:

```
  ### Firewall 1 ###
  udp {
    id => "pfELK-1"
    type => "firewall-1"
    port => 5140
    #ssl => true
    #ssl_certificate_authorities => ["/etc/logstash/ssl/YOURCAHERE.crt"]
    #ssl_certificate => "/etc/logstash/ssl/SERVER.crt"
    #ssl_key => "/etc/logstash/ssl/SERVER.key"
    #ssl_verify_mode => "force_peer"
  }
  ### Firewall 2 ###
  udp {
    id => "pfELK-2" 
    type => "firewall-2"
    port => 5141
    #ssl => true
    #ssl_certificate_authorities => ["/etc/logstash/ssl/YOURCAHERE.crt"]
    #ssl_certificate => "/etc/logstash/ssl/SERVER.crt"
    #ssl_key => "/etc/logstash/ssl/SERVER.key"
    #ssl_verify_mode => "force_peer"
  }
```
Amend or add additional listening ports as needed.

## 02-types.conf

Lines 3-22 are depicted below:
```  ### PF-Firewall-1  ###
  if [type] == "firewall-1" {
    mutate {
      add_field => [ "[observer][type]", "firewall" ]
      ### Adjust the name, product and serial_number as desired ###
      add_field => [ "[observer][name]", "OPNsense" ]
      add_field => [ "[observer][product]", "Supermicro" ]
      add_field => [ "[observer][serial_number]", "001" ]
    }
  }
  ### PF-Firewall-2 ###
  if [type] == "firewall-2" {
    mutate {
      add_field => [ "[observer][type]", "firewall" ]
      ### Adjust the name, product and serial_number as desired ###
      add_field => [ "[observer][name]", "pfSense" ]
      add_field => [ "[observer][product]", "Supermicro" ]
      add_field => [ "[observer][serial_number]", "001" ]
    }
  }
```
Amend the value within the `observer.name` field(s) to distinguish between multiple instances. Repeat this section to add additional instances making sure you specific a unique `observer.name` to benefit from the standard dashboards which enable the ability to filter based on observer.name(s).  Additionally, the `observer.product` and `observer.serial_number` field values may be amended or removed as desired.

### Duplicate interfaces
- If you have two or more firewalls with the same interfaces, contact or open an issue.  This is feasible but additional filtering is required. 