## Revisão dos APPOS
### Metodologia:
1) Contar quantos @APP no Role
2) Contar quantos @NPRED no Role
3) Contar quantos APPOS no UD
  4) NÃO MAIS [Passar por todos os @APP E @NPRED que estão no Role, checar os mesmos trechos que estão no UD, e incluir as relações] 
  5) NÃO MAIS [Checar cada um dos outros APPOS no UD e incluir a relação, quando pertinente]
6) Ler TODAS as sentenças:
	1) checar FLAT:NAME - segmentação errada
	2) checar COMPOUND - conforme o que decidimos para esta atribuição https://github.com/cpdoc/dhbb-nlp/wiki/Compound-e-flat 
	3) checar CONJ - coordenação errada 
	4) checar segmentações erradas - conforme os issues já discutidos https://github.com/cpdoc/dhbb-nlp/issues/10 
7) Testar no Validator: http://wnpt.brlcloud.com/validator/form
   e UDPipe: http://lindat.mff.cuni.cz/services/udpipe/
	
****************************
### O que consideramos aposto
* _Aposto explicativo_: explica ou esclarece o substantivo referido. Aparece isolado na frase por vírgulas, travessões, dois pontos ou parênteses. 
* _Aposto especificativo_: especifica um substantivo de uso genérico. Geralmente é um nome próprio de pessoa ou lugar e não vem isolado por vírgulas ("dei um pulo no _Rio Amazonas_"). 
* * O PALAVRAS pode colocar a marca do aposto em uma preposição .
* * O CONLLU em geral vai para as palavras cheias --> OK.

****************************
### Relações (dhbb-nlp/appos)
(notar que nem todas as relações definidas encontram-se no appos)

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
 	 - ...outro momento histórico, a *visita do presidente João Batista Figueiredo
*************
### Dúvidas
1) Que relação temos entre "Nilo Coelho" e "governo"?  --> decidimos que "governo Nilo Coelho" é uma única entidade, tipo ORG.
  
19	de	de	ADP	_	_	21	case	_	_    
20	o	o	DET	_	Definite=Def|Gender=Masc|Number=Sing|PronType=Art	21	det	_	_    
21	governo	governo	NOUN	_	Gender=Masc|Number=Sing	18	nmod	_	_    
22	Nilo	Nilo	PROPN	_	Gender=Masc|Number=Sing	21	compound	_	_                                           
23	Coelho	Coelho	PROPN	_	Number=Sing	22	flat:name	_	_    


