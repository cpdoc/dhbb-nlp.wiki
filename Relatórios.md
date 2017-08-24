
Números de APPOS por arquivo:

```
$ awk '$0 ~ /^[0-9]+/ && $8 ~ /appos/ {split($10,a,"|"); print FILENAME}' {1..20}.conllu | sort | uniq -c
   8 1.conllu
  37 10.conllu
  15 11.conllu
   8 12.conllu
  13 13.conllu
  11 14.conllu
  37 15.conllu
  12 16.conllu
  10 17.conllu
  35 18.conllu
  30 19.conllu
  61 2.conllu
  13 20.conllu
   8 3.conllu
  24 4.conllu
   9 5.conllu
  32 6.conllu
  60 7.conllu
 135 8.conllu
   9 9.conllu
```

Distribuição e ocorrência das relações:

```
$ awk '$0 ~ /^[0-9]+/ && $8 ~ /appos/ {split($10,a,"|"); print a[1]}' {1..20}.conllu | sort | uniq -c
  27 &attrib
   7 &attrib-inv
  23 &date
   2 &date-inv
 116 &ident
   9 &loc
   2 &part
  41 &part-inv
  30 &role
 124 &role-inv
  20 &vinculo-fam
  10 &vinculo-fam-inv
  11 &vinculo-inst
   1 &vinculo-pers
```
