# X-Pack
Configuring X-Pack is capable but support/assistance will be deferred. However, the following contains information extracted from Elastic for enabling and configuring X-Pack

## Elasticsearch
Default File Location `/etc/elasticsearch/elasticsearch.yml`
- Add the following lines:
  - `xpack.security.enabled: true`
  - `xpack.license.self_generated.type: basic`
    - options are `basic` and `trial` 
    - Reference: https://www.elastic.co/guide/en/elasticsearch/reference/master/license-settings.html

## Logstash
Default File Location `/etc/logstash.yml/logstash.yml`
- Add the following lines:
  - `xpack.monitoring.enabled: true`
  - `xpack.monitoring.elasticsearch.hosts: "http://localhost:9200/"`
  - `xpack.monitoring.elasticsearch.username: "logstash_system"`
  - `xpack.monitoring.elasticsearch.password: "changeme"`

## Kibana
Default File Location `/etc/kibana/kibana.yml`
- Add the following lines:
  - `elasticsearch.username: "kibana_system"`
  - `elasticsearch.password: "changeme"`

## pfELK
Default File Location `/etc/logstash/conf.d/50-outputs.conf`
- Uncomment and amend as needed the following lines for each output/index pattern
  - `user => "logstash_system"`
  - `password => "changeme"`

## Passwords
To configure passwords for the built-in users, reference the following: https://www.elastic.co/guide/en/elasticsearch/reference/current/setup-passwords.html

## Reference
- https://www.elastic.co/guide/en/elasticsearch/reference/current/built-in-users.html