# Kibana's Built-in SIEM

## Prerequisites 
- Fully configured and installation of pfELK
- X-Pack (will work without X-Pack but highly recommend X-Pack is configured)
  - Errors will appear, if X-Pack is not enabled

### Known Issues/Limitations
- Detection Alert Trend (located on the overview page) requires Machine Learning which requires the platinum or enterprise subscriptions (reference: https://www.elastic.co/subscriptions)
- pfELK data conforms to ECS and will work with SIEM but additional datasets are highly recommended to take advantage which include the following (Reference: https://www.elastic.co/guide/en/siem/guide/current/siem-overview.html):
  - Audibeat
  - Filebeat
  - Packetbeat

## 🅰️ Enabling pfELK Data

### Adding indices for SIEM
1. Navigate to ≡ (Menu) >> Stack Management (Under Management Header) >> Advanced Settings (Under Kibana Header)
2. Scroll down until you reach "Security Solution" or simply search by inputting "security" in the search window
3. Add the following, as needed, for SIEM inclusion
  - `*-pfelk-captive*, *-pfelk-dhcp*, *-pfelk-firewall*, *-pfelk-haproxy*, *-pfelk-snort*, *-pfelk-suricata*, *-pfelk-squid*, *-pfelk-unbound*`
    - Individually 
      - `*-pfelk-captive*`
      - `*-pfelk-dhcp*`
      - `*-pfelk-firewall*`
      - `*-pfelk-haproxy*`
      - `*-pfelk-snort*`
      - `*-pfelk-suricata*`
      - `*-pfelk-squid*`
      - `*-pfelk-unbound*`
  - ⚠️ Do not delete or remove default indices
4. Click "Save Changes"

5. Screen Shot Reference: ![SIEM](https://raw.githubusercontent.com/pfelk/pfelk/main/Images/wiki/SIEM-001.png)


## 🅱️ Preventing Log URLs from Crashing Kibana 
1. Navigate to ≡ >> Stack Management (Under Management Header) >> Advanced Settings (Under Kibana Header)
2. Scroll down until you reach "General" and locate "Store URLs in session storage" or simply search by inputting "security in the search window
3. Toggle option to "On"
4. Click "Save Changes"
5. Screen Shot Reference: ![SIEM](https://raw.githubusercontent.com/pfelk/pfelk/main/Images/wiki/SIEM-002.png)

## Done
⛔ No further support for Kibana's SIEM beyond pfELK data conforming too ECS.  However, any improvements are welcomed.