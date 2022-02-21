# Data Streams 
- Used by default 

# Indices (Legacy Depreciated)
## Step 1
- Update 50-outputs.conf 
```
# 50-outputs.conf
################################################################################
# Version: 22.01                                                               #
# Required: Yes                                                                #
# Description: Sends enriched logs to Elasticsearch. Remove "#ILM#" to enable  #
# ILM. ILM broken...pending datastream implementation.                         #
################################################################################
#
filter {
  if [process][name] == "captiveportal" {
    mutate { add_field => { "[@metadata][target_index]" => "pfelk-captiveportal-%{+YYYY.MM}" } }
  } else if [process][name] == "dhcp" {
    mutate { add_field => { "[@metadata][target_index]" => "pfelk-dhcp-%{+YYYY.MM}" } }
  } else if [process][name] == "firewall" {
    mutate { add_field => { "[@metadata][target_index]" => "pfelk-firewall-%{+YYYY.MM}" } }
  } else if "bind9" in [tags] or "dpinger" in [tags] or "ntpd" in [tags] or "web_portal" in [tags] {
    mutate { add_field => { "[@metadata][target_index]" => "pfelk-firewall-processes-%{+YYYY.MM}" } }
  } else if [process][name] == "haproxy" {
    mutate { add_field => { "[@metadata][target_index]" => "pfelk-haproxy-%{+YYYY.MM}" } }
  } else if [process][name] == "openvpn" {
    mutate { add_field => { "[@metadata][target_index]" => "pfelk-openvpn-%{+YYYY.MM}" } }
  } else if [process][name] == "unbound" {
    mutate { add_field => { "[@metadata][target_index]" => "pfelk-unbound-%{+YYYY.MM}" } }
  } else if [process][name] == "suricata" {
    mutate { add_field => { "[@metadata][target_index]" => "pfelk-suricata-%{+YYYY.MM}" } }
  } else if [process][name] == "snort" {
    mutate { add_field => { "[@metadata][target_index]" => "pfelk-snort-%{+YYYY.MM}" } }
  } else if [process][name] == "squid" {
    mutate { add_field => { "[@metadata][target_index]" => "pfelk-squid-%{+YYYY.MM}" } }
  } else {
    mutate { add_field => { "[@metadata][target_index]" => "pfelk-unknown-%{+YYYY.MM}" } }
  }
}
output {
  if [type] == "beats" {
    elasticsearch {
      hosts => ["http://localhost:9200"]
      index => "%{[@metadata][beat]}-%{[@metadata][version]}"
      # ecs_compatibility => "v1"
      # manage_template => false
      ### X-Pack Username and Password ###
      # user => USERNAMEHERE
      # password => PASSWORDHERE
    }
  }
  elasticsearch {
    hosts => ["http://localhost:9200"]
    index => "%{[@metadata][target_index]}"
    manage_template => false
    # ecs_compatibility => "v1"
    ### X-Pack Username and Password ###
    # user => USERNAMEHERE
    # password => PASSWORDHERE
  }
}
```
## Step 2
- Restart Logstash