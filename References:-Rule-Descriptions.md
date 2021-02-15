# Rule Description 
### 1a. Retrieve Rules w/Descriptions 
- Go to your pfSense GUI and go to Firewall -> Rules.
- Ensure the rules have a description, this is the text you will see in Kibana.
- Block rules normaly have logging on, if you want to see good traffic also, enable logging for pass rules.  

### 1b. Extract rule descriptions with associated tracking number (Optional & pfSense Only)
- In pfSense and go to diganotics -> Command Prompt
- Enter the following command in the execute shell command box and click the execute button
```
pfctl -vv -sr | grep USER_RULE | sed 's/@\([^(]*\).*"USER_RULE: *\([^"]*\).*/"\1","\2"/' | sort -t ' ' -k 1,1 -u
```
The results will look something like this:
```
"55","NAT Redirect DNS"
"56","NAT Redirect DNS"
"57","NAT Redirect DNS TLS"
"58","NAT Redirect DNS TLS"
"60","BypassVPN"
```
Copy the entire results to your clipboard and past within the rule-names.csv as follows:

```
"Rule","Label"
"55","NAT Redirect DNS"
"56","NAT Redirect DNS"
"57","NAT Redirect DNS TLS"
"58","NAT Redirect DNS TLS"
"60","BypassVPN"
```

### 1c. Update the logstash configuration (Optional & pfSense Only)
- Go back to the server you installed pfELK on.
```
sudo nano /etc/pfelk/databases/rule-names.csv
```
- Paste the the results from pfSense into the first blank line after `"0","null"` 
- Example:
```
"0","null"
"1","Input Firewall Description Here
```
#### You must repeat step 1 (Rules) if you add new rules in pfSense and then restart logstash

### 1d. Update pfELK firewall interfaces
- Amend the ```20-interfaces.conf``` file 
```
sudo nano /etc/pfelk/conf.d/20-interfaces.conf
```
- Adjust the interface name(s) to correspond with your hardware (e.g. the interface below is referenced as ```igb0``` with a corresponding “Development” name for identification/filtering within pfELK).  Add/remove sections, depending on the number of interfaces.
```
    ### Change interface as desired ###
    if [interface][name] =~ /^igb0$/ {
      mutate {
        add_field => { "[interface][alias]" => "WAN" }
        add_field => { "[network][name]" => "ISP Provider" }
      }
    }
```

# Rule Sync & Generator Scripts
[Rule Generation Script](https://raw.githubusercontent.com/pfelk/pfelk/master/etc/pfelk/scripts/pfelk_rule_generator.sh)

[Rule Sync Script](https://raw.githubusercontent.com/pfelk/pfelk/master/etc/pfelk/scripts/pfelk_rule_sync.sh)
