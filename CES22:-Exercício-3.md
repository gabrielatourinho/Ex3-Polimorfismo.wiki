# Exercício 3: Polimorfismo

Foi construído um exemplo para ilustrar o polimorfismo

## Superclasse Funcionario e Subclasse Gerente

O código consiste em uma **superclasse Funcionario**, cujos atributos são nome, cpf e salário e cujos métodos são referentes a setar e acessar esses atributos. Além disso, há o método _getBonificacao()_ que para a classe _Funcionario_ retorna o valor `salario*0.1`, é esse método que usaremos para demonstrar o funcionamento básico do polimorfismo.

A **subclasse Gerente** possui, além das heranças, os atributos de senha e numero de funcionários gerenciados com os respectivos métodos para setar e acessar os atributos que convém acessar. Entretanto, essa classe também possui um método _getBonificacao()_ e o reescreve retornando `super.getBonificacao()+1000`. O primeiro aspecto interessante que pode ser percebido então é que podemos reescrever na subclasse métodos que já foram determinados na sua classe mãe.

## Polimorfismo

Na main observa-se a seguinte declaração `Funcionario gerente = new Gerente();`. Esse é o segundo aspecto interessante observado, podemos declarar um objeto como Funcionario e contruí-lo como Gerente! Então, setamos o salário do objeto gerente e chamamos `gerente.getBonificacao()`, o que é obtido é o resultado referente ao método reescrito na classe Gerente.

Isto é, não interessa como foi referenciado o objeto, o método acessado é sempre o de sua própria classe, e não o da classe referenciada.

## Vantagens

Esse foi um jeito bastante simples de observar como funciona o polimorfismo, mas qual é a sua real utilidade?

Bom, vamos supor então que houvessem outras subclasses de Funcionario além de Gerente, como Assessor, Supervisor, Secretario, Diretor, etc, e que cada uma dessas subclasses reescreve também o método `getBonificacao()`. Agora, suponhamos que queiramos comparar as bonificações de dois funcionários diferentes e é criada uma função que realiza essa comparação. Perceba como seria trabalhoso se tivéssemos que prever todos os tipos possíveis de entrada para acessar as bonificações dos tipos de funcionários dispostos 2 a 2. Nesse caso, é muito mais prático que possamos referenciar o tipo dos objetos como Funcionario, pois quando chamarmos o método `getBonificacao()` ele trata de identificar qual a real classe do objeto em questão e chamar o método adequado.