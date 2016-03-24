# Deploy Manual 

SO = CentOS 7

Foi criado um novo usuario, o home desse usuario precisa da permissão 755 para que o apache possa ler o diretorio

## Criar o virtualenv
```
virtualenv -p python3 env
source env/bin/activate
```

## setar variavel de ambiente
<environment> pode ser development, testing ou production
```
export DJANGO_SETTINGS_MODULE=dri.settings.<environment>
echo $DJANGO_SETTINGS_MODULE
```

## Fazer o clone do repositorio
```
git clone https://github.com/linea-it/dri.git api
```

## Instalar dependencia
```
cd api/
pip install -r requirements.txt
```

## Configurar o Banco de Dados
A configuração do banco de dados esta no arquivo setado na variavel de ambiente
alterar a diretriz DATABASES

### Mysql

### PSQL


### Sqlite3
Banco de Dados com Sqlite já esta configurado por default.

## Inicar o banco de Dados
```
python manage.py makemigrations
python manage.py migrate

```
### Sqlite3
Alterar pemissao do arquivo sqlite3 para que o apache possa acessar.
```
chmod 777 <databasename>.db
```

## Criar super usuario
```
python manage.py createsuperuser
```

## Criar os arquivos staticos
```
python manage.py collectstatic
```

## Iniciar o Servidor
OBS: Esse servidor apenas para testes, acesse o endereço passado pelo comando
no navegador para ver se esta tudo ok.
```
python manage.py runserver <HOST>:<PORT>
```
depois de testar saia do servidor com CONTROL-C.

## Configuração do Apache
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

## Alterar o arquivo WSGI
alterar o arquivo wsgi para mudar o arquivo de settings padrão.
TODO isso deveria ser feito pela variavel de ambiente funciona com o server do django
mais quando é executado pelo apache não funciona.

```
os.environ.setdefault("DJANGO_SETTINGS_MODULE", "dri.settings.<environment>")
```