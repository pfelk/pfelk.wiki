# Customized Interfaces
Mapping the correct `interface.name`, `interface.alias` and `network.name` fields via [20-interfaces.conf](https://raw.githubusercontent.com/pfelk/pfelk/master/etc/logstash/conf.d/20-interfaces.conf)

## 40-interfaces.conf
This configuration file enriches logs and specifically the `interface.name`, `interface.alias` and `network.name` fields. Each section is comprised of seven lines within the configuration file as follows:
```
    ### Change interface as desired ###
    if [interface][name] =~ /^igb0$/ {
      mutate {
        add_field => { "[interface][alias]" => "WAN" }
        add_field => { "[network][name]" => "FiOS" }
      }
    }
```
The section above is repeated as necessary to enrich additional interfaces. These may be revised, added or removed as desired. However, when amending, please ensure the syntax is adhered to otherwise Logstash may fail to start. 

To amend the example above for a alternately named interface, alias and name we would amend those as depicted below:
```
    ### Change interface as desired ###
    if [interface][name] =~ /^em0$/ {
      mutate {
        add_field => { "[interface][alias]" => "DMZ" }
        add_field => { "[network][name]" => "External Network" }
      }
    }
```