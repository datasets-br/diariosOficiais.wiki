
## Problema do controle terminológico

Ao carregar sinônimos com  `oficial.limpa1(termo,false)` surgiu o dilema: complicar ou simplificar?  

A decisão foi simplificar mas remetendo a complexidade para outro módulo, de modo que o novo modelo de dados é o seguinte:

* jurisdições, autoridades, e tipos de matéria são fixados de forma mínima, com apenas o `lexname`;

* demais variantes de nome (incluindo `name`) ficam em cache, JSON `kx`. 

* A terminologia fica controlada pelo [SQL-Term](https://github.com/ppKrauss/sql-term), de modo que um ID para a base terminológica correspondente também será importante, `name_id`.

## Problema do Diário dentro do Diário

Observou-se a existência de seções  "TCM" (Tribunal de Contas do Município) dentro do DOM-SP. É uma seção do  Poder Judiciário dentro do "Diário do Poder Executivo"... Nisso todavia a decisão é direta: não se deve classificar o Diário quando ao poder emitente (tipo de autoridade), apenas quanto à jurisdição e conjunto de autoridades contempladas (no ano, fascículo ou historicamente).  Não existem regras no Brasil quando à separação estrutural em diferentes diários para os diferentes poderes, apenas uma tradição de se separar, que se observa como tendência da maioria mas não se pode adotar como restrição.

* Solução do Diário dentro do Diário: todo fascículo recebe em `kx` uma lista das autoridades contempladas e um resumo dado pelos fragmentos de prefixo distinto, ou seja, hierarquia comum das autoridades contempladas. 

## Problema da representação mínima em CSV

Os arquivos CSV são arquivos de fonte de dados que não existem em outro lugar, e contendo dados que não podem ser gerados por algoritmos. 

