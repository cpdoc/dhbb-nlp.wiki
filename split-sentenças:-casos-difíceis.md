
# arquivo: 5809 

a dificuldade aqui é a interação entre dois problemas:

1. aspas abrangendo mais de uma sentenca.
2. complementos sentenciais


opcao 1 (simplista, textos são listas de sentenças. é `afirmando` torna-se um modificador sem complemento na primeira sentença)

1. Em novembro de 1933, quando o nazismo controlava já toda a Alemanha, os intelectuais paulistas lançaram um manifesto de denúncia contra a guerra e o fascismo, afirmando:
2. “Como eles [os intelectuais europeus], nós também compreendemos que as nossas faculdades intelectuais não podem ser colocadas a serviço dos capitalistas e seus bandos fascistas, fatores e preparadores de guerras.
3. Compreendemos que a nossa finalidade é exatamente evitar que a guerra imperialista aniquile milhares de conquistas do progresso humano, conseguidas à custa dos maiores sacrifícios.”

opcao 2  (inconsistente, porque complemento de 'afirmando' não é apenas primera sentença no bloco entre aspas)

1. Em novembro de 1933, quando o nazismo controlava já toda a Alemanha, os intelectuais paulistas lançaram um manifesto de denúncia contra a guerra e o fascismo, afirmando: “Como eles [os intelectuais europeus], nós também compreendemos que as nossas faculdades intelectuais não podem ser colocadas a serviço dos capitalistas e seus bandos fascistas, fatores e preparadores de guerras.
2. Compreendemos que a nossa finalidade é exatamente evitar que a guerra imperialista aniquile milhares de conquistas do progresso humano, conseguidas à custa dos maiores sacrifícios.”

opcao 2.1 (inconsistente, porque perdemos o complemento de `afirmando` e forçamos duas sentenças serem interpretadas como apenas uma apenas por causa das aspas)

1. Em novembro de 1933, quando o nazismo controlava já toda a Alemanha, os intelectuais paulistas lançaram um manifesto de denúncia contra a guerra e o fascismo, afirmando:
2. “Como eles [os intelectuais europeus], nós também compreendemos que as nossas faculdades intelectuais não podem ser colocadas a serviço dos capitalistas e seus bandos fascistas, fatores e preparadores de guerras. Compreendemos que a nossa finalidade é exatamente evitar que a guerra imperialista aniquile milhares de conquistas do progresso humano, conseguidas à custa dos maiores sacrifícios.”

opcao 3 (meio relacionado a opção 2.1, mas se o quote for um parágrafo, escala?)

1. Em novembro de 1933, quando o nazismo controlava já toda a Alemanha, os intelectuais paulistas lançaram um manifesto de denúncia contra a guerra e o fascismo, afirmando: “Como eles [os intelectuais europeus], nós também compreendemos que as nossas faculdades intelectuais não podem ser colocadas a serviço dos capitalistas e seus bandos fascistas, fatores e preparadores de guerras. Compreendemos que a nossa finalidade é exatamente evitar que a guerra imperialista aniquile milhares de conquistas do progresso humano, conseguidas à custa dos maiores sacrifícios.”

opcao 4 (analise profunda, ideal? a estrutura de um texto não é apenas uma lista de sentenças, mas existem nestings de textos)

1. Em novembro de 1933, quando o nazismo controlava já toda a Alemanha, os intelectuais paulistas lançaram um manifesto de denúncia contra a guerra e o fascismo, afirmando: "BLOCO"

BLOCO = {
1. Como eles [os intelectuais europeus], nós também compreendemos que as nossas faculdades intelectuais não podem ser colocadas a serviço dos capitalistas e seus bandos fascistas, fatores e preparadores de guerras.
2. Compreendemos que a nossa finalidade é exatamente evitar que a guerra imperialista aniquile milhares de conquistas do progresso humano, conseguidas à custa dos maiores sacrifícios.
}

# arquivo 5948

Alertando os baianos para que não aderissem à Legião do Nordeste, o jornal aconselhava-os a rejeitarem-na com as palavras de Severino Vieira: “A Bahia não se dá e não se vende”.

duas sentenças ou uma?

# Referencias

- https://tei-c.org/release/doc/tei-p5-doc/en/html/CO.html#COHQQ : talvez adorar o formato TEI seja uma solução mas para isso precisamos avaliar o impacto geral. 

```

<p>
<s id="1">Em novembro de 1933, quando o nazismo controlava já toda a Alemanha, os intelectuais paulistas lançaram um manifesto de denúncia contra a guerra e o fascismo, afirmando:
<q name="S1">
 <s id= "2" >Como eles [os intelectuais europeus], nós também compreendemos que as nossas faculdades intelectuais não podem ser colocadas a serviço dos capitalistas e seus bandos fascistas, fatores e preparadores de guerras.</s>
 <s id= "3" >Compreendemos que a nossa finalidade é exatamente evitar que a guerra imperialista aniquile milhares de conquistas do progresso humano, conseguidas à custa dos maiores sacrifícios.</s></q></s>
</p>

--> programa -->

1:Em novembro de 1933, quando o nazismo controlava já toda a Alemanha, os intelectuais paulistas lançaram um manifesto de denúncia contra a guerra e o fascismo, afirmando: S1

2:Como eles [os intelectuais europeus], nós também compreendemos que as nossas faculdades intelectuais não podem ser colocadas a serviço dos capitalistas e seus bandos fascistas, fatores e preparadores de guerras.

3:Compreendemos que a nossa finalidade é exatamente evitar que a guerra imperialista aniquile milhares de conquistas do progresso humano, conseguidas à custa dos maiores sacrifícios.
```

