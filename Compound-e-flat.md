## Tentando entender: quando usar?
+ Várias discussões:   
https://github.com/cpdoc/dhbb-nlp/issues/7  
https://github.com/cpdoc/dhbb-nlp/issues/13  
https://github.com/cpdoc/dhbb-nlp/files/1206010/Nomes.Proprios.e.a.utilizacao.de.FLAT.docx  
***
Com a sugestão da Claudia:

O que está nas listas abaixo será FLAT com a indicação NE no misc:  
    >https://github.com/cpdoc/dhbb/blob/master/dic/evento.txt  
    >https://github.com/cpdoc/dhbb/blob/master/dic/palavras-prop.txt  
    >https://github.com/cpdoc/dhbb/blob/master/dic/pessoa-individuo.txt  
    >além de lugares.  

E esses serão COMPOUND (cargos):  
    >https://github.com/cpdoc/dhbb/blob/master/dic/pessoa-papel.txt  

Dúvida (surgiu por conta das coordenações entre NE), mas parece ser COMPOUND:  
    >https://github.com/cpdoc/dhbb/blob/master/dic/organizacao.txt  

Formulação política é mais complicado, mas por enquanto deixamos como Compound (com a indicação NE)  
    >https://github.com/cpdoc/dhbb/blob/master/dic/formulacao-politica.txt  
`    >5	Ato	ato	PROPN	_	Gender=Masc|Number=Sing	2	nmod	_	&NE`
    `>6	Institucional	Institucional	ADJ	_	Number=Sing	5	compound	_	_`
    `>7	nº	nº	NOUN	_	Gender=Masc|Number=Sing	5	compound	_	_`
    `>8	5	5	NUM	_	NumType=Card	5	compound	_	_`
 
E, em todos os casos, no campo MISC, adicionamos NE no head da expressão. Se estiverem de acordo, é preciso indicar o NE nos casos que já foram corrigidos.  

***
### Flat (nomes próprios):
>1) Minas Gerais
>2) Contribuição Provisória sobre Movimentação Financeira 
>3) Partido da Mobilização Nacional
>4) Universidade Federal de Juiz de Fora
>5) Poder Judiciário 
>6) Assembléia Nacional Constituinte
>7) Câmara dos Deputados 
>8) Ministério da Saúde 

### Compound:
>1) deputado federal
>2) presidente da República
>3) secretário estadual

***mas pela lógica, assim como um deputado pode ser estadual ou federal, um ministério não pode ser da Saúde, da Educação, etc?***

### Compound + Flat: (ou é tudo Flat?)
>1) Comissão de [Fiscalização Financeira e Tomada de Contas]
>2) Comissões de [Fiscalização Financeira] e [Comércio Exterior]
>3) Associação dos [Profissionais de Imprensa]
>4) Associação dos [Policiais Militares e Bombeiros Militares]
>5) Fundação Municipal de [Apoio à Educação e Assistência à Infância e Adolescência de São Gonçalo]

