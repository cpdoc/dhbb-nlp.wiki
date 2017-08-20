## Revisão dos APPOS
### Metodologia:
1) Contar quantos @APP no Role
2) Contar quantos @NPRED no Role
3) Contar quantos APPOS no UD
4) Passar por todos os @APP E @NPRED que estão no Role, checar os mesmos trechos que estão no UD, e incluir as relações
5) Checar cada um dos outros APPOS no UD e incluir a relação, quando pertinente
6) Ler as sentenças mais uma vez:
	1) checar FLAT:NAME - segmentação errada
	2) checar CONJ - coordenação errada 
	
****************************
### O que consideramos aposto
* _Aposto explicativo_: explica ou esclarece o substantivo referido. Aparece isolado na frase por vírgulas, travessões, dois pontos ou parênteses. 
* _Aposto especificativo_: especifica um substantivo de uso genérico. Geralmente é um nome próprio de pessoa ou lugar e não vem isolado por vírgulas ("dei um pulo no _Rio Amazonas_"). 
* * O PALAVRAS pode colocar a marca do aposto em uma preposição --> está OK. Neste caso, mantemos na preposição.
* * O CONLLU em geral vai para as palavras cheias --> também está OK.

****************************
### Relações (dhbb-nlp/appos)
* **[&ident]**: correferência 
	 - ...do Partido Social Democrático (*PSD) 
* **[&role]**:  is-a-role
	 - ...no Rio de Janeiro, então *Distrito Federal
	 - ...palácio de Ondina, *sede oficial do governo
	 - ...Ceilândia, *cidade-satélite de Brasília
	 - ...seu irmão, Alberto Coelho, *presidente
* **[&role-inv]**: has-role
	 - ...ao lado do presidente *Washington Luis
* **[&loc]**: local
	 - ...no porto de Alcântara, em *Lisboa
* **[&date]**: is-a-date
	 - ...promulgação da Nova Carta (*18/9/1946)
* **[&date-inv]**: has-date
* **[&part]**: is-a-part
* **[&part-inv]**: has-part
	 - ...em Porto Seguro (*BA)
	 - ...em Cunha (*SP)
* **[&vinculo-inst]**: is-a-inst
	 - ...Vandilson Costa, do *Partido Comunista do Brasil
* **[&vinculo-inst-inv]**: has-inst
* **[&vinculo-fam]**: is-a-vinc-fam
	 - ...Nilo Augusto ..., *filho de Gercino Coelho e de Eunice Coelho.
* **[&vinculo-fam-inv]**: has-vinc-fam
* **[&vinculo-pers]**: is-a-vinc-pers
* **[&attrib]**: is-an-attribute
	 - ...João Abdalla e Amélia Abdalla, *de origem árabe
* **[&attrib-inv]**: has-an-attribute

*************
### Dúvidas
1) Que relação temos entre "Nilo Coelho" e "governo"?    
19	de	de	ADP	_	_	21	case	_	_    
20	o	o	DET	_	Definite=Def|Gender=Masc|Number=Sing|PronType=Art	21	det	_	_    
21	governo	governo	NOUN	_	Gender=Masc|Number=Sing	18	nmod	_	_    
22	Nilo	Nilo	PROPN	_	Gender=Masc|Number=Sing	21	appos	_	_                                           
23	Coelho	Coelho	PROPN	_	Number=Sing	22	flat:name	_	_    

2) Podemos ter relação role com outro role? Ou seja, entre "ex-governador" e "presidente"?    
40	presidente	presidente	NOUN	_	Gender=Masc|Number=Sing	37	nmod	_	_    
41	nacional	nacional	ADJ	_	Gender=Masc|Number=Sing	40	amod	_	_    
42-43	do	_	_	_	_	_	_	_	SpacesAfter=\n    
42	de	de	ADP	_	_	44	case	_	_    
43	o	o	DET	_	Definite=Def|Gender=Masc|Number=Sing|PronType=Art	44	det	_	_    
44	partido	partido	NOUN	_	Gender=Masc|Number=Sing	40	nmod	_	SpaceAfter=No     
45	,	,	PUNCT	_	_	47	punct	_	_    
46	o	o	DET	_	Definite=Def|Gender=Masc|Number=Sing|PronType=Art	47	det	_	_    
47	ex-governador	ex-governador	NOUN	_	Gender=Masc|Number=Sing	40	appos	_	    
48	paulista	paulista	ADJ	_	Gender=Masc|Number=Sing	47	amod	_	_    
49	Orestes	Orestes	PROPN	_	Gender=Masc|Number=Sing	47	appos	_	&role-inv    
50	Quércia	Quércia	PROPN	_	Number=Sing	49	flat:name	_	SpaceAfter=No    
51	.	.	PUNCT	_	_	1	punct	_	_    

Entre "deputado" e "presidente"?    
24	cujo	cujo	DET	_	Gender=Masc|Number=Sing|PronType=Rel	25	det	_	_    
25	presidente	presidente	NOUN	_	Gender=Masc|Number=Sing	34	nsubj	_	SpaceAfter=No    
26	,	,	PUNCT	_	_	27	punct	_	_    
27	deputado	deputado	NOUN	_	Gender=Masc|Number=Sing	25	appos	_	&role-inv    
28	Amir	Amir	PROPN	_	Gender=Masc|Number=Sing	27	appos	_	&role-inv    
29	Lando	Lando	PROPN	_	Number=Sing	28	flat:name	_	_    

*************
### Relatório
* Arquivo 2.conllu
--> 21 @APP (PALAVRAS)
--> 25 NPRED (PALAVRAS)
--> 58 APPOS (UD) 
--> 2 (ud e palavras erraram)
--> 5 NPRED (ud não considerou)

* Arquivo 3.conllu
--> 2 @APP (PALAVRAS)
--> 8 NPRED (PALAVRAS)
--> 12 APPOS (UD)

* Arquivo 4.conllu
--> 4 @APP (PALAVRAS)
--> 12 NPRED (PALAVRAS)
--> 24 APPOS (UD)

* Arquivo 5.conllu
--> 3 @APP (PALAVRAS)
--> 2 NPRED (PALAVRAS)
--> 6 APPOS (UD)

* Arquivo 6.conllu
--> 19 @APP (PALAVRAS)
--> 11 NPRED (PALAVRAS)
--> 30 APPOS (UD)

* Arquivo 7.conllu
--> 19 @APP (PALAVRAS)
--> 39 NPRED (PALAVRAS)
--> 68 APPOS (UD)

* Arquivo 8.conllu
--> 40 @APP (PALAVRAS)
--> 59 NPRED (PALAVRAS)
--> 142 APPOS (UD)

* Arquivo 9.conllu
--> 8 @APP (PALAVRAS)
--> 18 NPRED (PALAVRAS)
--> 9 APPOS (UD)

* Arquivo 10.conllu
--> 19 @APP (PALAVRAS)
--> 15 NPRED (PALAVRAS)
--> 38 APPOS (UD)

* Arquivo 11.conllu
--> 11 @APP (PALAVRAS)
--> 9 NPRED (PALAVRAS)
--> 15 APPOS (UD)

* Arquivo 12.conllu
--> 3 @APP (PALAVRAS)
--> 4 NPRED (PALAVRAS)
--> 9 APPOS (UD)

* Arquivo 13.conllu
--> 8 @APP (PALAVRAS)
--> 5 NPRED (PALAVRAS)
--> 13 APPOS (UD)

* Arquivo 14.conllu
--> 5 @APP (PALAVRAS)
--> 7 NPRED (PALAVRAS)
--> 15 APPOS (UD)

* Arquivo 15.conllu
--> 4 @APP (PALAVRAS)
--> 34 NPRED (PALAVRAS)
--> 42 APPOS (UD)

* Arquivo 16.conllu
--> 7 @APP (PALAVRAS)
--> 7 NPRED (PALAVRAS)
--> 12 APPOS (UD)

* Arquivo 17.conllu
--> 4 @APP (PALAVRAS)
--> 6 NPRED (PALAVRAS)
--> 13 APPOS (UD)

* Arquivo 18.conllu
--> 16 @APP (PALAVRAS)
--> 10 NPRED (PALAVRAS)
--> 38 APPOS (UD)