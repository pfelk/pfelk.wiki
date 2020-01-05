## Troubleshooting (pfSense/OPNsense) + Elastic Stack 

Restart services:
```
systemctl restart elasticsearch 
systemctl restart kibana 
systemctl restart logstash 
systemctl restart elasticsearch 
systemctl restart kibana 
systemctl restart logstash 
```
- Check logs for errors:
```
sudo nano /var/log/logstash/logstash-plain.log
sudo nano /var/log/elasticsearch/elasticsearch.log
```
- Check the Pipeline Viewer UI to visualize your pipeline
This feature is part of the (free) X-Pack addons.
You only need to enable monitoring for Logstash. 
To do this have the following lines in `/etc/logstash/logstash.yml`:
```
xpack.monitoring.enabled: true
xpack.monitoring.elasticsearch.hosts: [ "http://your-elasticsearch-instance:9200" ]
```
Restart Logstash
```
systemctl restart logstash
```
Go to Stack Monitoring / Logstash / Pipelines / Choose the ID of your relevant pipelines.