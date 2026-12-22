# Netcad KYA Sablon Modulu

Netcad 8.5.6.1095 icin ayri gelistirilen KYA ici / KYA disi sablon yerlestirme araci.

## Dosyalar
- `KYA_Sablon_Yerlestir.nvb`: ilk calisan akisi hedefleyen makro prototipi.

## Ilk prototipin yaptiklari
1. Sablon turu (KYA ICI / KYA DISI), mahalle, ada, parsel ve olcek bilgisini sorar.
2. Netcad grafik ekraninda sol alt yerlestirme noktasini tiklatir.
3. Cerceveyi dort ayri dogru objesi olarak cizer.
4. Baslik ve aciklama satirlarini ayri, duzenlenebilir yazi objeleri olarak ekler.
5. Urettigi objeleri `KYA_SABLON` tabakasinda toplar.

## Olcek mantigi
Cerceve ve yazi yukseklikleri kagit uzerindeki mm degerlerinden hesaplanir. Model biriminde 1/1000, 1/500'e gore iki kat; 1/2000 dort kat buyuk olur. Boylece kagit ciktisindaki boyut hedeflenir.

## Netcad'de deneme
1. Once bos/yeni bir Netcad projesi acin. Mevcut calisma dosyanizda ilk denemeyi yapmayin.
2. Netcad > Araclar > Makro Duzenleyici / Makro Calistir bolumunu acin.
3. `KYA_Sablon_Yerlestir.nvb` dosyasini acip calistirin.
4. Bilgileri girin, sonra grafik ekranda yerlestirme noktasina tiklayin.
5. Olusan cerceve ve yazilarin ayri ayri secilip duzenlenebildigini kontrol edin.

## Onemli prototip notu
Bu ilk surum, Netcad makro API'sinin bilinen NVB ornekleri esas alinarak hazirlandi. Netcad 8.5.6.1095 kurulumunda fiilen calistirilip dogrulanmis degildir. Ilk testte hata cikarsa hata metni veya ekran goruntusuyle yalnizca ilgili API uyumunu duzeltecegiz; mevcut projeye otomatik islem yaptirmayacagiz.

Gorseldeki orijinal aciklama metinleri bu prototipte taslak olarak girilmistir. Sonraki adimda metinleri ve olcu/konumlarini referans gorselle birebir eslestirecegiz.
