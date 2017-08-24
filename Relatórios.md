
Números de APPOS por arquivo:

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
