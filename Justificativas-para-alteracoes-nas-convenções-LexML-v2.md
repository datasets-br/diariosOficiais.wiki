
## ISO dos estados
... adotar como referência ou talvez como canônica a abreviação de estado. Isso ajudaria no caso de fixar uma convenção sintática para os layers-default ("geo" abreviados por 2 letras) e os demais.

## Layers de jurisdição

A convenção de jurisdição para poder associar a mapas únicos (não-repetidos).
* br = mapa do Brasil.  Nivel 1.
* br;sao.paulo = mapa do Estado de Sao Paulo, dentro do mapa do Brasil. Nivel 2.
* br;sao.paulo;sao.paulo = mapa do Município de Sao Paulo, dentro do Estado de Sao Paulo. Nivel 3.

Isso contratas com os "layers" adotados para incluir informação do escopo:

* br;justica.trabalho = mapa do "layer" da Justiça do Trabalho, repetindo o mapa do Brasil. Nivel 1 representado com Nivel 2.
* br;justica.trabalho;regiao.1 = mapa da Região-1 da Justiça do Trabalho, dentro do mapa do Brasil. Nivel 2 representado com Nivel 3.
* br;justica.trabalho;regiao.1 deveria ser br;justica.trabalho.regiao.1 visto que seu mapa está contido nos contornos do brasil

O "layer" da justica, da bacia hidrográfica, etc. não precisa ser denomiado como raiz, visto que não altera o cenário. É o mesmo dilema quanto a criar em XML uma tag "parágrafos" só porque tem uma sequência de parágrafos. As boas práticas sugerem eliminar agrupadores sem significado estrutural. Queries e algoritmos básicos agrupam, dispensam artificios de nomenclatura.

A justificativa para a convenção atual seria pela necessidade de discernir "escopos" a partir das jurisdições... Se os escopos não serão de algum modo explicitados, ou estarão sempre implícitos nas autoridades, há que se preservar o artificio dos layers.



