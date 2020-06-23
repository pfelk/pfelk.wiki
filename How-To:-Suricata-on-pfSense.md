# pfSense truncates suricata messages.
## Reference RFC5424 and RFC3164

# Step 1
Create 02-inputs.conf
````
# 02-inputs.conf
input {
  tcp {
    port => 5544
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

# Step 5
in progress