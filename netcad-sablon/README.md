# Netcad 8.5 – KYA Şablon Yerleştirme Modülü

Bu klasör, Netcad 8.5.6.1095 için KYA İçi / KYA Dışı şablon yerleştirme aracının geliştirilmesi içindir.

## Hedef kullanım
1. KYA İçi veya KYA Dışı seçilir.
2. Mahalle, ada ve parsel bilgileri girilir.
3. Ölçek seçilir (ilk hedef: 1/500 ve 1/1000).
4. Kullanıcı Netcad çizim ekranında yerleştirme noktasını tıklar.
5. Çerçeve, başlık ve açıklamalar resim olarak değil, düzenlenebilir Netcad çizim nesneleri olarak oluşturulur.

## Teknik yaklaşım
- Netcad'in NVB makro altyapısı ve Netcad nesne oluşturma fonksiyonları kullanılacak.
- Kullanıcıdan bilgi almak için Netcad makro diyalogu; yerleştirme noktası için Netcad nokta seçimi kullanılacak.
- Çizgiler ve metinler ayrı Netcad nesneleri olacak.
- Ölçek dönüşümü tek bir hesaplama katmanında yapılacak. Örneğin aynı kağıt üzeri yazı yüksekliği için 1/1000 model yazı yüksekliği, 1/500 değerinin iki katı olacak.
- Mevcut çizimdeki nesneler değiştirilmeden yalnızca yeni şablon nesneleri eklenecek.

## Geliştirme sırası
1. Netcad 8.5.6.1095 üzerinde NVB açılışı, diyalog ve nokta seçimini doğrulama.
2. Boş/test çiziminde çerçeve ve tek satır metin oluşturma.
3. KYA İçi ve KYA Dışı metin bloklarını görsele göre tamamlama.
4. Ölçek ve yerleşim ölçülerini doğrulama.
5. Menüye eklenebilir son NVB dosyasını hazırlama.

## Güvenlik / test
İlk deneme boş bir NCZ çiziminde yapılacak. Kullanıcının asıl projesinde test edilmeden önce geri alınabilirlik ve tabaka davranışı kontrol edilecek.

## Not
İlk görseldeki çerçeve ve metinlerin kesin kağıt ölçüleri henüz verilmedi. İlk prototipte ölçüler parametreli tutulacak; Netcad çıktısı görüldükten sonra sabitlenecek.
