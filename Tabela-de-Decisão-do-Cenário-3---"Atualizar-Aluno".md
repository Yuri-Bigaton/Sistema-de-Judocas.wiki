**Tabela de Decisão do Cenário 3 - "Atualizar Aluno"**

|	|         |  01|  02|  03|  04|  
|:-----:| :------:| :-:| :-:| :-:| :-:|
|Decisão|O Secretário sabe o número de registro do aluno?|Sim|Não|Sim|Sim|
|       |Os dados obrigatórios para a atualização foram fornecidos?|||Não|Sim|
|       |Os dados fornecidos são válidos?||||Não|
|Ação|Secretário é redirecionado para a tela de busca de alunos?||Sim|
|       |Sistema solicita que os dados sejam fornecidos?| | |Sim|
|       |Sistema solicita que os dados sejam corrigidos| | ||Sim|

<br>

## TC01
### Ambiente
-Alunos cadastrados no sistema
<br>
### Procedimento
<br>
1.Insere Informações do aluno (Nome ou Registro)
<br>
2.Seleciona opção "Atualizar"
<br>


### Valores

|	|  Nome   | Registro CBJ| CPF| E-mail|Data Nascimento|RG|Órgão Expedidor| Fone 1|  Fone 2|
|:-----:| :------:| :----------:| :-:| :----:|:-------------:|:-:|:------------:|:-----:|:------:|
|   TC01| Aline| 55|32132132155|aline@gmail.com|22/09/2011|501245547|SP|(11)5444-2244|(11)5444-8544| 

<br>

### Resultados

|	|  Aluno| 
|:-----:| :------:|
|   TC01|Dados Atualizados com sucesso.|

<br>

## TC02
### Ambiente
-Alunos cadastrados no sistema
<br>
### Procedimento
<br>
1.Insere Informações do aluno
<br>
2.Seleciona opção "Buscar"
<br>


### Valores

|	|  Nome   | Registro CBJ| 
|:-----:| :------:| :----------:| 
|   TC02| Aline| |

<br>

### Resultados

|	|  Alunos| 
|:-----:| :------:|
|   TC02| Aline|

<br>

## TC03
### Ambiente
-Alunos cadastrados no sistema
<br>
### Procedimento
<br>
1.Insere Informações do aluno
<br>
2.Seleciona opção "Buscar"
<br>


### Valores

|	|  Nome   | Registro CBJ| CPF| E-mail|Data Nascimento|RG|Órgão Expedidor| Fone 1|  Fone 2|
|:-----:| :------:| :----------:| :-:| :----:|:-------------:|:-:|:------------:|:-----:|:------:|
|   TC03| Aline| 55adwada|22|aline@gmail.com|22/09/1995|501245547|SP|(11)5444-8544| 222|

<br>

### Resultados

|	|  Mensagem| 
|:-----:| :------:|
|   TC03| Dados Inválidos|

<br>

## TC04
### Ambiente
-Alunos cadastrados no sistema
<br>
### Procedimento
<br>
1.Insere Informações do aluno
<br>
2.Seleciona opção "Buscar"
<br>


### Valores

|	|  Nome   | Registro CBJ| CPF| E-mail|Data Nascimento|RG|Órgão Expedidor| Fone 1|  Fone 2|
|:-----:| :------:| :----------:| :-:| :----:|:-------------:|:-:|:------------:|:-----:|:------:|
|   TC04| Aline| ||aline@gmail.com|22/09/1995|501245547|SP||(11)5444-8544| 

<br>

### Resultados

|	|  Mensagem| 
|:-----:| :------:|
|   TC04| Dados obrigatórios não fornecidos|

<br>