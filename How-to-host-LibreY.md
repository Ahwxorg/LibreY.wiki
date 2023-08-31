> This page is copied from hnhx/librex

These instructions are for Debian GNU/Linux but it should be similar on all GNU/Linux distros and *BSD systems.

Install the packages

```sh
sudo apt install php php-fpm php-dom php-curl php-apcu nginx git
```

Clone LibreY

```sh
git clone https://github.com/Ahwxorg/LibreY.git
```

Rename the config and opensearch file

```sh
cd librey
mv config.php.example config.php
mv opensearch.xml.example opensearch.xml
```

Change opensearch.xml to point to your domain

```sh
sed -i 's/http:\/\/localhost:80/https:\/\/your.domain/g' opensearch.xml
```

Example nginx config

```sh
server {
        listen 80;

        server_name your.domain;

        root /var/www/html/LibreY;
        index index.php;

        location ~ \.php$ {
               include snippets/fastcgi-php.conf;
               fastcgi_pass unix:/run/php/php-fpm.sock;
        }
}
```

You could also remove the php extension, which is optional. Add this code inside the `server {}` block.

```sh
location / {
       try_files $uri $uri/ @extensionless-php;
}

location @extensionless-php {
       rewrite ^(.*)$ $1.php last;
}
```

Start php-fpm and nginx

```sh
sudo systemctl enable --now php-fpm nginx
```

Now LibreY should be running!