**Tabela de Decisão do Cenário 1 - "Adicionar Aluno"**

|	|         |  01|  02|  03|
|:-----:| :------:| :-:| :-:| :-:| 
|Decisão|O aluno/professor inseriu todos os dados necessários?|Sim|Sim|Não|
|| O aluno/professor forneceu os dados corretamente|Sim|Não||
|       |         |    | |    |
|       |         |    | |    |
|       |         |    | |    |
|Ação|Sistema solicita correção de dados||Sim|
|       |Sistema solicita dados não fornecidos| | |Sim|
|       |         |    | |    |

## TC01
### Ambiente
-Não possui ambiente
<br>
### Procedimento
<br>
1.Insere Informações do aluno
<br>
2.Seleciona opção "Confirmar cadastro"
<br>


### Valores

|	|  Nome   | Registro CBJ| CPF| E-mail|Data Nascimento|RG|Órgão Expedidor| Fone 1|  Fone 2|
|:-----:| :------:| :----------:| :-:| :----:|:-------------:|:-:|:------------:|:-----:|:------:|
|   TC01| Aline | 55|02833354599|aline@gmail.com|22/09/1995|501245547|SP|(11)5454-7584|(11)5444-8544| 

<br>

### Resultados

|	|  Mensagem| 
|:-----:| :------:|
|   TC01| Aluno cadastrado com sucesso!|

<br>

## TC02
### Ambiente
-Não possui ambiente
<br>
### Procedimento
<br>
1.Insere Informações do aluno
<br>
2.Seleciona opção "Confirmar cadastro"
<br>


### Valores

|	|  Nome   | Registro CBJ| CPF| E-mail|Data Nascimento|RG|Órgão Expedidor| Fone 1|  Fone 2|
|:-----:| :------:| :----------:| :-:| :----:|:-------------:|:-:|:------------:|:-----:|:------:|
|   TC02| Aline | 55|ee2|alinegmail.com|22/09/1995|501245547|SP|8787|(11)5444-8544| 

<br>

### Resultados

|	|  Mensagem| 
|:-----:| :------:|
|   TC02| Dados Inválidos!|

<br>

## TC03
### Ambiente
-Não possui ambiente
<br>
### Procedimento
<br>
1.Insere Informações do aluno
<br>
2.Seleciona opção "Confirmar cadastro"
<br>


### Valores

|	|  Nome   | Registro CBJ| CPF| E-mail|Data Nascimento|RG|Órgão Expedidor| Fone 1|  Fone 2|
|:-----:| :------:| :----------:| :-:| :----:|:-------------:|:-:|:------------:|:-----:|:------:|
|   TC03| Aline | 55||aline@gmail.com|22/09/1995|501245547|SP||(11)5444-8544| 

<br>

### Resultados

|	|  Mensagem| 
|:-----:| :------:|
|   TC03| Dados obrigatórios não foram fornecidos|