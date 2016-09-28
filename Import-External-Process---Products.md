Descrição da Api para importação de Processos e produtos

## Common
name     | type | size | Null  | Description
---------|------|------|-------| ------------------------------------- |
ticket   | Char | 6    | False | Esta chave é usada para associar o owner do processo/produto importado a um usuário |



## Process
name                | type | size | Null  |
--------------------|------|------|-------| 
process_name        | Char | 128  |       |
process_id          | PositiveInteger |   |
owner_username      | Char | 128  | False |
process_start_date  | DateTime |  | 
process_end_date    | DateTime |  |
process_description | Char | 128  |
process_comment     | Char | 128  |
releases            | | |
products            | | |
