# Respostas — Reflexão sobre os paradigmas

**Nome:** Ian Fernandes Sousa
**Matrícula:** 2529162

## 1. Orientação a objetos
Quais foram as vantagens e as dificuldades de resolver o problema com classes (semanas 1 e 2)?

A principal vantagem de utilizar orientação a objetos foi a organização do código, pois conseguimos representar os produtos por meio de classes, utilizando atributos e métodos específicos para cada categoria. Com herança, encapsulamento e polimorfismo, foi possível reaproveitar códigos e implementar diferentes formas de cálculo de impostos sem precisar repetir toda a lógica. Também utilizamos uma classe para gerenciar o carrinho de compras, facilitando o controle dos produtos, quantidades e valores.
A principal dificuldade foi compreender como organizar as responsabilidades de cada classe e estabelecer a relação entre elas. Também foi necessário ter atenção com a herança e o polimorfismo para garantir que cada produto executasse corretamente seu cálculo de imposto.

## 2. Programação funcional
Quais foram as vantagens e as dificuldades de resolver o problema com funções puras, sem classes e sem laços (semanas 3 e 4)?

A principal vantagem da programação funcional foi trabalhar com funções menores e mais específicas, facilitando a reutilização, os testes e a compreensão da lógica. Utilizamos funções puras, map(), filter(), reduce() e expressões lambda, evitando o uso de classes e laços explícitos. Na Semana 4, também utilizamos closures, por meio da função criar_calculadora(), e composição de funções com compor(), permitindo combinar operações de maneira organizada.
A principal dificuldade foi adaptar o problema para trabalhar sem classes e sem laços tradicionais, além de organizar o fluxo de informações entre as funções. Também foi necessário compreender melhor o funcionamento de funções de ordem superior, principalmente reduce() e closures.

## 3. Comparação
Se o governo criasse uma nova categoria de produto (por exemplo, "redução de 30%"), o que você precisaria mudar em cada versão? Qual delas seria mais fácil de alterar? Por quê?

Na versão orientada a objetos, seria necessário criar uma nova subclasse de `Produto` para a categoria de redução de 30%, sobrescrevendo o método `aliquota()` para retornar 70% da alíquota padrão (17,5%). As demais classes e o `Carrinho` continuariam iguais, graças ao polimorfismo.
Na versão funcional, seria necessário adicionar a nova categoria ao dicionário `ALIQUOTAS` e também ao dicionário interno da função `criar_calculadora()`. O `gerar_relatorio()` já percorre o `ALIQUOTAS`, então passaria a incluir a nova categoria automaticamente.
Considero que a versão funcional seria mais fácil de alterar nesse caso específico, pois bastaria adicionar uma nova configuração de alíquota, mantendo a estrutura principal das funções. Entretanto, ela exige mexer em dois dicionários, e se novas categorias apresentassem comportamentos e regras muito diferentes, a orientação a objetos poderia oferecer uma organização melhor por meio do polimorfismo.

## 4. Alíquota zero
Explique, com suas palavras, por que um produto da cesta básica ainda executa o método `imposto()` em vez de "pular" o cálculo.

Um produto da cesta básica ainda executa o método `imposto()` porque ele faz parte do comportamento definido para todos os produtos. Na alíquota zero, o imposto existe e é calculado normalmente (preço × 0% = R$ 0,00), diferente da isenção, em que a operação é retirada da cobrança e o cálculo nem acontece.
Essa diferença é importante porque, com a alíquota zero, o supermercado mantém o crédito do imposto pago nas etapas anteriores da cadeia, enquanto na isenção esse crédito em regra seria perdido e viraria custo, podendo encarecer o preço final. Por isso a lei adotou a alíquota zero para a cesta básica.
No código, o método `imposto()` da classe `ProdutoCestaBasica` roda normalmente e retorna `0.0`, pois a alíquota é zero. Isso evita a necessidade de criar condições especiais para ignorar esses produtos, mantendo o polimorfismo e a organização do código.