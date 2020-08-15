1. **pfSense/OPNSense web GUI**: You have limited options to visualize and even search for certain log entries with the vanilla web interface provided by default. With **pfelk**, you can search by any of the GROK parsed fields of your events near-real-time leveraging Elasticsearch. You can freely customize the visualizations included with **pfelk**.
2. **Using Filebeat with official Kibana dashboards**: To use these, you have to compile your own Filebeat on freeBSD. Eventually you can reach the limitations of the dashboards provided at index level. When using **pfelk** you don't have to compile anything since it uses the integrated forwarder. 
3. **Graylog**: To observe your firewall traffic in its full extent with Graylog, you have to use and additional compnent, Grafana (with Elasticsearch datasource) to have useful visualizations. With **pfelk** you don't have to rely on any other additional components beside the ELK stack.
4. **Splunk**: There are some solutions to incorporate your firewall traffic into Splunk, but these are mostly dated projects, with no real support/user base. Using **pfelk**, you have a stable community and support, making continuous changes to improve the solution.

Additional benefits when utilizing **pfelk**:
* Ability to deploy the stack using ansible-playbook configuration management
  * For further details please visit: https://github.com/3ilson/ansible-pfelk
* Ability to deploy the stack running on Docker containers
  * For further details please visit: https://github.com/3ilson/docker-pfelk
* All the aforementioned deployments are covered with a CI pipeline
  * You can check these here: https://travis-ci.org/github/3ilson