# Nginx
## install nginx
## configure https using Let's Encrypt
## configure and enable a site for yourdomain.com
    $ cd /etc/nginx/
    $ sudo vi nginx.conf
    $ sudo vi sites-enabled/my-domain.com
    $ sudo systemctl restart nginx
## configure proxy headers
According to Keycloak directions at [reverseproxy](https://www.keycloak.org/server/reverseproxy) the following HTTP headers need to be set: `X-Forwarded-For, X-Forwarded-Proto, and "preserve the original 'Host'"`. See references below, for ways to set these headers.
## enable new configuration
Run `sudo nginx -s reload`

# References
From [Nginx X-forward headers](https://plone.lucidsolutions.co.nz/web/reverseproxyandcache/setting-nginx-http-x-forward-headers-for-reverse-proxy)

    location / {
      proxy_pass              http://upstream/;
      proxy_set_header        Host               $host;
      proxy_set_header        X-Real-IP          $remote_addr;
      proxy_set_header        X-Forwarded-For    $proxy_add_x_forwarded_for;
      proxy_set_header        X-Forwarded-Host   $host:443;
      proxy_set_header        X-Forwarded-Server $host;
      proxy_set_header        X-Forwarded-Port   443;
      proxy_set_header        X-Forwarded-Proto  https;
    }

Another link about Nginx X-forward headers https://www.loadbalancer.org/blog/nginx-and-x-forwarded-for-header/