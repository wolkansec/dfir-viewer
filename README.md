# DFIR Görüntüleyici

Adli bilişim ve olay müdahalesi (DFIR) çıktılarını — **Hayabusa, EvtxECmd, MFTECmd ($MFT / $J), IIS, Apache/Nginx ve diğer loglar** — tarayıcıda hızlıca okumak, filtrelemek ve rapora aktarmak için tek dosyalık, kurulum gerektirmeyen bir görüntüleyici.

> **A single-file, offline web viewer for DFIR outputs** (Hayabusa, EvtxECmd, MFTECmd, IIS / Apache / Nginx logs). Open `dfir-viewer.html` in a browser, drop your CSV/log files, filter, and export timelines to Word, PDF, CSV, JSON or TXT. Nothing is uploaded — all processing happens locally in the browser.

---

## Öne çıkanlar

- **Kurulum yok, bağımlılık yok:** Tek bir HTML dosyası. İnternet bağlantısı gerekmez; ağdan izole analiz makinelerinde çalışır.
- **Veri yerelde kalır:** Dosyalar yalnızca tarayıcıda işlenir, hiçbir sunucuya gönderilmez.
- **Büyük dosyalar:** 256 MB üstü dosyalar (ör. birkaç GB'lık EvtxECmd çıktısı) disk tabanlı modda açılır; veri belleğe alınmaz, filtreler birden fazla çekirdekte paralel taranır.
- **Göz yormayan arayüz:** Koyu / açık tema, ayarlanabilir yazı boyutu, sanal kaydırma ile yüz binlerce satırda akıcı gezinme.

## Desteklenen formatlar

| Kaynak | Açıklama |
|---|---|
| **Hayabusa** | `csv-timeline` çıktısı. Seviye renkleri ve çipleri, `Details` alanı satır satır |
| **EvtxECmd** | `TimeCreated`, `EventId`, `Channel`, `PayloadData1-6`, `Payload` (EventData JSON) |
| **MFTECmd `$MFT`** | `ParentPath`, `FileName`, 0x10/0x30 zaman damgaları; `SI<FN`, `uSecZeros` bayrakları vurgulanır |
| **MFTECmd `$J`** | `UpdateTimestamp`, `Name`, `UpdateReasons` … |
| **IIS (W3C)** | `u_ex*.log`; `#Fields` otomatik okunur, `date` + `time` → `datetime` |
| **Apache / Nginx** | access (combined, common, vhost_combined) ve error logları |
| **JSON satır logları** | Caddy, Traefik, nginx json vb.; epoch zaman damgaları okunur tarihe çevrilir |
| **Diğer** | Başlık satırlı her CSV/TSV; tanınmayan metin loglar satır satır |
| **`.gz` arşivleri** | Açmadan yüklenir (bellek modunda) |

Biçim, dosya uzantısından değil içeriğinden tanınır.

## Kullanım

1. `dfir-viewer.html` dosyasını indirin ve tarayıcıda açın (çift tıklamak yeterli).
2. Dosyaları sayfaya sürükleyin ya da **＋ Dosya Aç** / **📁 Klasör Aç** düğmelerini kullanın.
   - Birden fazla dosya ya da bir klasör verdiğinizde **tek sekmede birleştir**, **her alt klasör ayrı sekme** (ör. IIS `W3SVC1`, `W3SVC2`) ya da **her dosya ayrı sekme** seçenekleri sunulur. Birleşik sekmelerde `_source` sütunu kaydın hangi dosyadan geldiğini gösterir.
   - Örnek: `C:\inetpub\logs\LogFiles` klasörünü olduğu gibi verebilirsiniz.
3. Filtreleyin, satırlara tıklayıp detaya bakın, gerekirse **Dışa aktar** ile rapora çıkarın.

**Test edilen ortam:** Güncel Google Chrome. Modern Chromium tabanlı tarayıcılarda (Edge vb.) ve güncel Firefox'ta da çalışması beklenir; sayfa `CompressionStream` / `DecompressionStream` ve Web Worker kullanır.

## Filtreleme

### Sütun filtreleri (başlığın altındaki kutular)

| Yazım | Anlamı |
|---|---|
| `powershell` | içerir (büyük/küçük harf duyarsız) |
| `!svchost` | içermez |
| `=4624` | tam eşit |
| `=` / `!=` | boş olanlar / dolu olanlar |
| `=4624\|=4625\|=4672` | `\|` ile VEYA |
| `!=4634\|!=4647` | hiçbiri olmasın |
| `>1000` · `<=5` | sayısal karşılaştırma |
| `>=2024-03-01 10:00` | zaman / metin karşılaştırma (önek bazlı) |
| `*.ps1` · `C:\Users\*\AppData` | `*` joker |
| `re:\.(ps1\|bat)$` · `!re:^10\.` | regex — **yalnızca `re:` önekiyle** |

`/var/www/` gibi eğik çizgili ifadeler düz metin olarak aranır.

### Genel arama (mantıksal sorgu)

| Yazım | Anlamı |
|---|---|
| `xx.com !cmd.exe` | xx.com geçen **ve** hiçbir sütununda cmd.exe geçmeyen satırlar (boşluk = VE) |
| `xx.com AND NOT cmd.exe` | aynısı (VE / VEYA / DEĞİL de olur) |
| `(powershell OR cmd.exe) !svchost` | gruplama ve VEYA |
| `"Failed password" root` | tırnak = tam ifade |
| `c-ip:10.0.0.5 sc-status:>=500` | `sütun:değer` = yalnızca o sütunda |
| `cs-uri-stem:re:\.aspx$` | sütuna regex |
| `re:"union\s+select"` | boşluk içeren regex |

Ayrıca: zaman aralığı kutuları, sütun başlığındaki **▾** ile değer dağılımı (gürültüyü tek tıkla dışlama), Hayabusa seviye çipleri, web loglarında HTTP durum çipleri (2xx–5xx) ve **⚠ Saldırı kalıpları** menüsü (SQLi, LFI, webshell/RCE, Log4Shell, XSS, tarama araçları, hassas dosyalar, Exchange/OWA). Aktif filtreler araç çubuğunun altında listelenir ve **×** ile tek tek kaldırılır.

> Saldırı kalıpları sezgiseldir; ilk eleme içindir, yanlış pozitif ve negatif üretebilir.

## Detay paneli

- Satıra tıklayınca açılır; **▲/▼** ya da klavyede **↑/↓** ile kayıtlar arasında gezilir. ✕ / Esc ile kapatılır.
- Sol kenarından sürükleyerek genişletilip daraltılabilir.
- **Kod güzelleştirme:** JSON ve XML girintili ve renkli; Hayabusa `Details` alanları satır satır; komut satırlarında parametre, tırnaklı metin, URL, IP ve yollar vurgulanır.
- PowerShell `-EncodedCommand` ve `FromBase64String` değerleri otomatik çözülür; URL-encode değerler çözülmüş halleriyle de gösterilir.
- Her alandan tek tıkla filtre (`=` / `≠`), kopyalama ve araç kutusuna gönderme.

## 🧰 Araç kutusu

Sürüklenebilir bir pencerede temel decode / encode işlemleri:

- **Otomatik çöz:** Base64, gzip/deflate, UTF-16LE, hex, URL gibi katmanları sırayla açar
- Base64 (UTF-8 / UTF-16LE), URL, Hex, HTML entity, `\u` / `\x` kaçışları, karakter kodları, gzip/deflate, ROT13
- Hash: MD5, SHA-1, SHA-256
- Zaman dönüşümleri: Unix (s/ms/µs), Windows FILETIME, Chrome/WebKit, Mac; tarih → hepsi
- JSON / XML güzelleştirme, IOC defang / refang, benzersiz satırlar
- Çıktıyı girdiye taşıyarak zincirleme çözme; çıktıyı tabloda arama

## Dışa aktarma

| Format | İçerik |
|---|---|
| **Word (.docx)** | Rapor tablosu: A4 yatay, vaka bilgisi, uygulanan filtrelerin özeti, sayfa numarası |
| **PDF (.pdf)** | Aynı rapor; gömülü yazı tipiyle Türkçe karakterler doğru, metin aranabilir/kopyalanabilir |
| **CSV / JSON / TXT** | Filtrelenmiş satırların tamamı; TXT sekmeyle ayrılmıştır (Excel'e yapıştırılınca sütunlara bölünür) |

Ortak seçenekler:

- **Kaynak sütunu:** Kaydın geldiği artefaktı gösterir, ör. `evtx/Security`, `IIS/W3SVC1`, `$MFT`.
- **Sıralama:** Zamana göre, yeniden eskiye ya da eskiden yeniye.
- **Saniye kesirlerini atma:** Yuvarlama yapılmaz.
- **Alan seçimi:** Hayabusa `Details`, EvtxECmd `PayloadData` / `Payload` alanlarından yalnızca istenenleri (ör. Cmdline, Proc, User, ParentCmdline) ayrı sütunlar olarak aktarır.

Word ve PDF için satır sınırı vardır (en fazla 50.000).

## Bağımlılıklar

**Yok.** Çalışma zamanında hiçbir paket, kütüphane ya da sunucu gerekmez; bu yüzden `requirements.txt` bulunmaz. Sayfa harici script, stil dosyası veya yazı tipi yüklemez.

## Gizlilik

- Açılan dosyalar tarayıcı dışına çıkmaz.
- Tarayıcının yerel depolamasında (localStorage) yalnızca arayüz tercihleri tutulur: tema, yazı boyutu, panel genişliği, son dışa aktarma seçenekleri, vaka no / analist adı.
- Log içeriği saklanmaz.

## Bilinen sınırlamalar

- Disk modunda sıralama en fazla 3 milyon sonuç için yapılır; daha fazlası için önce filtreleyin.
- `.gz` dosyaları sıkıştırılmış olduğu için disk moduna giremez, belleğe açılır.
- Çok büyük CSV'ler bellek modunda (256 MB altı) tarayıcının bellek sınırına takılabilir.
- PDF'teki gömülü yazı tipi Latin, Türkçe ve yaygın noktalama karakterlerini kapsar; kapsam dışındaki karakterler `?` olarak görünür.

## Üçüncü taraf bileşenler

PDF dışa aktarımı için dosyaya **DejaVu Sans Mono** ve **DejaVu Sans Mono Bold** yazı tiplerinin alt kümeleri (Latin + Türkçe karakterler) gömülüdür. Yazı tipleri © Bitstream, Inc. (Bitstream Vera lisansı) ve © Tavmjong Bah (Arev glifleri) telifine tabidir; DejaVu değişiklikleri kamu malıdır. Lisans, yazı tiplerinin daha büyük bir yazılımın parçası olarak dağıtılmasına izin verir; tam metin: [`licenses/DejaVu-LICENSE.txt`](licenses/DejaVu-LICENSE.txt).

## Depo yapısı

```
dfir-viewer.html              Uygulamanın tamamı (HTML + CSS + JavaScript + gömülü yazı tipi)
README.md                     Bu dosya
licenses/DejaVu-LICENSE.txt   Gömülü yazı tiplerinin lisansı
```

## Lisans

<!-- Projeniz için bir lisans seçip LICENSE dosyası ekleyin (ör. MIT) ve bu bölümü güncelleyin. -->
Henüz belirlenmedi.
