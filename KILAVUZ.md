# Gesto kılavuzu

Bu kılavuz Gesto 1.0'ın her ekranını ve ayarını anlatır. Kurulum için önce [README](README.md#indir-ve-kur)'ye bak.

**İçindekiler**

1. [İlk açılış ve izin](#izin)
2. [Uygulama turu](#tur)
3. [Kütüphane](#kutuphane)
4. [Yeni jest kaydetmek](#kaydet)
5. [Eylemler](#eylemler)
6. [Bölgeler](#bolgeler)
7. [Profiller](#profiller)
8. [Çalışma düzeni](#calisma-duzeni)
9. [Magic Trackpad](#magic-trackpad)
10. [Çakışmalar](#cakismalar)
11. [macOS trackpad jestleri](#macos-jestleri)
12. [Özet](#ozet)
13. [Ayarlar](#ayarlar)
14. [Menü çubuğu ve jest göstergesi](#menu-cubugu)
15. [Dokunuş testi](#dokunus-testi)
16. [Gizlilik ve veriler](#gizlilik)
17. [Güncelleme ve kaldırma](#guncelleme)
18. [Klavye kısayolları](#kisayollar)

**Birkaç sözcük:** *Jest*, bir hareket ile bir eylemin eşleşmesidir ("4 parmakla sola kaydır → Sola yasla"). *Hareket*, trackpad'de yaptığın şeydir. *Eylem*, hareket tanınınca Gesto'nun yaptığı iştir.

---

<a id="izin"></a>
## 1. İlk açılış ve izin

Gesto ilk açılışta kısa bir logo animasyonu oynatır ve **tek bir izin** ister: **Erişilebilirlik**.

<p align="center"><img src="gorseller/izin.png" width="640" alt="İzin ekranı"></p>

Ekranda üç kısım var:

- **Bu izinle Gesto:** klavye kısayolu gönderir, pencereleri taşır ve boyutlandırır, uygulamaları öne getirir.
- **Gesto asla:** yazdıklarını okumaz, ekranını kaydetmez, internete hiçbir şey göndermez.
- **Nasıl izin verilir?** Sistem Ayarları'nda nereye basacağını gösteren bir animasyon.

**Adımlar**

1. **İzin ver**'e bas. macOS kendi izin penceresini açar; oradan **Sistem Ayarları'nı Aç**'ı seç.
2. **Gizlilik ve Güvenlik › Erişilebilirlik**'te listede **Gesto**'yu bul ve anahtarını aç (şifren istenebilir).
3. Gesto'ya dön. Kartlar kaybolur ve **Devam** düğmesi etkinleşir.

> **Neden yalnızca bu izin?** Trackpad'deki parmakları okumak için ayrı bir izin ("Giriş İzleme") gerekmiyor. Gesto bu yüzden yalnızca Erişilebilirlik ister.

**İzni sonradan kapatırsan:** Gesto'ya döndüğünde *"Erişilebilirlik izni kapatılmış"* ekranı çıkar ve jestler duraklar. Anahtarı yeniden açıp **Devam**'a basınca her şey kaldığı yerden sürer.

<p align="center"><img src="gorseller/izin-kapali.png" width="560" alt="İzin kapatılmış ekranı"></p>

---

<a id="tur"></a>
## 2. Uygulama turu

İzinden sonra 10 adımlık animasyonlu bir tur başlar. Bir ışık halkası her adımda ilgili yeri gösterir: kartlar, Eylemi değiştir, Kaydet, Bölgeler, Profiller, cihaz seçici, Ayarlar.

<p align="center"><img src="gorseller/tur.png" width="720" alt="Uygulama turu, Hemen dene adımı"></p>

- **2. adım · Hemen dene:** Trackpad'inde **3 parmakla çift dokun**. Spotlight açılır, balonda başarı animasyonu oynar ve tur kendiliğinden ilerler. (Spotlight'ı kapatmak için Esc.)
- **Geri / İleri:** ← tuşu ya da Return ile de ilerleyebilirsin.
- **Turu atla:** Sağ üstteki düğme ya da Esc.
- **Son adım:** *"Mac açıldığında Gesto da başlasın"* anahtarı. Başta kapalıdır; açarsan Gesto her açılışta menü çubuğunda kendiliğinden başlar.

Tur bir kez gösterilir. Yeniden izlemek için: **Ayarlar › Sistem › Uygulama turu › Yeniden başlat**.

---

<a id="kutuphane"></a>
## 3. Kütüphane

Gesto'nun ana ekranı. Üstte gezinme çubuğu (Kütüphane · Kaydet · Bölgeler · Profiller), sağda cihaz seçici ve Ayarlar simgesi var.

<p align="center"><img src="gorseller/kutuphane.png" width="820" alt="Kütüphane"></p>

**Üst kısım**

- **MACBOOK TRACKPAD · N ETKİN JEST:** seçili cihaz ve çalışan jest sayısı.
- **Bu hafta N jest · Özet ›:** bu hafta kaç jest yaptığın; tıklayınca [Özet](#ozet) açılır.
- **Trackpad çizimi:** seçili jestin hareketi canlı animasyonla oynar.
- **Seçili jestin adı ve eylemi**, altında üç düğme:
  - **Etkin:** jesti silmeden açıp kapatır. Kapalı jestin kartında "KAPALI" yazar.
  - **Eylemi değiştir:** eylem seçiciyi açar (bkz. [Eylemler](#eylemler)).
  - **Ayrıntılar:** aşağıdaki ayarları açar.

**Ayrıntılar**

| Ayar | Ne işe yarar |
|---|---|
| **Jest adı** | Kartta görünen ad. Boş bırakırsan eylemin adı kullanılır; o durumda eylemi değiştirince ad da kendiliğinden değişir. Kendi verdiğin ad korunur. |
| **Hassasiyet** | Bu jestin ne kadar kolay tanınacağı. Yükseltirsen daha toleranslı (özensiz yapılan hareket de tanınır), düşürürsen daha kesin olur. Bir jest istemeden tetikleniyorsa düşür, zor tanınıyorsa yükselt. |
| **Dokunsal geri bildirim** | Jest tanınınca trackpad hafifçe "tık" diye titreşir (Force Touch trackpad). |
| **Kapsam** | Kütüphane jestleri tüm uygulamalarda çalışır. Yalnızca bir uygulamada çalışan jest için [Profiller](#profiller)'i kullan. |
| **Kullanım** | Bu jesti kaç kez yaptığın. |
| **Jesti sil** | Jesti siler; çıkan bildirimde **Geri al** ile geri getirebilirsin. |

**Jestlerin (kartlar)**

- Bir karta tıkla: seçilir ve yukarıda animasyonu oynar.
- **+ Yeni jest:** [Kaydet](#kaydet) ekranını açar.
- **Sürükle-bırak:** kartları sürükleyerek sıralayabilirsin.
- **Jestleri temizle (süpürge-kova simgesi):** birden fazla jesti seçip birlikte silmeni sağlar. Simgeye bas, silmek istediğin kartları işaretle, **Sil**'e bas. Fikrini değiştirirsen bildirimdeki **Geri al** hepsini eski yerlerine koyar.

<p align="center"><img src="gorseller/temizle.png" width="560" alt="Jestleri temizle"></p>

**Kartın sağ üstündeki turuncu nokta:** Bu jestin hareketini macOS ya da başka bir jestin de kullandığını gösterir. Bkz. [Çakışmalar](#cakismalar).

---

<a id="kaydet"></a>
## 4. Yeni jest kaydetmek

**Kaydet** sekmesinde Gesto'ya yeni bir hareket öğretirsin. Hareketi bir kez yapman yeterli; Gesto tanır ve sana eylem seçtirir.

<p align="center"><img src="gorseller/kaydet.png" width="720" alt="Kaydet ekranı"></p>

1. İstersen **jestine bir ad ver** (boş bırakırsan eylemin adı kullanılır).
2. Kayıt türünü seç: **Çoklu dokunuş** ya da **Serbest çizim**.
3. Hareketi trackpad'de yap. Kayıt alanında parmakların canlı görünür; parmaklarını kaldırınca kayıt biter.
4. Altta hareketin özeti çıkar (ör. *"4 parmak · Sola · 0,42 sn"*). Beğenmediysen hareketi yeniden yapman yeterli.
5. **Devam**'a bas (ya da Return) ve [eylemi seç](#eylemler).

### Çoklu dokunuş

| Hareket | Parmak | Ayrıntı |
|---|---|---|
| **Dokunma** | 3, 4, 5 | 1, 2 ya da 3 kez. Gesto ikinci dokunmayı kısa bir süre bekler. |
| **Kaydırma** | 3, 4, 5 | Yukarı, aşağı, sola, sağa. |
| **Sıkıştırma / açma** | 3, 4, 5 | Parmakları birbirine yaklaştır ya da aç. |
| **Kenardan kaydırma** | 2, 3 | Trackpad'in kenarından başlayıp içeri doğru. |
| **Sert basış** | 1 | Kayıt alanının yanındaki **Sert basış** çipini aç, ikinci tıkı hissedene kadar bastır. |

<p align="center">
<img src="gorseller/gif/dokunma.gif" width="190"> <img src="gorseller/gif/kaydirma.gif" width="190"> <img src="gorseller/gif/sikistirma.gif" width="190"> <img src="gorseller/gif/kenardan-kaydirma.gif" width="190">
</p>

**Neden 1 ve 2 parmak yok?** Tek parmak imleçtir, iki parmak macOS'ta kaydırma ve yakınlaştırmadır. Gesto bu hareketleri yakalarsa normal kullanımın bozulur. Bu yüzden 1–2 parmakla bir şey yaparsan Gesto bunu açıklayan bir uyarı gösterir. (İki istisna: 2 parmakla kenardan kaydırma ve [bölgelerde](#bolgeler) 1–2 parmakla dokunma.)

**Önerilen boş hareketler:** Henüz bir şey kaydetmediysen altta, ne macOS'un ne de senin jestlerinin kullandığı hareketler çip olarak listelenir. Birine tıklarsan hareketi yapmana gerek kalmadan doğrudan eylem seçimine geçersin.

**Çakışma uyarısı:** Kaydettiğin hareketi macOS da kullanıyorsa (ör. 3 parmakla yukarı kaydırma = Mission Control) altta turuncu bir uyarı çıkar. **Çöz** seni ilgili ayara götürür. Bkz. [macOS trackpad jestleri](#macos-jestleri).

**"Tekrar dene" görürsen:** Hareket anlaşılamamıştır; altında nedeni yazar (ör. *"Basılı tutma henüz desteklenmiyor; hareketi daha kısa yap"*). Ortadaki **Yeniden dene** düğmesine bas ya da hareketi doğrudan yeniden yap.

### Serbest çizim

Tek parmakla trackpad'e bir şekil çiz: daire, yıldız, üçgen, bir harf… Parmağını kaldırınca çizim kaydedilir ve kayıt alanında çizildiği yerde gösterilir.

<p align="center"><img src="gorseller/serbest-cizim.png" width="620" alt="Serbest çizim"></p>

- Kayıttan sonra imleci serbestçe kullanabilirsin; kayıt bozulmaz. Değiştirmek için **Yeniden çiz**.
- **Tanıma hassasiyeti:** Kesin ↔ Toleranslı. Önerilen değerden uzaklaşırsan bir uyarı çıkar: çok toleranslı olursa benzer şekiller (daire ve kare) karışabilir; çok kesin olursa elle çizilen şekiller çoğu zaman tanınmaz. **Önerilene dön** ile geri alırsın.

<p align="center"><img src="gorseller/hassasiyet.png" width="460" alt="Tanıma hassasiyeti uyarısı"></p>

**Kenar boyunca kaydırma** da serbest çizim modunda kaydedilir: parmağını trackpad'in bir kenarının dibine koy ve kenar boyunca kaydır (ör. sağ kenarda yukarı). Bu hareket **süreklidir**: parmak kaydıkça eylem tekrar tekrar çalışır. Ses ve parlaklık için idealdir.

<p align="center"><img src="gorseller/gif/kenar-boyunca.gif" width="220"> <img src="gorseller/gif/serbest-cizim.gif" width="220"></p>

---

<a id="eylemler"></a>
## 5. Eylemler

Bir jesti kaydettikten sonra ya da **Eylemi değiştir**'e basınca eylem seçici açılır. Solda kategoriler, sağda eylemler var. Üstteki arama kutusuna yazarak bütün kategorilerde arayabilirsin; her kelime ayrı aranır (ör. *"video sar"*).

<p align="center"><img src="gorseller/eylem-sec.png" width="620" alt="Eylem seçici"></p>

| Kategori | Eylemler |
|---|---|
| **Sistem** | Mission Control · Uygulama pencereleri · Masaüstünü göster · Uygulamalar · Soldaki / Sağdaki masaüstüne geç · Spotlight · Ekran görüntüsü (seçili alan, tüm ekran, araçlar) · Ekranı kilitle · Ekran koruyucuyu başlat · Ekranı kapat · Mac'i uyut |
| **Pencere yönetimi** | Sola / Sağa / Üste / Alta yasla · Dört çeyrek · Sol / Orta / Sağ üçte bir · Ekranı doldur · Ortala · Tam ekrana geç / çık · Sonraki / Önceki ekrana taşı · Pencereyi küçült · Pencereyi kapat · Uygulamanın sonraki penceresi · [Çalışma düzenleri](#calisma-duzeni) |
| **Uygulamalar** | Uygulamayı gizle · Diğer uygulamaları gizle · Uygulamadan çık · Takvim, Notlar, Safari, Terminal'i aç · **Başka bir uygulama…** (istediğin uygulamayı seç) |
| **Ses ve medya** | Sesi aç / kıs / kapat · Oynat / Duraklat · Sonraki / Önceki parça · Videoyu ileri / geri sar |
| **Parlaklık ve ışık** | Ekran parlaklığını artır / azalt · Klavye ışığını artır / azalt |
| **Klavye kısayolu** | **Kısayol kaydet…** (herhangi bir tuş bileşimi, oklu kısayollar dahil) · Kopyala · Kes · Yapıştır · Geri al · Yinele · Tümünü seç · Kaydet · Bul |
| **Tarayıcı ve sekmeler** | Yeni sekme · Sekmeyi kapat · Kapatılan sekmeyi geri aç · Sonraki / Önceki sekme · Sayfayı yenile · Sayfa başı / sonu |
| **Fare** | Orta tık (tarayıcıda bağlantıyı yeni sekmede açar) · Sağ tık · Çift tık |
| **Dosya, web ve metin** | **Dosya ya da klasör aç…** · **Web adresi aç…** · **Metin yaz…** (Türkçe karakter ve emoji dahil; panoyu değiştirmez) |
| **Kestirmeler** | Kestirmeler uygulamasındaki bütün kestirmelerin |

**Bilmen gerekenler**

- **Pencereyi kapat** pencerenin kendi kapatma düğmesine basar (⌘W tarayıcıda yalnızca sekmeyi kapatırdı). Pencere tam ekrandaysa önce tam ekrandan çıkarır.
- **Videoyu ileri / geri sar** öndeki uygulamaya → / ← tuşu gönderir (YouTube'da 5 sn). Video oynatıcı seçili değilse metin imlecini ya da sayfayı oynatabilir; önce videoya bir kez tıkla. Kenar boyunca kaydırmaya atarsan parmağını kaydırdıkça sarar.
- **Kestirmeler:** Bir kestirme ilk kez çalışırken izin isteyebilir (ör. "Safari'de adres açılsın mı?"). Böyle bir kestirmeyi bir kez **Kestirmeler** uygulamasında çalıştırıp izni ver. Gesto kestirmeyi Kestirmeler uygulamasını öne getirmeden çalıştırır.
- **Mac'i uyut** ve **Ekranı kapat**'ı yanlışlıkla tetiklenmeyecek bir harekete ata (ör. 5 parmakla üç kez dokunma).
- Gri görünen satırlar (Bildirim Merkezi, Odak modu, AppleScript, Kabuk komutu) **yakında** eklenecek.

---

<a id="bolgeler"></a>
## 6. Bölgeler

Trackpad'in **köşelerine ve kenarlarına** ayrı eylemler atayabilirsin. Yüzey 3×3'e bölünür: 4 köşe, 4 kenar ve orta. **Orta alan her zaman normal imleçtir.**

<p align="center"><img src="gorseller/bolgeler.png" width="640" alt="Bölgeler"></p>

1. Bir bölgeye tıkla.
2. **Tetikleyici**'yi seç: **Dokun**, **Çift dokun** ya da **Sert bas**.
3. **Parmak sayısı**'nı seç (dokunma için 1–3; sert basış her zaman 1).
4. **Eylem ata** (ya da **Değiştir**) ile eylemi seç.

- **Bölgeyi temizle:** seçili bölgenin eylemini kaldırır.
- **Bölgeler etkin:** bütün bölgeleri bir kerede açıp kapatır.

**İpuçları**

- **Tek parmakla dokunma**, "Dokunarak tıkla" açıksa aynı zamanda tıklama sayılır. 2 ya da 3 parmak daha güvenlidir.
- **Sert basış** en güvenilir bölge tetikleyicisidir: hafif dokunuş normal tıklama olarak kalır, yalnızca ikinci tıka kadar bastırınca çalışır. Trackpad'in kuvvet algılayıcısı tek bir değer ölçtüğü için sert basış tek parmakla yapılır.
- **Sert basış ve "Ara ve veri algılayıcıları":** macOS sert tıklamayı sözcük aramaya ve bağlantı önizlemesine de bağlayabilir. Bölgelerde sert basış kullanıyorsan **Sistem Ayarları › Trackpad › Ara ve veri algılayıcıları**'nı **Kapalı** yap; yoksa jestle birlikte bir önizleme penceresi de açılabilir. ("Üç parmakla dokun" seçeneği, 3 parmakla dokunma jestlerinle çakışır.)
- Sert basışın ilk tıkı imlecin altındaki yere normal bir tıklama olarak gider (ör. videoyu duraklatabilir).

---

<a id="profiller"></a>
## 7. Profiller

Aynı hareket her uygulamada farklı bir iş yapabilir: ör. 3 parmakla sola kaydırma Safari'de önceki sekmeye, Xcode'da başka bir şeye geçsin.

<p align="center"><img src="gorseller/profiller.png" width="640" alt="Profiller"></p>

1. **Ekle · Uygulama** ile bir uygulama seç. Üstte rengiyle bir profil balonu belirir.
2. **+ Kural ekle** ile o uygulamaya özel bir hareket kaydet ve eylemini seç.
3. O uygulama öndeyken profil **kendiliğinden** devreye girer; menü çubuğunda "Etkin · Safari profili" yazar.

- **Genel jestleri devral** (açık): Profilde tanımlı olmayan hareketler Kütüphane'deki gibi çalışır. Kapatırsan o uygulamada **yalnızca** profil kuralları çalışır.
- Her kuralın kendi anahtarı var; profilin tamamını da açıp kapatabilirsin.
- Bir profili kaldırmak için üstteki balonuna **sağ tıkla › profilini kaldır**.

---

<a id="calisma-duzeni"></a>
## 8. Çalışma düzeni

Tek jestle birkaç uygulamayı açıp pencerelerini istediğin yerlere ve ekranlara yerleştirir. Örneğin "Kodlama": Xcode solda üçte iki, Safari sağda üçte bir, Terminal ikinci ekranda.

<p align="center"><img src="gorseller/calisma-duzeni.png" width="560" alt="Çalışma düzeni düzenleyicisi"></p>

**Oluşturmak**

1. Eylem seçicide **Pencere yönetimi › Yeni çalışma düzeni…**'ni seç.
2. Bir ad ver (ör. *Kodlama*).
3. En kolay yol: pencerelerini ekranda istediğin gibi yerleştir ve **Şu anki pencerelerden oluştur**'a bas. Gesto yerlerini yakalar. Ya da **+ Uygulama ekle** ile tek tek ekle.
4. Her uygulama için **yer** (tam alan, yarılar, üçte birler, üçte ikiler, çeyrekler) ve **ekran** seç.
5. **Kaydet**. Düzen artık eylem listesinde "Düzen: Kodlama" olarak görünür; bir jeste ata.

**Düzen nasıl uygulanır?** (düzenleyicide de yazar)

- Listedeki her uygulama açılır: kapalıysa başlatılır, penceresi yoksa yeni bir pencere açtırılır.
- Her uygulamanın yalnızca ana penceresi yerleştirilir; listede en alttaki en önde kalır.
- Tam ekrandaki uygulama önce tam ekrandan çıkarılır, küçültülmüş pencere geri açılır.
- Bazı uygulamaların en küçük pencere boyutu var (ör. Finder); dar bölmeye tam sığmayabilir.
- Düzendeki ekran bağlı değilse o uygulamalar ilk ekrana yerleşir.

**Sahne Yöneticisi:** Açıkken macOS farklı uygulamaların pencerelerini yan yana göstermez. **Uygularken Sahne Yöneticisi'ni kapat** seçeneğini işaretlersen jest önce onu kapatır (Denetim Merkezi'nden yeniden açabilirsin).

---

<a id="magic-trackpad"></a>
## 9. Magic Trackpad

Gesto MacBook trackpad'iyle Magic Trackpad'i ayrı ayrı dinler; iki yüzeydeki parmaklar birbirine karışmaz.

<p align="center"><img src="gorseller/magic-trackpad.png" width="720" alt="Magic Trackpad kütüphanesi"></p>

- **Cihaz seçici (sağ üst):** MacBook ya da Magic Trackpad'i seç. Seçince kısa bir giriş animasyonu oynar (**Atla** ile geçebilirsin). Kütüphane, Kaydet ve Bölgeler seçili cihaza göre değişir.
- **Bağlanınca / kopunca:** "Magic Trackpad bağlandı" bildirimi çıkar. Bağlı değilken cihaz seçicide turuncu nokta, ekranda "Bağlantı bekleniyor" görünür ve kayıt alanı kilitlenir.
- **MacBook jestlerini kullan** (açık): MacBook'taki jestler ve bölgeler Magic Trackpad'de de çalışır. Kapatırsan Magic Trackpad'de yalnızca ona özel jestler çalışır.
- **Magic Trackpad'e özel:** Magic Trackpad seçiliyken kaydettiğin jestler yalnızca orada çalışır.
- **Magic Trackpad'de farklı eylem ata:** MacBook'tan gelen bir jest için Magic Trackpad'de başka bir eylem seçebilirsin; MacBook'ta eski eylemi çalışmaya devam eder.
- **Sürükle-bırak:** "MacBook'tan gelenler" bölümündeki bir jesti "Magic Trackpad'e özel" bölümüne sürükleyerek taşıyabilirsin (**Geri al** ile geri alınır).
- **Bölgeler** Magic Trackpad'in oranında gösterilir; MacBook'tan gelen bölgeler soluk görünür.

Mesafeler milimetre olarak ölçüldüğü için aynı hareket iki farklı boydaki trackpad'de de aynı şekilde tanınır.

---

<a id="cakismalar"></a>
## 10. Çakışmalar

Bir jestin hareketini macOS ya da başka bir Gesto jesti de kullanıyorsa ikisi aynı anda çalışabilir. Böyle bir durumda Ayarlar simgesinde turuncu bir nokta belirir.

<p align="center"><img src="gorseller/cakismalar.png" width="640" alt="Çakışmalar"></p>

**Ayarlar › Sistem › Çakışmalar** ekranında her çakışma için seçenekler var:

- **Önerilenleri uygula:** her çakışma için önerilen çözümü bir kerede uygular.
- Tek tek çözümler: **Jesti değiştir** (yeni bir hareket kaydet), macOS jestini kapatmak için **Ayarları aç**, **Profili aç**, **Bölgeyi düzenle**.
- Her çözümün ardından **Geri al** çıkar.

---

<a id="macos-jestleri"></a>
## 11. macOS trackpad jestleri

**Ayarlar › Sistem › macOS trackpad jestleri.** macOS'un kendi jestlerini ve durumlarını gösterir. Gesto **onayın olmadan hiçbir macOS ayarını değiştirmez**; her değişiklikten önce değişecek ayarların listesini gösterir ve **önce yedek alır**.

<p align="center"><img src="gorseller/macos-jestleri.png" width="560" alt="macOS trackpad jestleri"></p>

**Kopyaları kapat (önerilen)**

macOS bazı işleri iki farklı hareketle yapar: 3 ve 4 parmakla yukarı kaydırma (Mission Control), 3 ve 4 parmakla yana kaydırma, 4 ve 5 parmakla sıkıştırma. **Kopyaları kapat**, az parmaklı hâlini macOS'ta bırakır ve çok parmaklı kopyayı kapatır. Böylece o hareket Gesto'ya serbest kalır.

**Gesto devralsın**

Bir macOS jestini tamamen Gesto'ya devredebilirsin: macOS'ta kapanır ve aynı işi yapan Gesto jestleri eklenir. Örneğin 4 parmak sıkıştırma devralınınca Gesto'ya "Uygulamalar" ve "Masaüstünü göster" eklenir. (5 parmak sıkıştırma devralınınca Gesto jest **eklemez**; iki hareket boşa çıkar ve istediğin eylemi atarsın.)

<p align="center"><img src="gorseller/devralma.png" width="560" alt="Gesto devralsın onay penceresi"></p>

> Devralınan bir jest artık parmağını izlemez; hareket bitince bir kez çalışır. Bildirim Merkezi ve üç parmakla sürükleme devralınamaz.

**macOS'a geri ver:** Devraldığın ya da kapattığın bir jesti eski ayarına döndürür; devralırken eklenen Gesto jestleri silinir.

**macOS geri yazarsa yeniden uygula:** Sistem Ayarları › Trackpad'de bir şeyi değiştirmek, Gesto'nun kapattığı jestleri macOS'ta yeniden açabilir. Bu anahtar açıkken Gesto bunu bir saniyeden kısa sürede fark eder, kendi ayarını yeniden yazar ve Gesto'ya döndüğünde bildirir.

**Koruma**

- **Geri yükle…:** Gesto'nun değiştirdiği bütün anahtarlar, Gesto'dan önceki değerlerine birebir döner. Başka hiçbir ayara dokunulmaz.
- **Yedek klasörünü Finder'da göster:** Yedekte `geri-yukle.sh` dosyası var. Gesto'yu silmiş olsan bile Terminal'de `zsh geri-yukle.sh` yazarak ayarlarını geri yükleyebilirsin.

---

<a id="ozet"></a>
## 12. Özet

Kütüphane'deki **Bu hafta N jest · Özet ›** bağlantısı açar.

<p align="center"><img src="gorseller/ozet.png" width="560" alt="Özet ekranı"></p>

- **Bu hafta N jest yaptın:** gün gün grafik.
- **En çok kullandıkların** ve en sevdiğin jest.
- **Az kullandıkların:** 30 günde en fazla **5** ya da **10** kez kullanılan jestler (eşiği seçebilirsin). Her birinin yanında **Hareketi değiştir** var. En az 30 gündür kullanımda olmayan jestler bu listeye girmez.
- **Kartı paylaş…:** haftalık özetini bir görsel kart olarak Mesajlar, Mail vb. ile paylaşır.

Sayılar yalnızca bu Mac'te tutulur; hangi uygulamada ya da saatte yapıldığı kaydedilmez. Gesto kapansa da sayılar kaybolmaz.

---

<a id="ayarlar"></a>
## 13. Ayarlar

Sağ üstteki dişli simgesi ya da ⌘, ile açılır.

<p align="center"><img src="gorseller/ayarlar.png" width="560" alt="Ayarlar"></p>

**Görünüm**

| Ayar | Açıklama |
|---|---|
| **Tema** | Açık · Koyu · Otomatik (macOS'a uyar) · Special Edition (serif başlıklar, kil rengi vurgu). |
| **Vurgu rengi** | Düğmelerin ve seçimlerin rengi. Tema değişince temanın kendi rengine döner. |
| **Menü çubuğunda göster** | Kapalıyken menü çubuğu simgesi gizlenir ve pencere kapatılınca Gesto da kapanır. |

**Algılama**

| Ayar | Açıklama |
|---|---|
| **İzleme hızı** | Yavaş ↔ Hızlı. Yavaşa doğru ağır yapılan hareketler de kabul edilir; hızlıya doğru yalnızca çevik hareketler tanınır. |
| **Tanıma eşiği** | Kısa ↔ Uzun hareket. Bir kaydırmanın tanınması için parmakların ne kadar yol alması gerektiği. |
| **Avuç içi reddi** | Yazarken avucunun trackpad'e değmesiyle gelen dokunuşları yok sayar. |
| **Varsayılan ayarlara döndür** | Üç algılama ayarını başlangıç değerlerine döndürür. |

**Geri bildirim**

| Ayar | Açıklama |
|---|---|
| **Dokunsal geri bildirim** | Jest tanınınca trackpad'in hafif titreşimi (genel anahtar; her jestte ayrıca açılıp kapatılabilir). |
| **Ekranda jest göstergesi** | Jest tanınınca ekranın ortasında kısa süre görünen kutucuk (bkz. [jest göstergesi](#menu-cubugu)). |
| **Animasyonlar** | Açılış, cihaz ve geçiş animasyonları. Kapalıyken her şey anında değişir. macOS'ta "Hareketi azalt" açıksa animasyonlar zaten sadeleşir. |

**Sistem**

| Ayar | Açıklama |
|---|---|
| **Girişte başlat** | Mac açıldığında Gesto pencere açmadan menü çubuğunda başlar. |
| **Erişilebilirlik izni** | İznin durumu; verilmemişse **İzin ver**. |
| **Çakışmalar** | Bekleyen çakışma sayısı; [Çakışmalar](#cakismalar) ekranını açar. |
| **macOS trackpad jestleri** | [macOS jestleri](#macos-jestleri) ekranını açar. |
| **Uygulama turu** | **Yeniden başlat** ile turu baştan izlersin. |

---

<a id="menu-cubugu"></a>
## 14. Menü çubuğu ve jest göstergesi

<p align="center"><img src="gorseller/menu-cubugu.png" width="300" alt="Menü çubuğu"> &nbsp; <img src="gorseller/hud.png" width="240" alt="Jest göstergesi"></p>

**Menü çubuğu simgesi** (Gesto penceresi kapalıyken de çalışır):

- Üstte durum: *Etkin · bu hafta N jest*, varsa öndeki uygulamanın profili. Yanındaki anahtar bütün jestleri açıp kapatır.
- **1 saat duraklat** (sonra **Duraklatmayı bitir**). Duraklatılmışken simge soluklaşır.
- **Son jestler:** en son tanınan jestler ve ne zaman yapıldıkları.
- **Yeni jest kaydet…** · **Kütüphaneyi aç** · **Ayarlar…** (⌘,) · **Gesto'dan çık** (⌘Q).

**Jest göstergesi (HUD):** Bir jest tanınınca ekranın ortasında hareketin küçük animasyonu, eylemin adı ve hareket kısa süre görünür. Ayarlar › Geri bildirim'den kapatabilirsin.

---

<a id="dokunus-testi"></a>
## 15. Dokunuş testi

Gesto penceresindeyken **⌥⌘T** (ya da menüden **Geliştirici › Dokunuş testi**). Bir jest çalışmadığında nedenini bulmak için:

- **Parmak izleri:** seçili cihazda parmakların canlı görünür.
- **Son tanınan jest** ve **tanıma günlüğü:** yaptığın hareketin neye benzediği; macOS'un da kullandığı hareketler turuncu noktayla işaretlenir.
- **Sert basış tanılaması:** basınç olaylarının sayısı ve son aşama. Sert basış çalışmıyorsa sayının artıp artmadığına bak.
- **Çalışmayan eylem:** en son çalışmayan eylemin **nedeni** (ör. *"Safari penceresinin kapatma düğmesi yok"*). Bir sorun bildirirken bu satırın ekran görüntüsü çok işe yarar.

---

<a id="gizlilik"></a>
## 16. Gizlilik ve veriler

- Gesto **internete hiçbir şey göndermez**; uygulamada ağ bağlantısı kuran bir kod yok.
- Yazdıklarını okumaz, ekranını kaydetmez.
- Jestlerin, bölgelerin, profillerin, çalışma düzenlerin, kullanım sayıların ve macOS yedeğin yalnızca bu Mac'te durur: `~/Library/Application Support/Gesto`.
- Bir dosya bozulursa Gesto okuyabildiği kısmı kullanır ve bozuk dosyanın tarihli bir kopyasını aynı klasörde saklar; hiçbir şey sessizce silinmez.

---

<a id="guncelleme"></a>
## 17. Güncelleme ve kaldırma

**Yeni sürüm**

1. Menü çubuğu simgesi › **Gesto'dan çık**.
2. [Releases](https://github.com/kadiryalcin1/gesto/releases/latest) sayfasından yeni `.dmg`'yi indir; Gesto'yu Uygulamalar'a sürükle ve **Değiştir**'i seç.
3. İlk açılışta [README'deki](README.md#indir-ve-kur) **Yine de Aç** adımını yeniden yap.
4. Erişilebilirlik izni çalışmazsa: Sistem Ayarları › Gizlilik ve Güvenlik › Erişilebilirlik'te Gesto'yu seçip **−** ile sil, Gesto'yu açıp izni yeniden ver.

Jestlerin ve ayarların korunur. Gesto kendini otomatik güncellemez; yeni sürümler Releases sayfasında duyurulur. (Sayfanın sağ üstündeki **Watch › Custom › Releases** ile e-posta bildirimi alabilirsin.)

**Kaldırmak**

1. macOS jestlerini değiştirdiysen önce **Ayarlar › Sistem › macOS trackpad jestleri › Geri yükle…** de.
2. Gesto'dan çık ve Uygulamalar'dan Çöp Sepeti'ne at.
3. Verilerini de silmek için Finder'da **Git › Klasöre Git…** ile `~/Library/Application Support/Gesto` klasörünü sil.
4. İstersen Sistem Ayarları › Gizlilik ve Güvenlik › Erişilebilirlik'ten Gesto'yu **−** ile kaldır; "Girişte başlat"ı açtıysan Genel › Giriş Öğeleri'nden de kaldır.

---

<a id="kisayollar"></a>
## 18. Klavye kısayolları

| Kısayol | Nerede | Ne yapar |
|---|---|---|
| **⌘,** | Gesto | Ayarlar |
| **⌥⌘T** | Gesto | Dokunuş testi |
| **⌘Q** | Gesto / menü çubuğu | Gesto'dan çık |
| **Return** | Kaydet, eylem seçici, tur | Devam / Ata / İleri |
| **Esc** | Eylem seçici, tur | Vazgeç / Turu atla |
| **←** | Tur | Önceki adım |
