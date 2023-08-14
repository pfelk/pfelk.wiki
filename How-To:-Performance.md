## RAM Allocation

🌵 Take into account your system configuration. For example, a system with 8GB of ram (minimum) should take into consideration that the OS, Elasticsearch, Logstash and Kibana all need ram and thus it must be dispersed effectively.  For systems with only 8GB of ram, do not adjust the settings prescribed below as doing so may prevent the required processes from running. 

### Example Configuration:
The 8GB example leaves minimal tweaking...However, a system with 16GB of ram might look like this:
  - ~1GB for OS
  - ~1GB for Kibana
  - 4GB for Logstash
  - 8GB for Elasticsearch 
    - *NOTE* In addition to the allocated heap sizes, elasticsearch needs and works best with lots of RAM. In this particular example, there would be ~8GB for elasticsearch after OS and heap size allocations.

## Elasticsearch
- By default, the minimum and maximum size is set to 1GB. However, for production or a snappier response, it is imperative to configure the heap size for maximum Elasticsearch availability.
  - This is configured within the `jvm.options` file located `/etc/elasticsearch/jvm.options`
  - Amend and uncommit the Xms and Xmx to 1-32GB as depicted below:

```
## JVM configuration

################################################################
## IMPORTANT: JVM heap size
################################################################
##
## You should always set the min and max JVM heap
## size to the same value. For example, to set
## the heap to 8 GB, set:
##
-Xms8g
-Xmx8g
```
  - Save the changes and restart elasticsearch, to take effect
    - Amend `nano /etc/elasticsearch/jvm.options`
    - Restart `systemctl restart elasticsearch.service`

Reference: [elastic.co](https://www.elastic.co/guide/en/elasticsearch/reference/master/tune-for-indexing-speed.html)

## Logstash Memory
- Recommended heap size should be no less than 4GB and no more than 8GB. 
  - This is configured within the `jvm.options` file located `/etc/logstash/jvm.options`
  - Amend the Xms and Xmx to 4-8GB as depicted below:
```
### JVM configuration

# Xms represents the initial size of total heap space
# Xmx represents the maximum size of total heap space

-Xms4g
-Xmx4g
```
  - Save the changes and restart logstash, to take effect
    - Amend `nano /etc/logstash/jvm.options`
    - Restart `systemctl restart logstash.service`

Reference: [elastic.co](https://www.elastic.co/guide/en/logstash/7.10/performance-troubleshooting.html)


## Elasticsearch Single-Node
- If running elasticsearch as a single-node (sole instance) amend the following file `/etc/elasticsearch/elasticsearch.yml` with:
`discovery.type: single-node`

## Elasticsearch Data Location
- By default Elasticsearch will save data to `var/lib/elasticsearch` but this may be adjusted, if desired, by amending the `elasticsearch.yml` file which is located at the following by default `/etc/elasticsearch/elasticsearch.yml`. 
  - Example: the following data and logs for logstash will be stored `/var/pfelk/elasticsearch/logs` and `/var/pfelk/elasticsearch/data`
    ```
    path:
    data: /var/pfelk/elasticsearch/data
    logs: /var/pfelk/elasticsearch/logs
    ```
  - Reference: https://www.elastic.co/guide/en/cloud-enterprise/current/ece-hardware-prereq.html
