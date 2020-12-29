# DHBB 

## Processing the dhbb/text files

O comando abaixo identifica arquivos com BOM. Para os arquivos
listados, vc pode confirmar o encoding 'UTF-8 Unicode (with BOM) text'
com o comando =file= e remover com o comando =dos2unix=.

```bash
egrep -c "^---$" *.text | awk -F : '$2 == 1 { print }'
```

https://stackoverflow.com/questions/1068650/using-awk-to-remove-the-byte-order-mark

```bash
for f in $(find ../raw -size 0); do BN=$(basename $f .raw); awk 'NR==1{sub(/^\xef\xbb\xbf/,"")}1' $BN.text > $BN.new; done
```

Para separar metadados:

```sh
  for f in *.text; do
      awk 'BEGIN { text=0; } text<=1 {print} /^---$/ { text = text + 1; }' $f > $(basename $f .text).meta ;
  done
```

## Raw directory

Executar o `make`, o arquivo `Makefile` controla o processo chamando o
`extract.awk`. 




* UDP directory

awk -F \: 'BEGIN {OFS="|"} {n=split($2, arr, /\|/); for (i=1;i<=n;++i) print $1, NR, arr[i] }' nomes.txt > nomes-splited.txt

#+BEGIN_SRC bash
time find ~/work/cpdoc/dhbb/raw -name "*.raw" | xargs ./udpipe --tokenize --tag --parse --outfile=../../cpdoc/dhbb/udp/{}.conllu ../udpipe-ud-2.0-conll17-170315/models/portuguese-ud-2.0-conll17-170315.udpipe
#+END_SRC
     
* Links

- http://pyyaml.org/wiki/PyYAMLDocumentation
- http://www.w3.org/TR/rdf-sparql-query/

* Next Stesp

 - Issue 
 - https://stackoverflow.com/questions/47274540/how-to-improve-sentence-segmentation-of-nltk
