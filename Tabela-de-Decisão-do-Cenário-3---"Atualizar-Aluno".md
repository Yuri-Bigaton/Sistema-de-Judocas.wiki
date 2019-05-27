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
2.Seleciona opção "Atualizar Dados"
<br>


### Valores

|	|  Nome   | Registro FPIJ| 
|:-----:| :------:| :----------:| 
|   TC01| Aline | 5|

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
|   TC02| Aline | 55|

<br>

### Resultados

|	|  Mensagem| 
|:-----:| :------:|
|   TC02| Nenhum aluno foi encontrado com os dados fornecidos!|

<br>