# Netcad Sablon Modulu

Netcad 8.5.6.1095 icin KYA Ici / KYA Disi duzenlenebilir cizim sablonlari.

## Hedef kullanim
1. KYA turu, mahalle, ada, parsel ve olcek secilir.
2. "Sablon yerlestir" komutu baslatilir.
3. Netcad ekraninda yerlestirme noktasi tiklanir.
4. Cerceve, baslik ve aciklama alanlari Netcad cizim nesneleri olarak eklenir; resim kullanilmaz.

## Teknik yaklasim
- Netcad NVB makro arayuzu kullanilacak.
- Diyalog: NewBDialog / GetString / GetRadio / GetCombo / GetFloat / ShowModal.
- Nokta secimi: SelectPoint.
- Metin: MakeText + AddObject.
- Cizgiler: MakeLine + AddObject.
- Olcek donusumu: kagit olcusundeki mm degerleri, secilen olcegin paydasi ile model birimine cevrilir. 1/1000 sablon, 1/500'e gore iki kat model alani kaplar; kagit uzerindeki gorunur boyut korunur.

## Guvenlik ve test
Ilk test bos/yeni bir Netcad projesinde yapilacak. Mevcut projeye otomatik degisiklik uygulanmayacak. Netcad 8.5.6.1095 uzerinde makro soz dizimi ve cizim nesnesi davranisi dogrulanmadan "tamamlandi" kabul edilmeyecek.

## Ilk surum kapsam
- KYA Ici ve KYA Disi secimi
- Mahalle / Ada / Parsel alanlari
- 1/500 ve 1/1000 olcek secimi
- Tiklanan noktaya cerceve, baslik ve duzenlenebilir metinler
- Sonraki adimda aciklama metinlerinin sablon bazinda kesinlestirilmesi
