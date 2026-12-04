# Cebim

Kişisel gelir-gider ve bütçe takip uygulaması (Android APK). Annenden, babandan, burstan gelen parayı; nakit, banka ve kumbaradaki parayı; giderlerini tek ekranda takip edersin.

## APK'yı indir

**[Son sürümü indir (Cebim.apk)](../../releases/latest/download/Cebim.apk)**

Tablette dosyaya dokun, “bilinmeyen kaynaklardan yükleme” izni sorarsa izin ver.

## Özellikler

Alttaki sekmeler: **Özet**, **Defter**, **Ekle**, **Asistan**, **Hesaplar**.


- Toplam para (nakit + banka + kumbara) ve ay içindeki bakiye grafiği, ay sonu tahmini
- Gelir, gider ve hesaplar arası transfer kaydı; kategoriler ve gelir kaynakları (Annem, Babam, KYK…)
- Aylık harcama sınırı, günlük harcama hakkı, biriktirme hedefi
- Arama yapılabilen hesap defteri, düzenleme, silme ve geri alma
- Yedekle / geri yükle ve CSV kopyalama
- Asistan (Google Gemini, ücretsiz anahtarla): harcamalarını sorabilir ya da “babam 500 verdi” yazarak kayıt ekletebilirsin. Anahtarı [aistudio.google.com/apikey](https://aistudio.google.com/apikey) adresinden alıp uygulamadaki Asistan sekmesine yapıştırman yeterli.

Kayıtlar yalnızca cihazda saklanır.

## Nasıl derleniyor

`main` dalına her gönderimde GitHub Actions uygulamayı [Capacitor](https://capacitorjs.com) ile derler ve **Releases** sayfasına yeni bir `Cebim.apk` koyar. Uygulamanın kendisi `www/index.html` dosyasıdır.

`keys/debug.keystore`, her sürümün aynı anahtarla imzalanması içindir; böylece yeni sürümü eskisinin üstüne kurunca veriler silinmez. Bu bir test (debug) anahtarıdır; Play Store için kullanılmaz.
