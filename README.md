# NATube

**Reklamsız YouTube izleme uygulaması** — Android ve iPhone için.

Bu depo NATube'un sürümlerini ve otomatik güncelleme kanalını barındırır. Android'deki uygulama yeni
sürümleri buradan kendisi bulur (Ayarlar → Güncelleme).

- **Android:** [Sürümler](../../releases/latest) sayfasındaki `NATube-x.y.z.apk` dosyasını indirip açın.
- **iPhone:** [1.7.0 sürüm sayfasındaki](../../releases/tag/v1.7.0) `NATube-1.7.0.ipa` dosyası (iPhone sürümü henüz 2.0'a güncellenmedi). Kurulum aşağıda anlatılıyor.

## Özellikler (Android 2.0)

- **YouTube düzeni:** ana sayfa, Shorts, Abonelikler, Sen; koyu / açık / siyah tema.
- **İki mod:** hesapsız (her şey telefonda, hiçbir hesaba yazılmaz) ve hesaplı (YouTube hesabınla: kendi önerilerin, aboneliklerin, geçmişin, listelerin).
- **Reklamsız izleme:** arka planda ve kilit ekranında çalma (önceki/sonraki düğmeleriyle), resim içinde resim, uyku zamanlayıcısı.
- **Türkçe izleme sayfası:** açıklama, yorumlar ve yanıtlar, bölümler, beğenmeme sayısı (Return YouTube Dislike), SponsorBlock.
- **Oynatıcı:** uyarlanan otomatik kalite, iki kez dokunup sarma, basılı tutunca 2x, ilerleme çubuğunda önizleme kareleri, altyazı ve seslendirme dili.
- **Shorts:** YouTube'un kendi Shorts akışı; kaydırınca bekleme yok.
- **Abonelikler:** yüzlerce abonelikte bile anında akış, gönderiler, çipler, zil ile yeni video bildirimi.
- **İndirme:** video ya da yalnızca ses, kalite + boyut, bölüm kırpma, sponsorları çıkarma, kapak gömme, altyazı.
- **Taşıma:** NewPipe / Google Takeout aboneliklerini içe aktarma, tüm verileri yedekleme.

---

## iPhone'a kurulum (TrollStore ile)

NATube App Store'da yok. En kolay ve **kalıcı** yol **TrollStore**'dur: bir kez kurulur, uygulamalar
7 günde bir yenilenmez, Apple kimliği gerekmez.

TrollStore şu iOS sürümlerinde çalışır: **iOS 14.0 – 16.6.1** ve **iOS 17.0**. (iOS 16.7 ve üstü,
17.0.1 ve üstü desteklenmez; o sürümlerde aşağıdaki "AltStore / SideStore / Sideloadly" yöntemini kullanın.)

> Örnek: **iPhone SE (2020) – iOS 16.1.2** TrollStore ile kurulabilir. NATube iOS 16.0 ve üstünde çalışır.

### 1. TrollStore'u kur (bir kez)

iPhone SE 2020 (A13 işlemci, arm64e) ve iOS 15.0 – 16.6.1 için en kolay yöntem **TrollInstallerX**:

1. Bilgisayara **Sideloadly**'yi kur: <https://sideloadly.io>
2. **TrollInstallerX** dosyasını indir: <https://github.com/alfiecg24/TrollInstallerX/releases> (en son `TrollInstallerX.ipa`)
3. iPhone'u kabloyla bilgisayara bağla, Sideloadly'yi aç, `TrollInstallerX.ipa` dosyasını sürükle, kendi Apple
   kimliğini yaz ve **Start**'a bas.
4. iPhone'da **Ayarlar → Genel → VPN ve Cihaz Yönetimi** → kendi Apple kimliğin → **Güven**.
   (iOS 16'da ilk kez yapıyorsan **Ayarlar → Gizlilik ve Güvenlik → Geliştirici Modu**'nu açman ve telefonu
   yeniden başlatman istenebilir.)
5. **TrollInstallerX**'i aç ve **Install TrollStore**'a dokun. Kalıcılık (persistence) için bir sistem uygulaması
   seçmeni isterse **İpuçları (Tips)** uygulamasını seç.
6. Bitince ana ekranda **TrollStore** simgesi çıkar. Açılmazsa İpuçları uygulamasını açıp **Install TrollStore**'a dokun.

Ayrıntılı ve resimli resmî rehber: <https://ios.cfw.guide/installing-trollstore/>
(Bazı arm64e cihazlarda bilgisayarsız yöntem de vardır: Safari'den **TrollHelperOTA** — rehberde anlatılıyor.)

### 2. NATube'u kur

1. iPhone'da Safari ile [1.7.0 sürüm sayfasını](../../releases/tag/v1.7.0) aç ve **`NATube-1.7.0.ipa`** dosyasına dokunarak indir.
2. İndirme bitince **Paylaş** düğmesine dokun → **TrollStore**'u seç → **Install**.
   (Ya da **Dosyalar → İndirilenler**'de `.ipa` dosyasına uzun bas → **Paylaş → TrollStore**.)
3. Ana ekranda **NATube** çıkar. Güncellemek için yeni `.ipa`'yı aynı şekilde TrollStore'a ver; veriler korunur.

### Başka yol: AltStore / SideStore / Sideloadly

TrollStore'u kuramıyorsan `.ipa`'yı **Sideloadly**, **AltStore** (<https://altstore.io>) ya da **SideStore** ile
kendi Apple kimliğinle kurabilirsin. Ücretsiz Apple kimliğinde uygulama **7 günde bir yenilenmelidir**.

### Sorun giderme

- **"Unable to install" / "ldid" hatası:** TrollStore'u **Ayarlar → Update TrollStore** ile güncelle ve tekrar dene.
- **Uygulama açılmıyor:** iOS sürümünün 16.0 veya üstü olduğundan emin ol (**Ayarlar → Genel → Hakkında**).
- **Arka planda çalma:** NATube Ayarlar → Oynatma → "Arka planda çal" açık olmalı.
