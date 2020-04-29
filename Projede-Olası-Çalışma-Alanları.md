

* dağıtımda accepted edilen amount un updatei olabiliyor mu

## İzin / Yetki
* İhraccı Custodylerden gelen bütün talebi görebilir mi ?
* Custody Custodylerden gelen bütün talepleri görebilir mi ?

## Ekranlar
* Custody'nin kimde ne kadar Pare/Security Token olduğunu gösteren ekranı ?
* Pare/Security Token Transfer ekranı ?
* MKK admin ekranları contract izin/yetki atamaları vb. işlemler için


## Cases
## Case 1 : Custody'nin issuer adına tüm işleri yapması
* Custody issuer adına bir bir BC adresi oluşturur, sahipliği custody'de . 
* Oluşturduğu bu address üzerinden issuer adına işleri yürütür. (İhraç oluşturma, Talepleri Onaylama ..vs)
---
* Custody'nin ihraç BC hesabı oluşturması için bir ekran yok ? (issuer için sadece bir addres alıyor deploy edilmiyor)
* İhraccı kendi adına iş yapabilmesi için Custody ye bir şekilde bir yetki verecek mi ? Bununla ilgili Bc de bir mekanizma olacak mı ?
* BC kullanan veya kullanmayan İhraccı adına oluşturulan bu addresten İhraccının bir şekilde haberi olacak mı ?
* Yani İhraccının daha önce var olan BC hesabına entegre gibi durumlar olabilir mi ?




## Teknik İyileştirmeler
* Tüm contract eventleri dinlenmeli ve gerekli aksiyonlar alınmalı.
* Contract error handling / debugging / logging ... üzerinde çalışılmalı.
* Contract geliştirirken dikkat edilecek security practiceler araştırılmalı.
* Contract performansı şimdilik 2. planda ama ileride çalışılacak bir konu (minimum gas harcama)


