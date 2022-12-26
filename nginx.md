## main
/etc/nginx/sites-available/default - change default

/etc/nginx/sites-available/<your_conf>
ln -s /etc/nginx/sites-available/<your_conf> /etc/nginx/sites-enabled/<your_conf>

/etc/nginx/conf.d/<your_conf>.conf

/etc/nginx/nginx.conf - main conf 

## SSL

openssl s_client -connect www.godaddy.com:443