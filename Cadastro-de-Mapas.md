# Cadastro de Mapas para Sky Viewer. 
Esse processo tem o objeto disponibilizar um mapa que foi previamente convertido para formato usado no Aladin,
este cadastro é manual por que não foi implementado a integração de mapas gerados fora do LIneA Portal. 

*este passo a passo considera o ambiente do DRI Colaboração.*

### Geração do Mapa
TODO:

### Copiar o Mapa para o ambiente. 
é necessário ter acesso as maquinas "deslogin" e "desportal" e ao usuário "dri". 
ao acessar desportal copiar o mapa para o diretório ```/home/dri/dri_production/archive/maps```.
este diretório se o mapa tiver classe pode ser criado um subdiretório para agrupar mapas da mesma classe. 
neste exemplo a classe é *Bad Regions* e o mapa é *y1a1_gold_1.0.3/* o diretório final ficou: ```/home/dri/dri_production/archive/maps/bad_region/y1a1_gold_1.0.3```.