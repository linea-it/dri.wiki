# Cadastro de Mapas para Sky Viewer. 
Esse processo tem o objeto disponibilizar um mapa que foi previamente convertido para formato usado no Aladin,
este cadastro é manual por que não foi implementado a integração de mapas gerados fora do LIneA Portal. 

*este passo a passo considera o ambiente do DRI Colaboração.*

### Geração do Mapa

Para o ano 1, o mapa veio de [Y1A1_Gold_Footprint_and_Bad_Regions](https://cdcvs.fnal.gov/redmine/projects/des-y1/wiki/Y1A1_Gold_Footprint_and_Bad_Regions). 
O arquivo não tem o formato necessário para o Aladin, e foi adaptado com o seguinte [notebook](https://jupyter.linea.gov.br/user/ogando/notebooks/notebooks/public/Ogando/DRI/convert_badregions.ipynb).

## Copiar o Mapa para o ambiente. 
é necessário ter acesso as maquinas "deslogin" e "desportal" e ao usuário "dri". 
ao acessar desportal copiar o mapa para o diretório ```/home/dri/dri_production/archive/maps```.
este diretório se o mapa tiver classe pode ser criado um subdiretório para agrupar mapas da mesma classe. 
neste exemplo a classe é *Bad Regions* e o mapa é *y1a1_gold_1.0.3/* o diretório final ficou: ```/home/dri/dri_production/archive/maps/bad_region/y1a1_gold_1.0.3```.

## Registro usando a interface admin
está interface é acessível pela url: *https://desportal.cosmology.illinois.edu/admin/* e é necessário ter permissão para utiliza-la. 

### Registro de Processo
Um mapa é considerado um produto, e todo produto tem que ter um processo. 
neste caso por ser um mapa externo ele não tem processo mais será associado a um processo fictício.
caso não exista um processo pode seguir os passos deste link [cadastro manual de processo](https://github.com/linea-it/dri/wiki/Cadastro-Manual-de-Processo) 

### Registro de um Produto do tipo Map
* Acessar a interface *Product › Maps* clicar em Add Map
* Escolher um usuário neste exemplo *brportal*
* Escolher o processo cadastrado na etapa anterior ou escolher o processo fictício *0000* se ele já existir.
* Escolher a Classe do produto, neste exemplo *Bad Region*.
* entrar com um Internal Name e um Display Name.
* Escolher um Filtro, apesar de filtro não obrigatório para um produto é necessário para interface de exibição dos mapas. se o mapa em questão não tiver filtro escolher a opção '-' que é um placeholder.
* Marcar a flag *is Public* como true. 
* campo *Tablename* é obrigatório mais neste caso não tem tabela associada ao mapa. entrar com um valor fictício. 
* Nside neste caso o valor é 4096 estava explicito no nome do arquivo fits do mapa. 
* Ordering aceita 2 valores *nest* ou *ring* influenciam na orientação do mapa. 

![](https://github.com/linea-it/dri/blob/master/Docs/howto_cadastro_mapas/howto_maps_4.png)

### Associar o produto a um release
Está etapa é obrigatória por que a interface só exibe os mapas referentes ao release selecionado. 
Um produto pode estar associado a um ou mais releases. 
* Acessar a interface *Product › Product releases* clicar em Add Product Release
* Escolher o Produto cadastrado na etapa anterior. 
* Escolher o Release e salvar. 
![](https://github.com/linea-it/dri/blob/master/Docs/howto_cadastro_mapas/howto_maps_5.png)

### Registrar a Imagem 
Alem de cadastrar o produto é necessário registrar a imagem, para que fique disponível no Aladin.
* Acessar a Interface *Aladin › Images* clicar em *Add Image*
* Preencher o campo URL usando prefixo ```https://desportal.cosmology.illinois.edu/data/maps``` adicionar ao final da url o path onde foi copiado o mapa neste exemplo é ```/bad_region/y1a1_gold_1.0.3``` o resultado é o campo URL com o valor ```https://desportal.cosmology.illinois.edu/data/maps/bad_region/y1a1_gold_1.0.3```.

![](https://github.com/linea-it/dri/blob/master/Docs/howto_cadastro_mapas/howto_maps_6.png)