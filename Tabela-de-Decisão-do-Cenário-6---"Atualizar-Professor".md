**Tabela de Decisão do Cenário 6 - "Atualizar Professor"**

|	|         |  01|  02|  03| 
|:-----:| :------:| :-:| :-:| :-:|
|Decisão|O Secretário sabe o número de registro do Professor?|Não|Sim|Sim|
|       |O Secretário consegue atualizar os dados do Professor?| |Não|Não|
|       |Todos os dados foram inseridos?| |Não|Sim|
|       |Os dados fornecidos são válidos?| ||Não|
|Ação|O Sistema redireciona o Secretário para o cenário "Buscar Professor"|Sim|
||O Sistema solicita que os dados necessários sejam fornecidos||Sim|
||O Sistema solicita que os dados fornecidos sejam corrigidos|||Sim|

<br>

## TC01
### Ambiente
-Professor cadastrado no sistema
<br>
### Procedimento
<br>
1.Insere Informações do professor (Nome ou Registro)
<br>
2.Seleciona opção "Atualizar"
<br>


### Valores

|	|  Nome   | Registro CBJ| CPF| E-mail|Data Nascimento|RG|Órgão Expedidor| Fone 1|  Fone 2|
|:-----:| :------:| :----------:| :-:| :----:|:-------------:|:-:|:------------:|:-----:|:------:|
|   TC01| Yuri| 55|32132132155|yuri@gmail.com|22/09/2011|501245547|SP|(11)5444-2244|(11)5444-8544| 

<br>

### Resultados

|	|  Professor| 
|:-----:| :------:|
|   TC01|Dados Atualizados com sucesso.|

<br>

## TC02
### Ambiente
-Professor cadastrados no sistema
<br>
### Procedimento
<br>
1.Insere Informações do professor
<br>
2.Seleciona opção "Buscar"
<br>


### Valores

|	|  Nome   | Registro CBJ| 
|:-----:| :------:| :----------:| 
|   TC02| Yuri| |

<br>

### Resultados

|	|  Professor| 
|:-----:| :------:|
|   TC02| Aline|

<br>

## TC03
### Ambiente
-Professor cadastrados no sistema
<br>
### Procedimento
<br>
1.Insere Informações do professor
<br>
2.Seleciona opção "Buscar"
<br>


### Valores

|	|  Nome   | Registro CBJ| CPF| E-mail|Data Nascimento|RG|Órgão Expedidor| Fone 1|  Fone 2|
|:-----:| :------:| :----------:| :-:| :----:|:-------------:|:-:|:------------:|:-----:|:------:|
|   TC03| Yuri| 55adwada|22|aline@gmail.com|22/09/1995|501245547|SP|(11)5444-8544| 222|

<br>

### Resultados

|	|  Mensagem| 
|:-----:| :------:|
|   TC03| Dados Inválidos|

<br>

## TC04
### Ambiente
-PRofessor cadastrados no sistema
<br>
### Procedimento
<br>
1.Insere Informações do professor
<br>
2.Seleciona opção "Buscar"
<br>


### Valores

|	|  Nome   | Registro CBJ| CPF| E-mail|Data Nascimento|RG|Órgão Expedidor| Fone 1|  Fone 2|
|:-----:| :------:| :----------:| :-:| :----:|:-------------:|:-:|:------------:|:-----:|:------:|
|   TC04| Yuri| ||aline@gmail.com|22/09/1995|501245547|SP||(11)5444-8544| 

<br>

### Resultados

|	|  Mensagem| 
|:-----:| :------:|
|   TC04| Dados obrigatórios não fornecidos|

<br>

