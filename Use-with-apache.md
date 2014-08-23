Enable `mod_proxy` and `mod_proxy_http` by

```bash
sudo a2enmod proxy
sudo a2enmod proxy_http
```

Create `/etc/apache2/site-available/syaro.conf` (Ubuntu) and edit

```apache
<Location "/URL_PREFIX">
    ProxyPass http://localhost:8080/URL_PREFIX
    ProxyPassReverse http://localhost:8080/URL_PREFIX

    Require all granted
</Location>
```

If you want to use basic authorization,

```apache
<Location "/URL_PREFIX">
    ...
    AuthType Basic
    AuthName "Authorization required"
    AuthUserFile /path/to/.htpasswd
    Require user USER
</Location>
```

Enable site conf

```bash
sudo a2ensite syaro.conf
```

Restart apache

```bash
sudo service apache2 restart
```

Start syaro

```bash
syaro --url-prefix="URL_PREFIX" --wikiname="WIKI_NAME" --wikiroot=/path/to/wiki
```
