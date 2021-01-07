# Segmentação de sentenças

## No diretório sent:

1. `.offset`: arquivos com begin/end para cada sentença do respectivo arquivo raw
2. `.goffset`: golden offset onde todos os begin/end foram conferidos
3. `.sent`: arquivos temporarios com uma sentença por linha (criados via descompactacao de .offset ou .goffset)
4. `.diff`: arquivos praticamente iguais aos .offset ou .goffset mas
   contendo id da ferramenta que produziu o begin/end e apenas os pares em que as ferramentas divergiram

## Golden Cicle

Para a correção manual e arquivos `offset` e geração dos `goffset` deve-se seguir ciclicamente:

1. Requisitos:
    a. Deve ser gerado o executável `dhbb-nlp/src/sent-convert`, resultado da compilação do arquivo `dhbb-nlp/src/sent-convert.hs` 
    b. O diretório `dhbb-nlp/sents/temp` deve existir
2. Procedimento:
    1) Executar o script `dhbb-nlp/src/get-sents.sh`
    2) Corrigir os dez arquivos `sent` gerados no diretório `temp`
    3) Executar o script `dhbb-nlp/src/create-golden.sh`

O primeiro script pegará os dez menores arquivos `offset` e gerará os respectivos `sent` no diretório `temp`. Para essa etapa, caso não haja arquivo `diff` respecivo, é realizado uma descompactação. Caso contrário, roda-se novamente a segmentação no arquivo `raw` para que o `sent` a ser analizado esteja completo. Ademais, o script encaminha para o output a informação de qual(is) os arquivos em questão possuiam `diff`.

O segundo script, por sua vez, compacta os dez arquivos no diretório `temp` para o `dhbb-nlp/sents`, ultilizando o formato `goffset`. Ademais, os respectivos arquivos `offset` e `diff` são descartados, bem como os `sent` temporários, mantendo-se apenas o golden.

## Freeling (deprecated)

Para gerar os arquivos, rode nesta pasta o comando abaixo após 
iniciar o servidor freeling (vide abaixo).

1) open Freeling server on another terminal:

```bash
$ cd etc
$ analyze -f ./pt.cfg --output json --noflush --server --port 8000
```

(note: no arquivo pt.cfg em etc, temos referencias aos arquivos
splitter.dat e tokenizer.dat)

## Para treinar:

1. for f in *.goffset; sent-convert -d $f >> golden.sent; done
2. chamar openNLP para treinar com golden.sent
3. remover golden.sent

Executar: `src/train-opennlp.sh`

Este script basicamente executa:

Os arquivos pertinentes ao treino do modelo são:

sentences_gold.sent
src/params.opennlp

O arquivo amostras_DHBB.sent contém uma amostra de aproximadamente 200
frases do DHBB onde o modelo pré treinado do Bosque errou a
segmentação O arquivo param.txt possui os parâmetros do treino. A
ideia é unir essas frases ao Bosque e retreinar o modelo.

Para tal, proceda da seguinte maneira, faça o download do arquivo de
treino do Bosque:

`wget https://github.com/UniversalDependencies/UD_Portuguese-Bosque/raw/master/pt_bosque-ud-train.conllu`

Utilize o conversor do OpenNLP para extrair as sentenças do arquivo
.conllu de treino do Bosque.

`opennlp SentenceDetectorConverter conllu -sentencesPerSample 10 -data pt_bosque-ud-train.conllu > bosque_train.sent`

Agora una os dois arquivos 

`cat bosque_train.sent amostras_dhbb.sent > arquivo_treino.sent`

Use o arquivo arquivo_treino.sent para treinar o modelo

`opennlp SentenceDetectorTrainer -lang portuguese -model bosque_model.opennlp -data arquivo_treino.sent -encoding utf-8 -params param.txt`

Remova os arquivos não mais necessários

`rm amostras_dhbb.sent arquivo_treino.sent bosque_train.sent pt_bosque-ud-train.conllu`

## Python NLTK

  Criar um ambiente virtual para o Python e activar ele. Vc pode ter um
  ambiente específico para o projeto ou algum ambiente compartilhado no
  seu home.

  https://docs.python.org/3/tutorial/venv.html

  Instalar o NLTK depois de activar o virtual environment:

  ```bash
  source bin/activate
  pip install nltk
  ```

  Carregar o virtual environment do python (com python3, nltk
  dependencies)

  ```sh
  $ source ~/env/bin/active
  ```

 ### Treino NLTK Punkt
 
 1. for f in *.goffset; sent-convert -d $f >> golden.sent; done
 2. python script using atribute `.train()` from `nltk.tokenize.punkt.PunktSentenceTokenizer()`

 Vide https://stackoverflow.com/questions/21160310/training-data-format-for-nltk-punkt


### Inspecionar modelo Punkt

1. importar `punkt`de `nltk.tokenize` e `pickle`.
2. ler arquivo pickle do modelo em binario: `m=open('dhbb-nlp/src/model_punkt.pickle','rb')`
3. modelo obtido a partir da leitura desse objeto: `model=pickle.load(m)`
4. `model._params` é um objeto interessante que contem, por exemplo, `.abbrev_types` com as abreviações aprendidas. Este, por sua vez, possui também metodos como `.add`, `.pop` e outros. (Possivel listar com `dir(objeto)`)












