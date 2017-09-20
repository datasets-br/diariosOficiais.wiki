
## Problema do controle terminológico

Ao carregar sinônimos com  `oficial.limpa1(termo,false)` surgiu o dilema: complicar ou simplificar?  

A decisão foi simplificar mas remetendo a complexidade para outro módulo, de modo que o novo modelo de dados é o seguinte:

* jurisdições, autoridades, e tipos de matéria são fixados de forma mínima, com apenas o `lexname`;

* demais variantes de nome (incluindo `name`) ficam em cache, JSON `kx`. 

* A terminologia fica controlada pelo [SQL-Term](https://github.com/ppKrauss/sql-term), de modo que um ID para a base terminológica correspondente também será importante, `name_id`.

Procedimento para implementar a solução:


1. Criar na mesma base de dados os schemas `tlib` e `tstore` de SQL-Term.

2. Adotar *namespace*, em `tstore.ns`, para os vários grupos de termos independentes.

3. Carga de termos completos (árvore) e dos termos-pai. Exemplo: "Secretaria" (termo pai), "Secretaria da Saúde" e "Secretaria de Segurança Pública". 

4. Separação em *namespaces* e dos respectivos arquivos CSV: termsNs-jurisdicoes, termsNs-jurisabrevs, termsNs-autoridades-exe, termsNs-autoridades-jus, termsNs-autoridades-leg, termsNs-categorias. <br/>As abreviações de jurisdição ficam em separado (evita-se confusão entre abreviações canônicas e sinônimas), as abreviações de autoridade ficam no mesmo namespace (nunca são canônicas, adota-se o lexname).


## Problema do Diário dentro do Diário

Observou-se a existência de seções  "TCM" (Tribunal de Contas do Município) dentro do DOM-SP. É uma seção do  Poder Judiciário dentro do "Diário do Poder Executivo"... Nisso todavia a decisão é direta: não se deve classificar o Diário quando ao poder emitente (tipo de autoridade), apenas quanto à jurisdição e conjunto de autoridades contempladas (no ano, fascículo ou historicamente).  Não existem regras no Brasil quando à separação estrutural em diferentes diários para os diferentes poderes, apenas uma tradição de se separar, que se observa como tendência da maioria mas não se pode adotar como restrição.

* Solução do Diário dentro do Diário: todo fascículo recebe em `kx` uma lista das autoridades contempladas e um resumo dado pelos fragmentos de prefixo distinto, ou seja, hierarquia comum das autoridades contempladas.

* Uma só autoridade é suposta como "responsável" (contratante ou operadora) da publicação. 

## Problema da representação mínima em CSV

Os arquivos CSV são arquivos de fonte de dados que não existem em outro lugar, e contendo dados que não podem ser gerados por algoritmos. 

## Lembrete sobre leitura do modelo de dados

As relações com eventual editora e autoridade responsável (que podem mudar de ano a ano) não são relevantes para a reprodução ou controle do conteúdo, mas são importante para avaliar custos, rastrear contratos e obter suporte.

... Nesse sentido vale a pena rever o modelo: os relacionamentos entre a entidade *DiárioOficial* e *Periódico*, e entre  *DiárioOficial* e *Autoridade* devem partir de um só registro, datado, e representando o contrato vigente.  A relação entre *DiárioOficial* e *Fascículo* poderia ter um "bypass" para o caso de publicações contínuas (artifício do fascículo anual).

