# Golden Cicle

Para a correção manual e arquivos `offset` e geração dos `goffset` deve-se seguir ciclicamente:

- Requisitos:
    - Deve ser gerado o executável `dhbb-nlp/src/sent-convert`, resultado da compilação do arquivo `dhbb-nlp/src/sent-convert.hs` 
    - O diretório `dhbb-nlp/sents/temp` deve existir
- Procedimento:
    1) Executar o script `dhbb-nlp/src/get-sents.sh`
    2) Corrigir os dez arquivos `sent` gerados no diretório `temp`
    3) Executar o script `dhbb-nlp/src/create-golden.sh`

O primeiro script pegará os dez menores arquivos `offset` e gerará os respectivos `sent` no diretório `temp`. Para essa etapa, caso não haja arquivo `diff` respecivo, é realizado uma descompactação. Caso contrário, roda-se novamente a segmentação no arquivo `raw` para que o `sent` a ser analizado esteja completo. Ademais, o script encaminha para o output a informação de qual(is) os arquivos em questão possuiam `diff`.

O segundo script, por sua vez, compacta os dez arquivos no diretório `temp` para o `dhbb-nlp/sents`, ultilizando o formato `goffset`. Ademais, os respectivos arquivos `offset` e `diff` são descartados, bem como os `sent` temporários, mantendo-se apenas o golden.