# Configuring pfSense / OPNsense Remote Logging

## Table of Contents
- [Remote Logging](#remote-logging)
- [pfSense](#pfsense)
- [OPNsense](#opnsense)

# Remote Logging
## pfSense
1️⃣Status>>2️⃣System Logs>>3️⃣Settings
- 4️⃣Remote Logging Options
  - Enable Remote Logging = ✔️ 
  - Source Address = `Default`
  - IP Protocol = `IPv4`
  - Remote log servers = `Enter the IP address followed by the port - e.g. 10.0.0.13:5140`
  - Remote Syslog Contents = Everything 
  - 5️⃣ - Save
  - ⚠️ Configuring for pfSense 2.5.0 will be posted upon release
  - 🖼️ [Reference Image](https://raw.githubusercontent.com/pfelk/pfelk/master/Images/wiki/prerequisite_pfSense.png)

## OPNsense

1️⃣System>>2️⃣Settings>>3️⃣Logging/Targets
- Click on the plus button ➕ 
- 4️⃣ 
  - Enabled = ✔️ 
  - Transport = `UDP(4)`
  - Applications = `select desired applications` or `everything`
  - Levels = `nothing selected`
  - Facilities = `nothing selected`
  - Hostname = `IP address of pfelk - e.g. 10.0.0.30`
  - Port = `5140`
  - Description = `User Defined - e.g. My Firewall`
  - 5️⃣ - Save
  - 🖼️ [Reference Image](https://raw.githubusercontent.com/pfelk/pfelk/master/Images/wiki/prerequisite_OPNsense.png)


# Firewall Logging
## pfSense - Logging
1️⃣Status>>2️⃣System Logs>>3️⃣Settings
- 4️⃣General Logging Options
  - Log Firewall Default Blocks = `Select as desired or all`
  - Web Server Log = ✔️ 
  - Raw Logs = `not checked`
  - Where to show rule descriptions = `Display as columns`
  - Local Logging = ✔️ - Unless you desire to have both local and remote logs
  - 5️⃣ - Save
  - ⚠️ Configuring for pfSense 2.5.0 will be posted upon release
  - 🖼️ [Reference Image](https://raw.githubusercontent.com/pfelk/pfelk/master/Images/wiki/prerequisite_pfSense_logging.png)

## OPNSense - Logging
1️⃣System>>2️⃣Settings>>3️⃣Logging
- 4️⃣ 
  - Log Firewall Default Blocks = `Select as desired or all`
  - Web Server Log = ✔️ 
  - Local Logging = ✔️ - Unless you desire to have both local and remote logs
  - 5️⃣ - Save
  - 🖼️ [Reference Image](https://raw.githubusercontent.com/pfelk/pfelk/master/Images/wiki/prerequisite_OPNsense_logging.png)