## Rule Generator
[**pfelk_rule_generator.sh**](https://raw.githubusercontent.com/pfelk/pfelk/master/etc/pfelk/scripts/pfelk_rule_generator.sh)
This script allows you to create a file containing the descriptions of your rules.
A copy/paste to pfELK is necessary.

OPNsense/pfSense SSH:
```
curl -LJO https://raw.githubusercontent.com/pfelk/pfelk/master/etc/pfelk/scripts/pfelk_rule_generator.sh; chmod +x pfelk_rule_generator.sh
```
Then
```
./pfelk_rule_generator.sh
```

From pfSense GUI:
```
curl -LJO https://raw.githubusercontent.com/pfelk/pfelk/master/etc/pfelk/scripts/pfelk_rule_generator.sh; chmod +x pfelk_rule_generator.sh ; ./pfelk_rule_generator.sh --pf-opt1
```

## Rule Sync
[**pfelk_rule_sync.sh**](https://raw.githubusercontent.com/pfelk/pfelk/master/etc/pfelk/scripts/pfelk_rule_sync.sh) **(ONLY OPNsense)**
This script allows you to automatically update your pfelk server (using SSH) each time a change is made to the rules under OPNsense.
You need a **SSH key** between OPNsense and pfELK.

```
curl -LJO https://raw.githubusercontent.com/pfelk/pfelk/master/etc/pfelk/scripts/pfelk_rule_generator.sh; chmod +x pfelk_rule_generator.sh
```
Then
```
./pfelk_rule_generator.sh --install-sync
```

### References
- Pull Request [#175](https://github.com/pfelk/pfelk/pull/175)
- Pull Request [#163](https://github.com/pfelk/pfelk/pull/163)
- Created by [ShagoY](https://github.com/ShagoY)