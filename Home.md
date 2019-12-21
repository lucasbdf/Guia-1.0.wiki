
Guia do desenvolvedor 1.0

1.Nomenclatura
Pode parecer simples mas os nomes que damos as coisas no nosso código fazem muita diferença, nomes são muito importantes. Para termos um código limpo devemos nomear variáveis, funções, parâmetros, classes ou métodos de acordo com suas funcionalidades, sempre prezando pela precisão. Devemos passar a ideia central , criando um nome bem descritivo,  não se importando para o tamanho do nome. Uma boa dica é usar verbos para métodos/funções, expressando a finalidade e substantivos para as classes e objetos.

2.Comentários
Uma prática bastante comum nos códigos atuais é a falta de comentários ou o excesso, encontrar um ponto de equilíbrio tem sido algo dificultoso na maioria dos desenvolvedores. Os comentários devem ser precisos, comente só o necessário e sempre revise seu comentário para saber se ainda é pertinente.

3.A importância do DRY
DRY - Don't Repeat Yourself, não se repita, Esse conceito criado pelo Robert, basicamente nos diz para evitar ambiguidades, não deve existir duas partes do programa com a mesma função. A medida que o código cresce e se torna mais complexo, fica cada vez mais difícil gerir essas repetições. Uma dica para evitar esse problema é utilizar corretamente  a técnica de responsabilidade única, para cada função devemos utilizar apenas uma parte da função.

4.Clean Test
Sabemos que os testes são uma parte muito importante do software, um verdadeiro código limpo só acontece quando há a validação limpa desse código, para isso devemos seguir um conjunto de regras, o FIRST (Fast, Indepedent, Repeatable, Self-validation, Timely):

•Rapidez - os testes devem ser rápidos para que possam ser executados diversas vezes.

•Independência - quando testes são dependentes, uma falha pode causar um efeito dominó dificultando a análise individual.

•Repetitividade - deve ser possível repetir o teste em qualquer ambiente.

•Auto Validação - bons testes possuem como resultado respostas do tipo “verdadeiro” ou “falso”. Caso contrário, a falha pode se tornar subjetiva.

•Pontualidade - os testes precisam ser escritos antes do código de produção, onde os testes serão aplicados. Caso contrário, o código pode ficar complexo demais para ser testado ou até pode ser que o código não possa ser testado.


5.Refatoração
Uma das coisas mais importantes para o código é a refatoração, ela deve ser constante, a medida que o tempo passa, o código se torna mais complexo e mais complicado de refatorar. Pensamentos de que refatorar é perda de tempo ou de que não devemos mexer no que está certo são falaciosos, porem devemos usar essa prática com muito cuidado para não se estragar o código ou deixá-lo pior
