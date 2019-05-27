**Tabela de Decisão do Cenário 7 - "Adicionar Entidade"**

|	|         |  01|  02|  03| 
|:-----:| :------:| :-:| :-:| :-:|
|Decisão|O Secretário consegue finalizar o cadastro da Entidade?|Sim|Não|Não|
|       |Todos os dados necessários foram fornecidos?||Não|Sim|
|       |Os dados fornecidos são válidos?|||Não|
|Ação|O Sistema solicita que os dados necessários sejam fornecidos||Sim|
|    |O Sistema solicita que os dados fornecidos sejam corrigidos|||Sim|


## TC01
### Ambiente
-Professor cadastrado no sistema
<br>
### Procedimento
<br>
1.Insere Informações da entidade
<br>
2.Seleciona opção "Cadastrar"
<br>


### Valores

|	|  Entidade| CNPJ| Telefone 1|Telefone 2 |Rua | Numero| Bairro|Cidade| Estado|  CEP|
|:-----:| :------:| :----------:| :-:| :----:|:-------------:|:-:|:------------:|:-----:|:------:|:------:|
|   TC01| Grupo 1| 5548115212|55455541|554871254 |antonio|3|tucuruvi|Sao Paulo|SP| 00088800|

<br>

### Resultados

|	|  Mensagem| 
|:-----:| :------:|
|   TC01|Dados Cadastrados com sucesso.|

<br>

## TC02
### Ambiente
-Professor cadastrados no sistema
<br>
### Procedimento
<br>
1.Insere Informações da entidade
<br>
2.Seleciona opção "Cadastrar"
<br>


### Valores

|	|  Entidade| CNPJ| Telefone 1|Telefone 2 |Rua | Numero| Bairro|Cidade| Estado|  CEP|
|:-----:| :------:| :----------:| :-:| :----:|:-------------:|:-:|:------------:|:-----:|:------:|:------:|
|   TC02| Grupo 1| wwwew|55455541|554871254 |antonio|3|tucuruvi|Sao Paulo|SP| 00088800|

<br>

### Resultados

|	|  Mensagem| 
|:-----:| :------:|
|   TC02| Dados Inválidos|

<br>

## TC03
### Ambiente
-Professor cadastrados no sistema
<br>
### Procedimento
<br>
1.Insere Informações da entidade
<br>
2.Seleciona opção "Cadastrar"
<br>


### Valores

|	|  Entidade| CNPJ| Telefone 1|Telefone 2 |Rua | Numero| Bairro|Cidade| Estado|  CEP|
|:-----:| :------:| :----------:| :-:| :----:|:-------------:|:-:|:------------:|:-----:|:------:|:------:|
|   TC03| Grupo 1| |55455541|554871254 |antonio|3|tucuruvi|Sao Paulo|SP| 00088800|

<br>

### Resultados

|	|  Mensagem| 
|:-----:| :------:|
|   TC03| Dados obrigatórios não fornecidos|

<br>
