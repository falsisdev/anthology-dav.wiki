# 🎬 Anthology-DAV Evrensel Kullanım ve Kurulum Kılavuzu

> **Sunucu Adresi:** `https://anthology-dav.duckdns.org`  
> **Protokol:** WebDAV (HTTPS / Güvenli SSL)  
> **Mimari:** Sıfır Disk Alanı (Zero-Disk In-Memory VFS) & Anlık Çoklu Sağlayıcı Çözümleyici (Multi-Provider Stream Resolver)

---

## 📌 İçindekiler
1. [Anthology-DAV Nedir ve Nasıl Çalışır?](#1-anthology-dav-nedir-ve-nasıl-çalışır)
2. [Web Paneli & Hesap Yönetimi (İlk Adım)](#2-web-paneli--hesap-yönetimi-ilk-adım)
   - [Hesap Oluşturma & Giriş Yapma](#hesap-oluşturma--giriş-yapma)
   - [TMDB ile Film, Dizi ve Anime Arama](#tmdb-ile-film-dizi-ve-anime-arama)
   - [Kütüphaneye Ekleme ve Sağlayıcı Seçimi](#kütüphaneye-ekleme-ve-sağlayıcı-seçimi)
   - [Kütüphane Yönetimi & İçerik Silme](#kütüphane-yönetimi--içerik-silme)
3. [Evrensel Bağlantı Bilgileri Özeti](#3-evrensel-bağlantı-bilgileri-özeti)
4. [Uygulama Kurulum Rehberleri](#4-uygulama-kurulum-rehberleri)
   - [1. Infuse (Apple TV, macOS, iOS, iPadOS)](#1-infuse-apple-tv-macos-ios-ipados)
   - [2. SenPlayer (Apple TV, macOS, iOS)](#2-senplayer-apple-tv-macos-ios)
   - [3. VidHub (macOS, iOS, Android, Android TV)](#3-vidhub-macos-ios-android-android-tv)
   - [4. Kodi (Android TV, Windows, Linux, Fire TV)](#4-kodi-android-tv-windows-linux-fire-tv)
   - [5. Nova Video Player (Android TV, Google TV, Android)](#5-nova-video-player-android-tv-google-tv-android)
   - [6. VLC Media Player (Tüm Platformlar & M3U Playlist)](#6-vlc-media-player-tüm-platformlar--m3u-playlist)
   - [7. macOS Finder (Ağ Sürücüsü Olarak Bağlama)](#7-macos-finder-ağ-sürücüsü-olarak-bağlama)
   - [8. Windows Dosya Gezgini (Ağ Konumu Olarak Bağlama)](#8-windows-dosya-gezgini-ağ-konumu-olarak-bağlama)
5. [Sıkça Sorulan Sorular ve Kritik İpuçları](#5-sıkça-sorulan-sorular-ve-kritik-ipuçları)

---

## 1. Anthology-DAV Nedir ve Nasıl Çalışır?

**Anthology-DAV**, geleneksel bir medya sunucusundan (Plex, Emby, Jellyfin) farklı olarak **sıfır disk alanı** kullanan, doğrudan RAM üzerinde sanal bir dosya sistemi (Virtual File System - VFS) oluşturan yeni nesil bir WebDAV ve akış köprüsüdür.

- **Sıfır Disk Tüketimi (Zero-Disk Footprint):** Sunucuya eklediğiniz yüzlerce film veya sezonlarca dizi bilgisayarınızın veya sunucunun diskinde 1 kilobayt bile yer kaplamaz.
- **Dinamik `.strm` Yapısı:** Dosyalar, medya oynatıcınızın anında okuyabileceği hafif internet akış yönlendiricileridir (`.strm`).
- **34 Entegre VOD Sağlayıcısı:** Türkiye'nin ve dünyanın en popüler film, yabancı dizi, yerli dizi ve anime kaynaklarını arka planda eşzamanlı olarak tarar.
- **Doğrudan Akış Çözümleme (Range 206 Local Proxy):** Harici video kaynaklarındaki yönlendirmeleri (`302 Redirect`) aradan kaldırır; Apple TV, Android ve masaüstü oynatıcıların CORS veya oynatıcı engeline takılmadan akıcı bir şekilde 1080p/4K izlemesini sağlar.
- **Kusursuz TMDB Metadata:** Dosya ve klasör isimleri doğrudan The Movie Database (TMDB) standartlarına göre adlandırılır (`{Başlık} ({Yıl}) - S{Sezon}E{Bölüm}.strm`). Infuse, Kodi ve VidHub gibi oynatıcılar afişleri, oyuncuları, Türkçe açıklamaları ve fragmanları sıfır hata ile otomatik tanır.

---

## 2. Web Paneli & Hesap Yönetimi (İlk Adım)

Tüm sistemi kullanmaya başlamadan önce kendi kişisel kütüphanenizi oluşturacağınız web panelini ziyaret etmelisiniz.

### Hesap Oluşturma & Giriş Yapma
1. Tarayıcınızdan (Safari, Chrome, Brave, Edge vb.) **`https://anthology-dav.duckdns.org/`** adresine gidin.
2. Karşınıza **Anthology SwiftUI Glassmorphism** modern kontrol paneli çıkacaktır.
3. Sağ üst köşedeki **Kayıt Ol (Register)** butonuna tıklayın.
4. Kendinize ait bir **Kullanıcı Adı** ve **Şifre** belirleyip kaydınızı tamamlayın.
5. Oluşturduğunuz hesapla giriş yapın. Artık size özel, diğer kullanıcılardan tamamen izole bir kütüphane alanı oluşturulmuştur.

> ⚠️ **Önemli:** Burada belirlediğiniz **Kullanıcı Adı** ve **Şifre**, aşağıdaki tüm medya oynatıcılara (Infuse, VidHub, Kodi vb.) gireceğiniz **WebDAV Kimlik Bilgileri** olacaktır.

---

### TMDB ile Film, Dizi ve Anime Arama
- Panelde yer alan geniş arama kutusuna (`⌘K` kısayoluyla da açılabilir) izlemek istediğiniz yapımın adını yazın (Örn: *Inception*, *Breaking Bad*, *Solo Leveling*, *Gibi*).
- Sistem, TMDB veritabanı ile eşzamanlı çalışarak yapımın türünü (Film, Dizi veya Anime), çıkış yılını, Türkçe özetini, TMDB puanını ve resmi afişini listeler.

---

### Kütüphaneye Ekleme ve Sağlayıcı Seçimi
1. Arama sonucunda çıkan yapımın altındaki **"+ Kütüphaneme Ekle"** butonuna tıklayın.
2. **Sağlayıcı (Provider) Seçeneği:**
   - **Otomatik / En Hızlı (Varsayılan):** Sistem yayını başlatacağınız an en yüksek kaliteli ve en stabil kaynağı (1080p, Türkçe Dublaj veya Türkçe Altyazı) arka plandaki sağlayıcılar arasından otomatik seçer.
   - **Özel Sağlayıcı:** Dilerseniz filmin veya dizinin yanındaki açılır menüden belirli bir kaynağı (örneğin diziler için *DiziWatch*, *DiziBox*; animeler için *AnimeciX*, *Anizium*; filmler için *FilmModu*, *HDFilmCehennemi*) manuel olarak kilitleyebilirsiniz.

---

### Kütüphane Yönetimi & İçerik Silme
- Panelde üst sekmeden **"Kütüphanem"** sekmesine geçerek eklediğiniz tüm içerikleri görebilirsiniz.
- Bir içeriği kütüphanenizden kaldırmak için kartın üzerindeki **"Kaldır / Sil"** butonuna basmanız yeterlidir.
- Ayrıca kütüphanenize eklediğiniz içerikler WebDAV istemcilerinizde (Infuse, Finder vb.) anında güncellenir.

---

## 3. Evrensel Bağlantı Bilgileri Özeti

Tüm oynatıcılarda ve işletim sistemlerinde kullanacağınız evrensel bağlantı şablonu şöyledir:

| Parametre | Değer / Açıklama |
|---|---|
| **Protokol** | `WebDAV` (Güvenli / HTTPS) |
| **Sunucu Adresi (Server/Host)** | `anthology-dav.duckdns.org` |
| **Port** | `443` (HTTPS varsayılan portu) |
| **Uzak Yol (Path/Folder)** | `/dav/` |
| **Tam WebDAV URL'si** | `https://anthology-dav.duckdns.org/dav/` |
| **Kullanıcı Adı (Username)** | Web panelinde açtığınız hesap adı |
| **Şifre (Password)** | Web panelinde belirlediğiniz şifre |
| **M3U Playlist URL'si (VLC vb.)** | `https://anthology-dav.duckdns.org/playlist.m3u` |

### WebDAV Klasör Yapısı:
Oynatıcınız bağlandığında otomatik olarak şu 3 ana temiz kategoriyle karşılaşır:
- 📁 **`/dav/Filmler/`** ➔ Kütüphanenize eklediğiniz filmler
- 📁 **`/dav/Diziler/`** ➔ Kütüphanenize eklediğiniz yabancı ve yerli diziler (Sezon ve Bölüm ağacıyla)
- 📁 **`/dav/Animeler/`** ➔ Kütüphanenize eklediğiniz anime serileri

---

## 4. Uygulama Kurulum Rehberleri

---

### 1. Infuse (Apple TV, macOS, iOS, iPadOS)

Infuse, Apple ekosistemindeki en gelişmiş medya oynatıcısıdır. Otomatik afiş, altyazı ve iCloud senkronizasyon yetenekleriyle Anthology-DAV ile kusursuz bir deneyim sunar.

#### Adım Adım Kurulum:
1. Cihazınızda **Infuse** uygulamasını açın.
2. Sağ alt köşeden (veya macOS'ta üst menüden) **Ayarlar (Settings)** simgesine dokunun.
3. **Paylaşımlar (Shares)** sekmesine girin.
4. **Paylaşım Ekle (Add Media Server / Share)** butonuna basın.
5. Kullanılabilir Paylaşımlar listesinin en altındaki **"Diğerini Ekle... (Add via WebDAV...)"** seçeneğini seçin.
6. Alanları aşağıdaki gibi doldurun:
   - **Protokol:** `WebDAV (HTTPS)` *(HTTPS seçeneğinin açık olduğundan emin olun)*
   - **Ad / Etiket:** `Anthology`
   - **Adres (Address / Host):** `anthology-dav.duckdns.org`
   - **Kullanıcı Adı:** Web panelindeki kullanıcı adınız
   - **Parola:** Web panelindeki şifreniz
   - **Gelişmiş Ayarlar (Advanced):**
     - **Port:** `443`
     - **Yol (Path):** `/dav/`
7. Sağ üstteki **Kaydet (Save / Done)** butonuna basın.
8. Bağlantı başarılı olduktan sonra Infuse paylaşım içine girecektir. Burada görünen **Filmler**, **Diziler** ve **Animeler** klasörlerine sırasıyla uzun basarak (veya sağ tıklayarak) **"Sık Kullanılanlara Ekle (Add to Favorites)"** deyin.

> 💡 **Infuse İpucu:** Infuse, `.strm` dosyalarını saniyeler içinde tarar ve TMDB üzerinden orijinal 4K afişleri, oyuncu kadrosunu ve Türkçe özetleri ana sayfanıza sinematik bir şekilde yerleştirir. Ayrıca Infuse içerisinden bir filmi sildiğinizde, web panelindeki kütüphanenizden de otomatik olarak silinir.

---

### 2. SenPlayer (Apple TV, macOS, iOS)

SenPlayer, modern arayüzü ve güçlü donanım hızlandırma desteği ile popüler bir alternatiftir.

#### Adım Adım Kurulum:
1. **SenPlayer** uygulamasını açın.
2. **Ağ / Sunucular (Network / Servers)** sekmesine gidin.
3. Sağ üstteki **"+" (Ekle)** butonuna tıklayın ve listeden **WebDAV** protokolünü seçin.
4. Sunucu bilgilerini girin:
   - **Başlık (Name):** `Anthology Cloud`
   - **Sunucu (Host):** `anthology-dav.duckdns.org`
   - **HTTPS:** **Açık (Açık konuma getirin)**
   - **Port:** `443`
   - **Yol (Path):** `/dav/`
   - **Kullanıcı Adı (User):** Web panelindeki kullanıcı adınız
   - **Şifre (Password):** Web panelindeki şifreniz
5. **Bağlan / Kaydet** butonuna basın.
6. `/dav/` dizini altındaki klasörleri favorilerinize ekleyerek doğrudan izlemeye başlayabilirsiniz.

---

### 3. VidHub (macOS, iOS, Android, Android TV)

VidHub, hem Apple hem de Android ekosisteminde çalışan, Infuse benzeri gelişmiş bir medya kütüphane yöneticisidir.

#### Adım Adım Kurulum:
1. **VidHub** uygulamasını açın.
2. Ana menüden **Dosya Kaynakları (File Sources / Medya Ekle)** bölümüne gidin.
3. **Yeni Kaynak Ekle** butonuna basıp **WebDAV** seçeneğini seçin.
4. Gerekli parametreleri girin:
   - **Kaynak Adı:** `Anthology`
   - **Sunucu (Server):** `https://anthology-dav.duckdns.org/dav/` *(Bazı sürümlerde ayrık ister: Sunucu: `anthology-dav.duckdns.org`, Port: `443`, Yol: `/dav/`)*
   - **HTTPS / SSL:** **Aktif**
   - **Hesap Adı:** Web panelindeki kullanıcı adınız
   - **Parola:** Web panelindeki şifreniz
5. **Doğrula ve Kaydet** butonuna basın.
6. VidHub kütüphanenizi otomatik olarak indeksleyecek; filmleri film kategorisine, dizileri ise sezon ve bölümlere ayırarak Türkçe açıklamalarıyla sunacaktır.

---

### 4. Kodi (Android TV, Windows, Linux, Fire TV)

Kodi, ev sinema sistemlerinin ve Android TV Box cihazlarının en köklü medya merkezidir.

#### Adım Adım Kurulum:
1. **Kodi** uygulamasını başlatın.
2. Sol üstteki **Ayarlar (Dişli çark simgesi)** ➔ **Dosya Yöneticisi (File Manager)** yolunu izleyin.
3. **Kaynak Ekle (Add Source)** seçeneğine çift tıklayın.
4. Çıkan pencerede **`<Hiçbiri>`** yazan yere tıklayın ve protokolü belirleyin veya doğrudan WebDAV ekleme sihirbazını kullanın:
   - Alternatif olarak doğrudan **Ağ Konumu Ekle... (Add Network Location...)** seçeneğini seçin.
5. Ağ konumu detaylarını doldurun:
   - **Protokol:** `WebDAV sunucusu (HTTPS)`
   - **Sunucu Adresi:** `anthology-dav.duckdns.org`
   - **Uzak Yol:** `dav/` *(başında ve sonunda eğik çizgiye gerek kalmayabilir veya `dav/` yazabilirsiniz)*
   - **Port Numarası:** `443`
   - **Kullanıcı Adı:** Web panelindeki kullanıcı adınız
   - **Parola:** Web panelindeki şifreniz
6. **Tamam** butonuna basın. Kaynağa isim olarak `Anthology WebDAV` verin.
7. **Kütüphaneye Scraper Ekleme (Afiş ve Bilgiler için):**
   - Kodi ana menüsüne dönün ➔ **Videolar** ➔ **Dosyalar** bölümüne girin.
   - Eklediğiniz `Anthology WebDAV` üzerine gelin, kumandadan menü tuşuna veya klavyeden sağ tıklayarak **"İçerik Ayarla (Set Content)"** seçeneğini seçin.
   - `Filmler` klasörü için içeriği **Filmler (The Movie Database Python Scraper)**, `Diziler` klasörü için ise **Diziler (The TVDB / TMDB)** olarak ayarlayın.
   - Kodi arka planda tüm arşivi otomatik tarayacak ve sinema salonu arayüzünüze yerleştirecektir.

---

### 5. Nova Video Player (Android TV, Google TV, Android)

Nova Player, Android TV kullanıcıları için açık kaynaklı, hafif ve mükemmel bir oynatıcıdır.

#### Adım Adım Kurulum:
1. Android TV veya telefonunuzda **Nova Video Player** uygulamasını açın.
2. Ana ekranda sol menüden **Ağ Paylaşımları (Network)** sekmesine gelin.
3. **Ağ Paylaşımı Ekle (Add Network Shortcut / Add Server)** seçeneğine tıklayın.
4. Ağ protokolü olarak **WebDAV (HTTPS)** seçeneğini seçin.
5. Bilgileri girin:
   - **Sunucu (Server / IP):** `anthology-dav.duckdns.org`
   - **Bağlantı Noktası (Port):** `443`
   - **Yol (Path):** `/dav/`
   - **Güvenli Bağlantı (HTTPS):** **Açık (İşaretli)**
   - **Kullanıcı Adı:** Web panelindeki kullanıcı adınız
   - **Şifre:** Web panelindeki şifreniz
6. **Bağlan** deyin.
7. Nova Player kütüphaneyi tarayacak ve Android TV ana ekranına izleme önerileri ile afişleri ekleyecektir.

---

### 6. VLC Media Player (Tüm Platformlar & M3U Playlist)

VLC, WebDAV dizin tarayıcısı olmayan veya doğrudan tek tıkla oynatmak isteyen kullanıcılar için dinamik **M3U8 Playlist** desteği sunar.

#### Yöntem A: Canlı M3U8 Playlist Olarak Ekleme (En Pratik Yöntem)
Anthology-DAV, kütüphanenizdeki tüm yapımları otomatik olarak bölümlenmiş, logolu ve Türkçe başlıklı bir IPTV/M3U oynatma listesi olarak üretir.

1. **VLC** uygulamasını açın (Windows, Mac, iOS veya Android).
2. Üst menüden:
   - **macOS / Windows:** `Dosya (File)` ➔ `Ağ Akışı Aç (Open Network Stream...)` (Kısayol: `⌘N` veya `Ctrl+N`).
   - **iOS / Android:** `Daha Fazla (More)` ➔ `Yeni Akış (New Stream)`.
3. URL kısmına şu adresi girin:
   ```text
   https://anthology-dav.duckdns.org/playlist.m3u
   ```
   *(Eğer oynatıcınız kullanıcı adı şifre sorgusu sormuyorsa URL içine doğrudan kimliğinizi ekleyebilirsiniz:)*
   ```text
   https://KULLANICI_ADINIZ:SIFRENIZ@anthology-dav.duckdns.org/playlist.m3u
   ```
4. **Oynat (Open / Play)** butonuna basın.
5. Kütüphanenizdeki tüm film, dizi ve anime bölümleri VLC oynatma listesinde gruplanmış olarak listelenecektir.

#### Yöntem B: Web Panelinden Tek Tıkla VLC'de Oynatma
- Web paneline (`https://anthology-dav.duckdns.org/`) tarayıcınızdan girdiğinizde, kütüphanenizdeki herhangi bir bölümün veya filmin yanında yer alan **"▶ VLC'de Oynat"** butonuna basabilirsiniz.
- Sistem; macOS ve Windows için `vlc://`, iOS için `vlc-x-callback://`, Android için ise Android Intent protokolünü tetikleyerek yayını doğrudan cihazınızdaki yerel VLC uygulamasında başlatır.

---

### 7. macOS Finder (Ağ Sürücüsü Olarak Bağlama)

Anthology-DAV kütüphanenizi Mac'inize harici bir USB disk veya yerel bir klasör gibi bağlayabilirsiniz.

#### Adım Adım Kurulum:
1. Mac masaüstündeyken üst menü çubuğundan **Git (Go)** ➔ **Sunucuya Bağlan... (Connect to Server...)** seçeneğine tıklayın (Kısayol: `⌘K`).
2. **Sunucu Adresi (Server Address)** kutusuna şunu yazın:
   ```text
   https://anthology-dav.duckdns.org/dav/
   ```
3. Sağ alttaki **"+"** simgesine tıklayarak bu adresi favori sunucularınıza kaydedin.
4. **Bağlan (Connect)** butonuna basın.
5. Çıkan yetkilendirme penceresinde:
   - **Bağlanma Türü:** **Kayıtlı Kullanıcı (Registered User)**
   - **Ad:** Web panelindeki kullanıcı adınız
   - **Parola:** Web panelindeki şifreniz
   - *(İsteğe Bağlı)* "Bu parolayı Anahtar Zincirimde sakla" kutucuğunu işaretleyin.
6. **Bağlan** dediğiniz an Finder üzerinde `anthology-dav.duckdns.org` adında sanal bir sürücü açılacaktır.
7. Sürücü içindeki **Filmler**, **Diziler** ve **Animeler** klasörlerindeki herhangi bir `.strm` dosyasına çift tıklayarak varsayılan oynatıcınızda (IINA, VLC vb.) anında izleyebilirsiniz.

---

### 8. Windows Dosya Gezgini (Ağ Konumu Olarak Bağlama)

Windows 10 ve Windows 11 üzerinde hiçbir ek programa ihtiyaç duymadan kütüphaneyi "Bu Bilgisayar" içerisine bir ağ klasörü olarak ekleyebilirsiniz.

#### Adım Adım Kurulum:
1. Windows'ta **Dosya Gezgini (File Explorer)** uygulamasını açın (`Win + E`).
2. Sol menüden **Bu Bilgisayar (This PC)** seçeneğine sağ tıklayın ve **"Ağ Konumu Ekle (Add a network location)"** seçeneğini seçin.
3. Açılan sihirbazda **İleri** deyin ve **"Özel bir ağ konumu seçin"** seçeneğini işaretleyip tekrar **İleri** butonuna tıklayın.
4. **İnternet veya ağ adresi:** kutusuna tam WebDAV adresinizi yazın:
   ```text
   https://anthology-dav.duckdns.org/dav/
   ```
5. **İleri** butonuna bastığınızda Windows sizden kullanıcı adı ve şifre isteyecektir:
   - **Kullanıcı Adı:** Web panelindeki kullanıcı adınız
   - **Şifre:** Web panelindeki şifreniz
   - **"Kimlik bilgilerimi anımsa"** seçeneğini işaretleyin.
6. Ağ konumuna bir isim verin (Örn: `Anthology Kütüphanesi`).
7. **Son** butonuna tıklayın.
8. Artık "Bu Bilgisayar" altında yerel bir sabit disk gibi `Anthology Kütüphanesi` görünecektir. İçerisindeki `.strm` dosyalarını **PotPlayer**, **VLC** veya **MPC-HC** ile anında açabilirsiniz.

---

## 5. Sıkça Sorulan Sorular ve Kritik İpuçları

### S: `.strm` dosyaları nedir, bilgisayarıma veya telefonuma iner mi?
**C:** Hayır, `.strm` dosyaları yalnızca birkaç bayt boyutunda metin tabanlı akış yönlendiricileridir. Tıkladığınızda video diskinize indirilmez; doğrudan RAM üzerinden akıcı bir şekilde stream edilir. Bu sayede cihazınızda depolama alanı dolmaz.

### S: Oynatıcıda "401 Unauthorized" (Yetkisiz Erişim) hatası alıyorum, neden?
**C:** WebDAV adresinizin sonuna `/dav/` yazdığınızdan emin olun (`https://anthology-dav.duckdns.org/dav/`). Kullanıcı adı ve şifrenizin web panelinde (`https://anthology-dav.duckdns.org/`) oluşturduğunuz hesap bilgileriyle birebir aynı olduğunu kontrol edin.

### S: Neden 302 yönlendirmesi yerine yerel proxy (Range 206) kullanılıyor?
**C:** Birçok harici video kaynağı (kaynak CDN'leri) üçüncü taraf oynatıcıların (özellikle Apple TV Infuse veya mobil cihazlar) doğrudan bağlanmasını engellemekte ya da SSL sertifika hataları üretmektedir. Anthology-DAV, tüm video veri bloklarını kendi üzerinden yerel bir tünel gibi aktararak bu engelleri tamamen aşar.

### S: WebDAV üzerinden bir klasörü veya filmi silersem ne olur?
**C:** Anthology-DAV yerel WebDAV `DELETE` komutunu destekler. Örneğin Apple TV'de Infuse içerisindeyken izleyip bitirdiğiniz bir filmi "Sil" derseniz, sistem bunu algılar ve o içeriği web panelindeki `library.json` veritabanınızdan da kalıcı olarak kaldırır.

### S: Türkçe altyazı veya dublaj nasıl seçilir?
**C:** Kütüphaneye eklerken sağlayıcıyı "Otomatik" bıraktıysanız sistem öncelikli olarak Türkçe Dublaj ve Türkçe Altyazı seçeneklerini tarar. Oynatıcınızın (Infuse, Kodi, Nova) ses ve altyazı menüsünden dilediğiniz dili anında seçebilirsiniz.