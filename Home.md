# DHBB 

Este projeto trata do processamento dos textos do [Dicionário
Histórico-Biográfico
Brasileiro](http://cpdoc.fgv.br/acervo/dhbb). 

No [artigo](http://arademaker.github.io/blog/2020/06/04/dhbb.html),
explico um pouco do que já foi feito e planos futuros. Resumindo, ao
longo dos anos, aprendemos que ao invés de focarmos em aplicações
expecíficas, como a extração de relações familiares, dos textos do
DHBB, melhor seria investimos na criação de 'camadas' de anotações
sobre os textos, criando assim um
[corpus](https://en.wikipedia.org/wiki/Text_corpus) a partir dos
verbetes. Tal corpus irá assim consituir-se um recurso linguistico
para não apenas aplicações finais, como extração de informações, como
também para treinamento de ferramentas de processamento de texto ou
mesmo estudos linguísticos. Desta forma, este projeto trata da
construção do 'corpus DHBB'.

Iniciativa similar foi iniciada pelo projeto Linguateca, os
interessados podem realizar algumas consultas usando a interface
[AC/DC](https://www.linguateca.pt/acesso/corpus.php?corpus=DHBB). Destacamos
que a diferença deste projeto para o projeto da Linguateca é o foco em
padrões de anotações mais abertos. 

Nossos planos incluem a exploração de vários tipos de processamento,
não necessariamente alinhados em um pipeline único e
sequencial. No curso prazo, pretendemos:

1. segmentação dos textos em parágrafos e sentenças. Idealmente
    modelando estruturas linguísticas mais complicadas como discursos,
    citações etc.
   
2. reconhecimento e classificação de entidades nomeadas.

3. análise sintática das sentenças.

4. anotação de etiquetas de papéis semânticos.

Este wiki estará em constante revisão tentando sempre atualizar a
documentação sobre as etapas sendo executadas.

Os textos do DHBB, sem qualquer processamento linguístico, são
mantidos no repositório [dhbb](https://github.com/cpdoc/dhbb).

Uma interface preliminar de navegação pelos DHBB onde entidades
nomeadas são destacadas encontra-se em
http://dhbb.mybluemix.net/dhbb/home.

Etapas:

- [arquivos raw](raw.org)
- [segmentação em sentenças](sentences.org)
- [análise sintática](parsing.org)

