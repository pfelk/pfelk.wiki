### Elasticsearch Memory
- By default, the minimum and maximum size is set to 1GB. However, for production, it is imperative to configure heap size for maximum Elasticsearch availability.
  - This is configured within the `jvm.options` file located `/etc/elasticsearch/jvm.options`
  - Amend the Xms and Xmx to 1-32GB as depicted below:

```

Reference: [elastic.co](https://www.elastic.co/guide/en/elasticsearch/reference/master/tune-for-indexing-speed.html)

### Logstash Memory
- Recommended heap size should be no less than 4GB and no more than 8GB. 
  - This is configured within the `jvm.options` file located `/etc/logstash/jvm.options`
  - Amend the Xms and Xmx to 4-8GB as depicted below:
```
## JVM configuration

# Xms represents the initial size of total heap space
# Xmx represents the maximum size of total heap space

-Xms4g
-Xmx4g
```
  - Save the changes and restart logstash to take effect
    - Amend `nano /etc/logstash/options.jvm`
    - Restart `systemctl restart logstash.service`

Reference: [elastic.co](https://www.elastic.co/guide/en/logstash/7.10/performance-troubleshooting.html)
