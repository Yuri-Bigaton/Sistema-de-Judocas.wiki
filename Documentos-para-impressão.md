**DIAGRAMA DE CLASSES REFINADO**
<a href="https://imgur.com/xZ9M5xN"><img src="https://i.imgur.com/xZ9M5xN.png" title="source: imgur.com" /></a>

**MODELO DE DOMÍNIO**

<a href="https://imgur.com/wgwgrWn"><img src="https://i.imgur.com/wgwgrWn.png" title="source: imgur.com" /></a>

**Observações:**

1.	No Sistema haverá cadastro de alunos e professores. As duas entidades possuem atributos em comum que foram colocados na classe Filiado.
2.	Foi preferido agregação ao invés de herança devido às associações das classes. Um aluno pode ser “promovido” a professor, e nesse caso ele deverá continuar com o mesmo número de filiado. No sistema deverá ser cadastrado um professor, relacionando-o a um filiado (aluno) já cadastrado no sistema. Um professor poderá se associar com várias entidades, enquanto um aluno só pode se associar com uma.

**DIAGRAMA DE COMUNICAÇÂO (OU COLABORAÇÃO)**
<a href="https://imgur.com/opqZX0n"><img src="https://i.imgur.com/opqZX0n.png" title="source: imgur.com" /></a>
**Observação:**
3.	Diagrama para o caso de uso “Cadastrar Aluno”.
4.	Os outros casos de uso são semelhantes, mundando a apenas as classes

**DIAGRAMA DE CASOS DE USO**
<a href="https://imgur.com/0KNBCW1"><img src="https://i.imgur.com/0KNBCW1.png" title="source: imgur.com" /></a>