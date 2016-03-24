Criar um arquivo de configuracao para virtual Host

```
vim /etc/httpd/conf.d/dri.conf

LoadModule wsgi_module modules/mod_wsgi.so
<VirtualHost *:80>

    ErrorLog /home/des-dri/dri_error.log
    CustomLog /home/des-dri/dri_access.log combined

    # Django wsgi
    <Directory /home/des-dri/api/dri>
        <Files wsgi.py>
            Require all granted
        </Files>
    </Directory>

    WSGIDaemonProcess dri python-path=/home/des-dri/api:/home/des-dri/env/lib/python3.4/site-packages
    WSGIProcessGroup dri
    WSGIScriptAlias /dri/api /home/des-dri/api/dri/wsgi.py

    # Django Static files
    Alias /static /home/des-dri/api/dri/static
    <Directory /home/des-dri/api/dri/static>
        Require all granted
    </Directory>

</VirtualHost>
```