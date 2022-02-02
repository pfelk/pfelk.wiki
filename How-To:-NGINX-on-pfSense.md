
1. Navigate to **Diagnostics -> Edit File**
2. In the "Path to file to be edited" box type -> **/etc/inc/system.inc**
3. Click **Load**
4. Type **1345** in the ">>Go To Line#" box and press Enter
5. The view will jump to a blank line in the file
6. You will see the http config section that looks like this: 
```
http {
	include       /usr/local/etc/nginx/mime.types;
	default_type  application/octet-stream;
	add_header X-Frame-Options SAMEORIGIN;
	server_tokens off;

	sendfile        on;

	access_log      syslog:server=unix:/var/run/log,facility=local5 combined;

EOD;
```
7. Add the following below`server_tokens off:`
```
log_format  main_ext  '\$remote_addr - \$remote_user [\$time_local] "\$request" '
                      '\$status \$body_bytes_sent "\$http_referer" '
                      '"\$http_user_agent" "\$http_x_forwarded_for" '
                      '"\$host" sn="\$server_name" '
                      'rt=\$request_time '
                      'ua="\$upstream_addr" us="\$upstream_status" '
                      'ut="\$upstream_response_time" ul="\$upstream_response_length" '
                      'cs=\$upstream_cache_status';
```
8. Change the `access_log` line and replace `combined;` with `main_ext;` as in the section below 
9. The entire http section will now look like the section below 
```
http {
	include       /usr/local/etc/nginx/mime.types;
	default_type  application/octet-stream;
	add_header X-Frame-Options SAMEORIGIN;
	server_tokens off;
        log_format  main_ext  '\$remote_addr - \$remote_user [\$time_local] "\$request" '
                      '\$status \$body_bytes_sent "\$http_referer" '
                      '"\$http_user_agent" "\$http_x_forwarded_for" '
                      '"\$host" sn="\$server_name" '
                      'rt=\$request_time '
                      'ua="\$upstream_addr" us="\$upstream_status" '
                      'ut="\$upstream_response_time" ul="\$upstream_response_length" '
                      'cs=\$upstream_cache_status';

	sendfile        on;

	access_log      syslog:server=unix:/var/run/log,facility=local5 main_ext;

EOD;
```

10. Click **Save** to save the file
11.  Refer to the image below with the modified http section for reference
![Edit System inc](https://user-images.githubusercontent.com/23560313/152237553-5b037862-d5f5-4028-9abb-c2a9374424fd.png)
