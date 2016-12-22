# Setting up Varnish for local development

We'll run varnish on :80 and apache on :8080

1. Run:
 ```
brew install varnish
```

2. Copy https://git.unl.edu/tsteiner2/unl-cms-varnish-config/blob/master/unlcms.vcl to /usr/local/etc/varnish/unlcms.vcl and change the ports on at the top to:

 ```
vcl 4.0;

import std;

backend default {
        .host = "127.0.0.1";
        .port = "8080";
        .connect_timeout = 600s;
        .first_byte_timeout = 600s;
        .between_bytes_timeout = 600s;
}

backend static {
        .host = "127.0.0.1";
        .port = "80";
}
```

3. Modify /usr/local/etc/varnish/unlcms.vcl and add the following to the appropriate existing subroutines:

 ```
acl purge {
	"127.0.0.1";
}

sub vcl_recv {
  # Only allow PURGE requests from IP addresses in the 'purge' ACL.
  if (req.method == "PURGE") {
    if (!client.ip ~ purge) {
      return (synth(405, "Not allowed."));
    }
    return (purge);
  }

  # Only allow BAN requests from IP addresses in the 'purge' ACL.
  if (req.method == "BAN") {
   	# Same ACL check as above:
    if (!client.ip ~ purge) {
      return (synth(403, "Not allowed."));
    }

    # Logic for the ban, using the Cache-Tags header. For more info
    # see https://github.com/geerlingguy/drupal-vm/issues/397.
    if (req.http.Cache-Tags) {
      ban("obj.http.Cache-Tags ~ " + req.http.Cache-Tags);
    }
    else {
      return (synth(403, "Cache-Tags header missing."));
    }

    # Throw a synthetic page so the request won't go to the backend.
    return (synth(200, "Ban added."));
  }
}

sub vcl_backend_response {
  set beresp.http.X-Url = bereq.url;
  set beresp.http.X-Host = bereq.http.host;
}
```

4. edit apache conf and change it to:
 ```
Listen 8080
```

5. Run in the foreground:
 ```
sudo /usr/local/sbin/varnishd -n /usr/local/var/varnish -f /usr/local/etc/varnish/unlcms.vcl -s malloc,1G -T 127.0.0.1:2000 -a 0.0.0.0:80 -F
```

6. Enjoy

Notes:
* https://github.com/unlcms/UNL-CMS-2/pull/28
* https://gist.github.com/tlemburg/ee448dcd6ffab3dcde87b89e927ace2a