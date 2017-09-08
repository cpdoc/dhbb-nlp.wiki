## Tentando entender: quando usar?
+ Várias discussões:   
https://github.com/cpdoc/dhbb-nlp/issues/7  
https://github.com/cpdoc/dhbb-nlp/issues/13  
https://github.com/cpdoc/dhbb-nlp/files/1206010/Nomes.Proprios.e.a.utilizacao.de.FLAT.docx  

***********************************************************************
### Discussões e decisões tomadas no dia 8 de setembro de 2017.

### O que consideramos Flat: 
> Nomes de pessoas  
> Nomes de eventos  
> Nomes de empresas  
> Nomes de lugares  

### O que consideramos Compound:  
> Organizações (partidos, associações, comissões, fundações, universidades)  
> Cargos   
> Formulações políticas (atos, leis)   

### Exemplo de análise:  

```
# text = As Comissões de Fiscalização Financeira e Comércio Exterior declararam não existir inconveniente.
1	As	o	DET	_	Definite=Def|Gender=Fem|Number=Plur|PronType=Art	2	det	_	_
2	Comissões	comissões	PROPN	_	Gender=Fem|Number=Plur	4	compound	_	_
3	de	de	ADP	_	_	4	case	_	_
4	Fiscalização	Fiscalização	PROPN	_	Number=Sing	9	nsubj	_	_
5	Financeira	financeira	PROPN	_	Number=Sing	4	compound	_	_
6	e	e	CCONJ	_	_	7	cc	_	_
7	Comércio	Comércio	PROPN	_	Number=Sing	4	conj	_	_
8	Exterior	exterior	PROPN	_	Gender=Fem|Number=Sing	7	compound	_	_
9	declararam	declarar	VERB	_	Mood=Ind|Number=Plur|Person=3|Tense=Past|VerbForm=Fin	0	root	_	_
10	não	não	ADV	_	Polarity=Neg	11	advmod	_	_
11	existir	existir	VERB	_	VerbForm=Inf	9	xcomp	_	_
12	inconveniente	inconveniente	NOUN	_	Gender=Masc|Number=Sing	11	obj	_	SpaceAfter=No
13	.	.	PUNCT	_	_	9	punct	_	SpaceAfter=No
```

No caso de organização que é também constituído por um flat, tal como "Universidade Federal do Rio de Janeiro"  
```
# text = A Universidade Federal do Rio de Janeiro fechou hoje à tarde.
1	A	o	DET	_	Definite=Def|Gender=Fem|Number=Sing|PronType=Art	2	det	_	_
2	Universidade	Universidade	PROPN	_	Gender=Fem|Number=Sing	9	nsubj	_	_
3	Federal	Federal	PROPN	_	Number=Sing	2	compound	_	_
4-5	do	_	_	_	_	_	_	_	_
4	de	de	ADP	_	_	6	case	_	_
5	o	o	DET	_	Definite=Def|Gender=Masc|Number=Sing|PronType=Art	6	det	_	_
6	Rio	Rio	PROPN	_	Gender=Masc|Number=Sing	2	compound	_	_
7	de	de	ADP	_	_	8	case	_	_
8	Janeiro	Janeiro	PROPN	_	Number=Sing	6	flat:name	_	_
9	fechou	fechar	VERB	_	Mood=Ind|Number=Sing|Person=3|Tense=Past|VerbForm=Fin	0	root	_	_
10	hoje	hoje	ADV	_	_	9	advmod	_	_
11-12	à	_	_	_	_	_	_	_	_
11	a	a	ADP	_	_	13	case	_	_
12	a	o	DET	_	Definite=Def|Gender=Fem|Number=Sing|PronType=Art	13	det	_	_
13	tarde	tarde	NOUN	_	Gender=Fem|Number=Sing	9	obl	_	SpaceAfter=No
14	.	.	PUNCT	_	_	9	punct	_	SpaceAfter=No
```

>> Não vamos sinalizar com NE no campo MISC 

***********************************************************************
DISCUSSÃO ANTIGA:

**Com a sugestão da Claudia:**

O que está nas listas abaixo será FLAT com a indicação NE no misc:  
>https://github.com/cpdoc/dhbb/blob/master/dic/evento.txt  
>https://github.com/cpdoc/dhbb/blob/master/dic/palavras-prop.txt  
>https://github.com/cpdoc/dhbb/blob/master/dic/pessoa-individuo.txt  
>além de lugares.  

E esses serão COMPOUND (cargos):  
>https://github.com/cpdoc/dhbb/blob/master/dic/pessoa-papel.txt  

Dúvida (surgiu por conta das coordenações entre NE): Seriam estes Compound? 
>https://github.com/cpdoc/dhbb/blob/master/dic/organizacao.txt  

Formulação política é mais complicado, mas por enquanto deixamos como Compound (com a indicação NE)  --> SERIA ASSIM?
>https://github.com/cpdoc/dhbb/blob/master/dic/formulacao-politica.txt  
`5	Ato	ato	PROPN	_	Gender=Masc|Number=Sing	2	nmod	_	&NE`  
`6	Institucional	Institucional	ADJ	_	Number=Sing	5	compound	_	_`  
`7	nº	nº	NOUN	_	Gender=Masc|Number=Sing	5	compound	_	_`  
`8	5	5	NUM	_	NumType=Card	5	compound	_	_`  
 
E, em todos os casos, no campo MISC, adicionamos NE no head da expressão. Se estiverem de acordo, é preciso indicar o NE nos casos que já foram corrigidos.  

***
### Flat (nomes próprios, eventos):
>1) Minas Gerais
>2) Getúlio Vargas
>3) Príncipe Rainer
>4) Sargento Nelson
>5) Golpe de 64
>6) Revolta de Aragarças
>7) I Congresso Nacional dos Empresários dos Transportes Rodoviários de Passageiros

### Compound:  
>1) deputado federal
>2) presidente da República
>3) secretário estadual
>4) Contribuição Provisória sobre Movimentação Financeira  
>5) Partido da Mobilização Nacional  
>6) Comissões de [Fiscalização Financeira] e [Comércio Exterior]
>7) Poder Judiciário  
>8) Assembléia Nacional Constituinte  
>9) Câmara dos Deputados   
>10) Ministério da Saúde   
>11) Ato Institucional nº 5   
>12) Força Expedicionária Brasileira   

### Compound + Flat: 
>1) Universidade Federal de Juiz de Fora 



