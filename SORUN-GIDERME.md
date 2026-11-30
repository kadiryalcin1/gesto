# Sorun giderme

Burada çözümü olmayan bir sorun görürsen [GERI-BILDIRIM.md](GERI-BILDIRIM.md)'deki yollardan biriyle bildir.

**İlk bakılacak yer:** Gesto penceresindeyken **⌥⌘T** ile Dokunuş testi'ni aç. En alttaki **Çalışmayan eylem** satırı, en son çalışmayan eylemin nedenini yazar. Bkz. [Kılavuz › Dokunuş testi](KILAVUZ.md#dokunus-testi).

---

### Kurulum ve açılış

**"Gesto açılmadı · Apple doğrulayamadı" uyarısı çıkıyor.**
Beklenen bir durum. Sistem Ayarları › Gizlilik ve Güvenlik'in en altındaki **Yine de Aç**'a bas. Ayrıntılar: [README › İndir ve kur](README.md#indir-ve-kur).

**"Yine de Aç" düğmesini göremiyorum.**
Önce Gesto'yu bir kez açmayı dene (uyarı çıksın), sonra Gizlilik ve Güvenlik sayfasını **yeniden** aç; düğme yalnızca son engellenen uygulama için, açmayı denedikten sonra yaklaşık bir saat görünür.

**"Gesto hasarlı, Çöp Sepeti'ne taşınmalı" diyor.**
Dosya indirilirken bozulmuş olabilir. `.dmg`'yi yeniden indir. Sorun sürerse Terminal'de şunu çalıştırıp Gesto'yu yeniden aç:
```
xattr -dr com.apple.quarantine /Applications/Gesto.app
```

**Mac'i yeniden başlatınca Gesto açılmıyor.**
"Girişte başlat" başta kapalıdır. **Ayarlar › Sistem › Girişte başlat**'ı aç. Altında "onaylaman gerekiyor" yazıyorsa Sistem Ayarları › Genel › Giriş Öğeleri'nden Gesto'ya izin ver.

<a id="izin"></a>

### İzin

**İzni verdim ama Gesto hâlâ izin istiyor.**
1. Gesto'dan çık (menü çubuğu simgesi › Gesto'dan çık).
2. Sistem Ayarları › Gizlilik ve Güvenlik › Erişilebilirlik'te Gesto'yu seç ve **−** ile sil.
3. Gesto'yu yeniden aç ve izni baştan ver.

Bu durum çoğunlukla Gesto güncellendikten sonra olur: macOS izni uygulamanın imzasına bağlar.

### Jestler

**Hiçbir jest çalışmıyor.**
- Menü çubuğu simgesindeki anahtar açık mı? Gesto **duraklatılmış** olabilir.
- Ayarlar › Sistem › Erişilebilirlik izni "Verildi" mi?
- Kütüphane'de jestin **Etkin** anahtarı açık mı?
- Magic Trackpad kullanıyorsan sağ üstteki cihaz seçicide turuncu nokta var mı (bağlı değil)?

**Uykudan sonra jestler birkaç saniye çalışmıyor.**
Gesto trackpad'i uyanınca yeniden bağlar; birkaç saniye beklemek yeterli.

**Bir jest bazen tanınmıyor.**
- Kütüphane › jest › **Ayrıntılar › Hassasiyet**'i biraz yükselt.
- Ayarlar › Algılama'da **İzleme hızı** ve **Tanıma eşiği**'ni dene; bozduysan **Varsayılan ayarlara döndür**.
- ⌥⌘T › tanıma günlüğünde hareketin neye benzediğine bak.

**Bir jest istemeden tetikleniyor (yazarken, video izlerken).**
- O jestin **Hassasiyet**'ini düşür.
- Ayarlar › Algılama › **Avuç içi reddi** açık olsun.
- Gerekirse hareketi daha az doğal yapılan bir hareketle değiştir (ör. çift dokunma yerine üç kez dokunma).

**Gesto'nun jesti ile macOS'un jesti aynı anda çalışıyor.**
Bu bir çakışma. Ayarlar simgesindeki turuncu noktaya bak; **Ayarlar › Çakışmalar**'dan çöz. Bkz. [Çakışmalar](KILAVUZ.md#cakismalar) ve [macOS trackpad jestleri](KILAVUZ.md#macos-jestleri).

**macOS'un 4 parmak jestlerini kapattım, Sistem Ayarları'nı açınca geri açıldı.**
Ayarlar › Sistem › macOS trackpad jestleri'nde **macOS geri yazarsa yeniden uygula**'yı aç. Gesto değişikliği bir saniyeden kısa sürede fark edip düzeltir.

### Sert basış ve bölgeler

**Bölgedeki sert basış çalışmıyor.**
- Trackpad'in Force Touch olması gerekir (2015'ten sonraki çoğu MacBook ve Magic Trackpad 2 ya da sonrası).
- Sistem Ayarları › Trackpad'de **Sert tıklama ve dokunsal geri bildirim** açık olmalı.
- ⌥⌘T › Sert basış tanılaması'nda sayı artıyor mu bak.

**Sert basınca bir sözlük ya da bağlantı önizlemesi de açılıyor.**
Sistem Ayarları › Trackpad › **Ara ve veri algılayıcıları**'nı **Kapalı** yap.

### Eylemler

**Klavye kısayolu ya da pencere eylemi bir şey yapmıyor.**
Erişilebilirlik izni gerekir; yukarıdaki [İzin](#izin) adımlarına bak. Bazı uygulamalar pencerelerinin taşınmasına izin vermez; ⌥⌘T bunu yazar.

**Sağdaki / soldaki masaüstüne geç çalışmıyor.**
Sistem Ayarları › Klavye › Klavye Kısayolları › Mission Control'de **Bir alan sola / sağa git** (⌃← / ⌃→) açık olmalı.

**Pencereyi kapat bir pencerede çalışmıyor.**
Masaüstü seçiliyken (Finder'da hiçbir pencere öndeyken) kapatılacak pencere yoktur. Tam ekrandaki pencereler önce tam ekrandan çıkarılıp kapatılır; bir saniye kadar sürebilir.

**Kestirme çalışmıyor.**
Kestirmeyi bir kez **Kestirmeler** uygulamasında çalıştır ve istediği izinleri ver. Adını değiştirdiysen jeste yeniden ata. iPhone'a özel kestirmeler (ör. iPhone ayarları) Mac'te bir şey yapmaz.

**Videoyu ileri / geri sar sayfayı kaydırıyor.**
Bu eylem → / ← tuşu gönderir; önce videonun üstüne bir kez tıkla ki oynatıcı seçili olsun.

**Çalışma düzeni bazı pencereleri yerine oturtmuyor.**
- **Sahne Yöneticisi** açıksa düzenleyicide **Uygularken Sahne Yöneticisi'ni kapat**'ı işaretle.
- Bazı uygulamaların en küçük pencere boyutu vardır; dar bir bölmeye sığmayabilir (⌥⌘T "bu kadar küçülemiyor" yazar).
- Düzenleyicideki **Düzen nasıl uygulanır?** kutusuna bak.

### Kaldırdıktan sonra

**Gesto'yu sildim, macOS'un 4 parmak jestleri kapalı kaldı.**
Gesto'yu yeniden kurup **Ayarlar › Sistem › macOS trackpad jestleri › Geri yükle…** de. Ya da yedek klasöründeki betiği çalıştır:
```
zsh ~/Library/Application\ Support/Gesto/Yedekler/macos-jestleri/geri-yukle.sh
```
