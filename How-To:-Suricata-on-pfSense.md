# pfSense truncates suricata messages.
## Reference RFC5424 and RFC3164

# Step 1
Create 02-inputs.conf
````
# 02-inputs.conf
input {
  tcp {
    port => 5141
  }
}

filter {
  if [host] == "192.168.0.1" {
    mutate {
      add_tag => [ "pf", "Ready" ]
    }
  }
  if "pf" in [tags] {
    grok {
      match => { "message" => "<(?<[event][id]>.*)>%{SYSLOGTIMESTAMP:[event][created]}\s+(%{HOSTNAME:[hostname]}\s+)?%{DATA:labels}(?:\[%{POSINT:[event][id]}\])?: %{GREEDYDATA:pf_message}" }   
    }
  }
}
````

# Step 2
In the Suricata configuration, change the EVE output from Syslog to File. This will start writing logs to a local file on your pfSense system, which we can then use Syslog-NG to read and forward on.

![](https://github.com/3ilson/pfelk/raw/master/Images/wiki/pfSense-Suricata%232.png)

# Step 3
Install syslog-NG from the pfSense package library

![](https://github.com/3ilson/pfelk/raw/master/Images/wiki/pfSense-Suricata%233.png)

# Step 4
Enable syslog-NG

![](https://github.com/3ilson/pfelk/raw/master/Images/wiki/pfSense-Suricata%234.png)

On the General tab, tick the option to enable syslog-NG and save the configuration. 
![](https://github.com/3ilson/pfelk/raw/master/Images/wiki/pfSense-Suricata%235.png)


Go to the "Advanced tab"
Syslog-NG is comprised of three components. An input, processor and output.

![](https://github.com/3ilson/pfelk/raw/master/Images/wiki/pfSense-Suricata%236.png)

# Step 5
The following example uses a wildcard pattern to find any files in sub-directories called eve.json. You can probably remove the program-override option if not needed for your scenario. This simply tags the "program" field in logstash with "suricata".

## Step 5a 
Add a new object using the "Add" button. Set the name to "Suricata", the Object Type as "Source" and populate with the code included below.

#### Object Type: Source
#### Object Name: Suricata
#### Object Parameters:

````
{
  wildcard-file(
    base-dir("/var/log/suricata")
    filename-pattern("eve.json")
    recursive(yes)
    follow-freq(1)
    program-override("suricata")
    flags(no-parse)
  );
};
````
The host-override parameter may be required if Syslog-NG doesn't send the host as the source IP. This overrides the host value for the events when coming into logstash.

![](https://github.com/3ilson/pfelk/raw/master/Images/wiki/pfSense-Suricata%237.png)

## Step 5b
Add another object, this time as an object type of "Log".

#### Object Type: Log
#### Object Name: Suricata
#### Object Parameters:

````
{
    source(Suricata);
    destination(Suricata);
};
````
![](https://github.com/3ilson/pfelk/raw/master/Images/wiki/pfSense-Suricata%238.png)

## Step 5c
Add the final object, this time as an object type of "Destination"

#### Object Type: Destination
#### Object Name: Suricata
#### Object Parameters:

````
{
   tcp("logstash.local"
   port(5141)
   failover( servers("192.168.0.10", "10.0.0.10") )
   );
};
````
The ````failover( servers("192.168.0.10", "10.0.0.10") )```` parameter is only required where you have multiple logstash instances you want to send to. This doesn't duplicate logs, simply loadbalances endpoints.

![](https://github.com/3ilson/pfelk/raw/master/Images/wiki/pfSense-Suricata%239.png)

## Step 6 (Optional)

If you have previously installed syslog-NG, you'll need to untick the following checkbox depicted below:

![](https://github.com/3ilson/pfelk/raw/master/Images/wiki/pfSense-Suricata%2310.png)