**Tabela de Decisão do Cenário 9 - "Atualizar Entidade"**

|	|         |  01|  02|  03| 
|:-----:| :------:| :-:| :-:| :-:|
|Decisão|O Secretário sabe o número de registro da Entidade?|Não|Sim|Sim|
|       |O Secretário consegue atualizar os dados da Entidade?| |Não|Não|
|       |Todos os dados foram inseridos?| |Não|Sim|
|       |Os dados fornecidos são válidos?| ||Não|
|Ação|O Sistema redireciona o Secretário para o cenário "Buscar Entidade"|Sim|
||O Sistema solicita que os dados necessários sejam fornecidos||Sim|
||O Sistema solicita que os dados fornecidos sejam corrigidos|||Sim|


## TC01
### Ambiente
- Já existem entidades cadastradas no sistema
<br>
### Procedimento
<br>
1.Seleciona opção "Atualizar Entidade"
<br>
2.Insere o número de registro da Entidade
<br>
3.Insere os novos dados da Entidade
<br>
4.Seleciona a opção "Atualizar Dados"
<br>

### Valores

|	|  Nome   |
|:-----:| :------:| 
|   TC01| Academia 1 |

<br>

### Resultados

|	|  Mensagem| 
|:-----:| :------:|
|   TC01|Entidade alterada com sucesso!|

<br>

## TC02
### Ambiente
- Já existem entidades cadastradas no sistema (Secretário não sabe o número de registro da Entidade)
<br>
### Procedimento
<br>
1.Seleciona opção "Procurar Entidade"
<br>
2.Insere os dados da Entidade
<br>
3.Seleciona a opção "Buscar"
<br>
4.Seleciona a Entidade desejada
<br>

### Valores

|	|  Nome   |
|:-----:| :------:| 
|   TC02| Academia 1 |

<br>

### Resultados

|	|  Mensagem| 
|:-----:| :------:|
|   TC02|Entidade alterada com sucesso!|

<br>

## TC03
### Ambiente
- Já existem entidades cadastradas no sistema 
<br>
### Procedimento
<br>
1.Seleciona opção "Atualizar Entidade"
<br>
2.Insere o número de registro da Entidade
<br>
3.Insere os novos dados da Entidade
<br>
4.Seleciona a opção "Atualizar Dados"
<br>

### Valores

|	|  Entidade  | CNPJ| Telefone 1|Telefone 2|
|:-----:| :------:|:------:|:------:|:------:| 
|   TC03| *&& |}{)*|^}^:| |

<br>

### Resultados

|	|  Mensagem| 
|:-----:| :------:|
|   TC03|Dados inválidos foram fornecidos!|

<br>

## TC04
### Ambiente
- Já existem entidades cadastradas no sistema 
<br>
### Procedimento
<br>
1.Seleciona opção "Atualizar Entidade"
<br>
2.Insere o número de registro da Entidade
<br>
3.Insere os novos dados da Entidade
<br>
4.Seleciona a opção "Atualizar Dados"
<br>

### Valores

|	|  Entidade  | CNPJ| Telefone 1|Telefone 2|
|:-----:| :------:|:------:|:------:|:------:| 
|   TC04|  | | | |

<br>

### Resultados

|	|  Mensagem| 
|:-----:| :------:|
|   TC04|Dados obrigatórios não foram fornecidos!|

<br>