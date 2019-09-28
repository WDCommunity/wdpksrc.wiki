## Public access to WD web

Normally, the WD web interface is only available in the local network. Run this script to remove that limitation.

```bash
#!/bin/sh

CONFIG=/usr/local/apache2/conf/httpd.conf
sed -i -e '/<RequireAny>/{N;N;N;d}' $CONFIG

kill -HUP $(pidof httpd)
```

## Disable HTTPS for WD web

I prefer running a more up-to-date version of nginx instead of apache.
I'm using apache for the WD firmware only on port 80 (not portforwarded in the router) and nginx for my own projects on https port 443 (portforwarded in my router).

TODO: add script
