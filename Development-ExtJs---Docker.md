
Container com Sencha CMD 


Executar o comando dentro do diretório frontend que é o diretório workspace do ExtJs. 
Montar o diretório workspace no diretório /code, expor a porta 1841 e setar o workdir para o diretório do app. 
obs: neste contexto o desenvolvimento é um app em cada container. 

```
docker run --rm -v $(pwd):/code -p 1841:1841 --workdir /code/sky sencha_cmd app watch
```
Explicando: 

**-v $(pwd):/code**  : Montando o diretório workspace (dri/frontend) neste diretório tem os arquivos do framework e todos os apps. 

**-p 1841:1841**  : Expondo o porta do sencha comand watch para a maquina local. 

**--workdir /code/sky** : Configurar o container para executar os comandos no diretório do app.

**sencha_cmd** : Nome do container neste exemplo (sencha_cmd)

**app watch** : Comando a ser executado no container, o container esta configurado para todo comando ser passado direto para o sencha cmd. ( o comando completo seria 'sencha app watch' ou 'sencha app build' )

 