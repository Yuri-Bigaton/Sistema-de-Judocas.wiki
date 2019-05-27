**Tabela de Decisão do Cenário 4 - "Adicionar Professor"**

|	|         |  01|  02|  03|  04|  
|:-----:| :------:| :-:| :-:| :-:| :-:|
|Decisão|O professor buscado é encontrado?|Sim|Não|Não|Não|
|       |Os dados obrigatórios para o cadastro foram fornecidos?|||Não|Sim|
|       |Os dados fornecidos são válidos?||||Não|
|Ação|Sistema informa que não foram encontrados resultados?||Sim|
|       |Sistema solicita que os dados sejam informados| ||Sim|
|       |Sistema solicita que os dados sejam corrigidos| | ||Sim|

## TC01
### Ambiente
-Professor já tem registro no Sistema como Aluno ou não
<br>
### Procedimento
<br>
1.1.(Se o Professor já foi registrado como Aluno) Seleciona opção "Buscar Filiado"
<br>
2.1.Insere os dados do Professor
<br>
3.1.Seleciona a opção "Buscar"
<br>
3.1.Seleciona o Professor desejado
<br>
1.2.Insere os dados do Professor
<br>
2.2.Insere as Entidades em que o Professor ministra aulas
<br>
3.2.Seleciona a opção "Confirmar Cadastro"
<br>

### Valores

|	|  Nome   | Registro CBJ| CPF| E-mail|Data Nascimento|RG|Órgão Expedidor| Fone 1|  Fone 2|
|:-----:| :------:| :----------:| :-:| :----:|:-------------:|:-:|:------------:|:-----:|:------:|
|   TC01| José | 77|is8|josé@gmail.com|08/09/1999|50954560876|SP|12345678|87654321| 

<br>

### Resultados

|	|  Mensagem| 
|:-----:| :------:|
|   TC01|Professor cadastrado com sucesso!|

<br>

## TC02
### Ambiente
-Professor não encontrado 
<br>
### Procedimento
<br>
1.Insere os dados do Professor
<br>
2.Seleciona opção "Buscar"
<br>


### Valores

|	|  Nome   | Registro CBJ| 
|:-----:| :------:| :----------:| 
|   TC02| José | 77|

<br>

### Resultados

|	|  Mensagem| 
|:-----:| :------:|
|   TC02| Nenhum Professor foi encontrado com os dados fornecidos!|

<br>

## TC03
### Ambiente
-Não possui ambiente 
<br>
### Procedimento
<br>
1.Insere os dados do Professor
<br>
2.Seleciona opção "Confirmar Cadastro"
<br>


### Valores

|	|  Nome   | Registro CBJ| CPF| E-mail|Data Nascimento|RG|Órgão Expedidor| Fone 1|  Fone 2|
|:-----:| :------:| :----------:| :-:| :----:|:-------------:|:-:|:------------:|:-----:|:------:|
|   TC03| José | 77|is8|josé@gmail.com|08/09/1999|50954560876|SP|12345678|87654321|

<br>

### Resultados

|	|  Mensagem| 
|:-----:| :------:|
|   TC03| Dados inválidos foram fornecidos!|

<br>

## TC04
### Ambiente
-Não possui ambiente 
<br>
### Procedimento
<br>
1.Não insere todos os dados do Professor
<br>
2.Seleciona opção "Confirmar Cadastro"
<br>


### Valores

|	|  Nome   | Registro CBJ| CPF| E-mail|Data Nascimento|RG|Órgão Expedidor| Fone 1|  Fone 2|
|:-----:| :------:| :----------:| :-:| :----:|:-------------:|:-:|:------------:|:-----:|:------:|
|   TC04|  | 77||josé@gmail.com|||SP|12345678|87654321|

<br>

### Resultados

|	|  Mensagem| 
|:-----:| :------:|
|   TC04| Dados obrigatórios não foram fornecidos!|

<br>