# .gitignore Dosyasının Kullanımı

## Nerede karşılaştım?
Üniversitemizdeki Yapay Zeka Topluluğunun Ar-Ge ekibinde TEKNOFEST yarışmalarına hazırlık kapsamında ortak olarak tamamlamamız gereken eğitimlerden biri Git ve GitHub eğitimiydi. BTK Akademi üzerinden bu eğitimi alırken .gitignore dosyasıyla karşılaştım.

## Ne öğrendim?
.gitignore dosyasının Git tarafından takip edilmesini istemediğim dosya ve klasörleri belirtmek için kullanıldığını öğrendim. Bu sayede gereksiz dosyaların projeye eklenmesini önleyebiliyorum.

## Örnek
```
*.log
.DS_Store
temp/
```

Bu örnekte log dosyaları, macOS tarafından oluşturulan .DS_Store dosyaları ve temp klasörü Git tarafından önceden takip edilmiyorsa yok sayılır.

## Kaynak
[BTK Akademi - Versiyon Kontrolleri: Git ve GitHub](https://www.btkakademi.gov.tr/portal/course/versiyon-kontrolleri-git-ve-github-19439)
