Descrição da Api para importação de Processos e produtos

## Common
name     | type | size | Null  | Description
---------|------|------|-------| ------------------------------------- |
ticket   | Char | 6    | False | Esta chave é usada para associar o owner do processo/produto importado a um usuário |



## Process
name                | type | size | Null  | Description
--------------------|------|------|-------| ------------------------------------- |
process_name        | Char | 128  |       | Internal name do processo de origem ou nome do pipeline que o gerou |
process_id          | PositiveInteger | | | Original process_id |  
owner_username      | Char | 128  | False | Display name do proprietário original do processo. |
process_start_date  | DateTime |  |       | Data de inicio de execução do processo na origem |
process_end_date    | DateTime |  |       | Data de termino da execução do processo na origem |
process_description | Char | 128  |       | Descrição do processo ou Readme |
process_comment     | Char | 128  |       | Comentário utilizado na submissão do processo |
releases            | | | | Lista dos Releases associados ao processo ver: [{releases}](#releases)|
products            | | | | Lista de [{product}](#product) produtos do processo |

## Product
name         | type | size | Null  | Description
-------------|------|------|-------| ------------------------------------- |
type         | Char |      | False | Define qual tipo de produto está sendo importado. os tipos atualmente suportados são: [{catalog}](#catalog), [{map}](#map), [{mask}](#mask)
class        | Char | 128  | False |
name         | Char | 128  | False |
product_id   | Char | 128  |       |
display_name | Char | 128  |       |
version      | Char | 128  |       |
description  | Char | 1024 |       |
scheme       | Char | 128  |       |
table        | Char | 128  |       |
releases     |      |      |       | Lista dos Releases associados ao produto ver: [{releases}](#releases)|
fields       |      |      |       |

## Catalog
name         | type | size | Null  | Description
-------------|------|------|-------| ------------------------------------- |
scheme       | Char | 128  |       | Schema name da tabela no banco de catalogos quando houver. 
table        | Char | 128  | False | Table name no banco de catalogos.

## Map
name         | type                 | size | Null  | Description
-------------|----------------------|------|-------| ------------------------------------- |
scheme       | Char                 | 128  |       | Schema name da tabela no banco de catalogos quando houver. 
table        | Char                 | 128  | False | Table name no banco de catalogos.
filter       | Char                 | 3    |       | Banda ex: g, r, i, z, Y ... Todos os valores disponíveis podem ser obtidos na Api projecthost/filters/.
nside        | PositiveSmallInteger |      | False | valores aceitos para nsize: [16, 32, 64, 128, 256, 512, 1024, 2048, 4096].
ordering     | Char                 | 8    | False | valores aceitos para ordering: [ring, nest].

## Mask


### Releases
Este atributo possui o mesmo comportamento para processo ou produto, usa o internal_name de um release para fazer a ligação entre o processo ou produto com o release. os valores aceitos podem ser obtidos na Api projecthost/releases.
deve ser sempre uma lista mesmo que só tenha um release o valor deve ser passado como array. ex:
`"releases": ["y3a1_coadd_test_01"]`