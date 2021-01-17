# Web server setup

Running under nginx & gunicorn in debian box.

## gunicorne 
Up & running by systemd:

_/etc/systemd/system/gunicorn.socket_

```
[Unit]
Description=gunicorn socket

[Socket]
ListenStream=/run/mapa.gunicorn.sock
User=www-data

[Install]
WantedBy=sockets.target
```

_/etc/systemd/system/gunicorn.service_
```
[Unit]
Description=gunicorn daemon
Requires=gunicorn.socket
After=network.target

[Service]
PIDFile=/run/gunicorn/pid
User=www-data
Group=www-data
RuntimeDirectory=gunicorn
WorkingDirectory=/mapa/markers/
ExecStart=/mapa/env/bin/gunicorn \
          --access-logfile /mapa/logs/access.log \
          --error-logfile /mapa/logs/error.log \
          --pid /run/gunicorn/pid   \
          --env DJANGO_SETTINGS_MODULE=bob_map.settings \
          --bind unix:/run/mapa.gunicorn.sock bob_map.wsgi
ExecReload=/bin/kill -s HUP $MAINPID
ExecStop=/bin/kill -s TERM $MAINPID
PrivateTmp=true

[Install]
WantedBy=multi-user.target

```
gunicorn doesn't serve static files, let's do it by nginx.

## nginx

configure proxy for wsgi

```
location ~* ^/markers/.* {
    proxy_set_header Host $host;
    proxy_pass http://unix:/run/mapa.gunicorn.sock;
} 
    
location ~* ^/admin/.* {
    proxy_set_header Host $host;
    proxy_pass http://unix:/run/mapa.gunicorn.sock;
} 
```

for static files
```    
location /static/ {
    autoindex on;
    alias /mapa/markers/static/;
}
```

##usefull setup links
  https://simpleit.rocks/python/django/set-up-ubuntu-to-serve-a-django-website-step-by-step/
   

