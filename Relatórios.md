
Números de APPOS por arquivo:

```
$ awk '$0 ~ /^[0-9]+/ && $8 ~ /appos/ {split($10,a,"|"); print FILENAME}' {1..20}.conllu | sort | uniq -c  | sort -n
   8 1.conllu
   8 12.conllu
   8 3.conllu
   9 5.conllu
   9 9.conllu
  10 17.conllu
  11 14.conllu
  12 16.conllu
  13 13.conllu
  13 20.conllu
  15 11.conllu
  24 4.conllu
  30 19.conllu
  32 6.conllu
  35 18.conllu
  37 10.conllu
  37 15.conllu
  60 7.conllu
  61 2.conllu
 135 8.conllu
```

Distribuição dos tipos:

```
$ awk '$0 ~ /^[0-9]+/ && $8 ~ /appos/ {split($10,a,"|"); print a[1]}' {1..20}.conllu | sort | uniq -c | sort -n
   1 &vinculo-pers
   2 &date-inv
   2 &part
   7 &attrib-inv
   9 &loc
  10 &vinculo-fam-inv
  11 &vinculo-inst
  20 &vinculo-fam
  23 &date
  27 &attrib
  30 &role
  41 &part-inv
 116 &ident
 124 &role-inv
```


```
#+name:teste
|   1 | &vinculo-pers    |
|   2 | &date-inv        |
|   2 | &part            |
|   7 | &attrib-inv      |
|   9 | &loc             |
|  10 | &vinculo-fam-inv |
|  11 | &vinculo-inst    |
|  20 | &vinculo-fam     |
|  23 | &date            |
|  27 | &attrib          |
|  30 | &role            |
|  41 | &part-inv        |
| 116 | &ident           |
| 124 | &role-inv        |

#+BEGIN_SRC elisp :var dados=teste
(apply #'+ (mapcar #'car dados))
#+END_SRC

#+RESULTS:
: 423
```
