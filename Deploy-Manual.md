SO = CentOS 7

Foi criado um novo usuário, o /home desse usuario precisa da permissão 755 para que o apache possa ler o diretorio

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
Banco de Dados com Sqlite configurado por default.

Criar um diretório para o arquivo de banco de dados.
```
mkdir /home/<user>/db

```
Editar o arquivo api/dri/settings/<instance>.py 
colocar na variavel database o path completo para o arquivo de banco de dados.
Exemplo:
```
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.sqlite3',
        'NAME': '/home/des-dri/db/driapi_testing.db',
    }
}
```

## Inicar o banco de Dados
```
python manage.py makemigrations
python manage.py migrate

```
#### Sqlite3

Depois de Iniciar o banco de dados um arquivo .db sera criado nesse diretório, e necessario que o apache tenha permissão.

```
sudo chown <user>:apache api
sudo chown <user>:apache api/<nome_do_banco>.db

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
criar um arquivo conf para o site seguindo esta descrição [link](https://github.com/linea-it/dri/wiki/Apache-VirtualHost)


## Alterar o arquivo WSGI
alterar o arquivo wsgi para mudar o arquivo de settings padrão.
TODO isso deveria ser feito pela variavel de ambiente funciona com o server do django
mais quando é executado pelo apache não funciona.

```
os.environ.setdefault("DJANGO_SETTINGS_MODULE", "dri.settings.<environment>")
```