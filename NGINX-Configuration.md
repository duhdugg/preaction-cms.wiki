# Nginx Configuration for Preaction CMS

These location blocks are what you need to run Preaction CMS on a production server behind an Nginx reverse proxy.
This example assumes that Preaction CMS is running on the default port of 8999 and has been cloned to the path: `/var/www/preaction-cms`

The first block tells Nginx to pass requests to the application.
The second and third blocks are necessary to serve static and uploaded files via Nginx, which performs better than ExpressJS static middleware.

```
location / {
  proxy_pass http://localhost:8999;
  proxy_set_header Host $host;
  proxy_cache_bypass $http_upgrade;
}

location /static {
  rewrite /static/(.*)$ /$1 break;
  proxy_cache_bypass 1;
  root /var/www/preaction-cms/build/static;
}

location /uploads {
  rewrite /uploads/(.*)$ /$1 break;
  proxy_cache_bypass 1;
  root /var/www/preaction-cms/uploads;
}
```

If you need Preaction CMS to run behind a subpath on your server, you should do something such as the following.
This example makes the same assumptions as above, in addition to the `PREACTION_ROOT` environment variable being set to `/example`.

```
location /example {
  rewrite ^/example/(.*)$ /$1 break;
  proxy_pass http://localhost:8999;
  proxy_set_header Host $host;
  proxy_cache_bypass $http_upgrade;
}

location /example/static {
  rewrite /example/static/(.*)$ /$1 break;
  proxy_cache_bypass 1;
  root /var/www/preaction-cms/build/static;
}

location /example/uploads {
  rewrite /example/uploads/(.*)$ /$1 break;
  proxy_cache_bypass 1;
  root /var/www/preaction-cms/uploads;
}
```
