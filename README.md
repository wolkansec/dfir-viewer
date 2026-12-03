# DFIR Görüntüleyici

Adli bilişim ve olay müdahalesi (DFIR) çıktılarını — **Hayabusa, EvtxECmd, MFTECmd ($MFT / $J), IIS, Apache/Nginx ve diğer loglar** — tarayıcıda hızlıca okumak, filtrelemek ve rapora aktarmak için tek dosyalık, kurulum gerektirmeyen bir görüntüleyicidir.

---

## Özellikler

- **Kurulum Yok, Bağımlılık Yok:** Tek bir HTML dosyası. İnternet bağlantısı gerekmez; ağdan izole analiz makinelerinde çalışır.
- **Veri Yerelde Kalır:** Dosyalar yalnızca tarayıcıda işlenir, hiçbir sunucuya gönderilmez.
- **Büyük Dosyalar:** 256 MB üstü dosyalar disk tabanlı modda açılır. Veri belleğe alınmaz, filtreler birden fazla çekirdekte paralel taranır.
- **Özelleştirilebilir Arayüz:** Koyu / açık tema, ayarlanabilir yazı boyutu...

## Kullanım

1. `dfir-viewer.html` dosyasını indirin ve tarayıcıda açın.
2. Dosyaları sayfaya sürükleyin ya da **＋ Dosya Aç** / **📁 Klasör Aç** düğmelerini kullanın.
   - Birden fazla dosya ya da bir klasör verdiğinizde **tek sekmede birleştir**, **her alt klasör ayrı sekme** ya da **her dosya ayrı sekme** seçenekleri sunulur. Birleşik sekmelerde `_source` sütunu kaydın hangi dosyadan geldiğini gösterir.
3. Filtreleyin, satırlara tıklayıp detaya bakın, gerekirse **Dışa aktar** ile rapora çıkarın.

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

- Saldırı kalıpları sezgiseldir; ilk eleme içindir, yanlış pozitif veya negatif üretebilir.


## Araç kutusu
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
| **Word (.docx)** | Rapor tablosu; A4 yatay, vaka bilgisi, uygulanan filtrelerin özeti, sayfa numarası |
| **PDF (.pdf)** | Word ile aynı rapor formatı uygulanır |
| **CSV / JSON / TXT** | Filtrelenmiş satırların tamamı |

Word ve PDF için satır sınırı vardır (en fazla 50.000).

## Bağımlılıklar

**Yok.** Çalışma zamanında hiçbir paket, kütüphane ya da sunucu gerekmez; bu yüzden `requirements.txt` bulunmaz. Sayfa harici script, stil dosyası veya yazı tipi yüklemez.

## Gizlilik

- Açılan dosyalar tarayıcı dışına çıkmaz.
- Tarayıcının yerel depolamasında (localStorage) yalnızca arayüz tercihleri tutulur: tema, yazı boyutu, panel genişliği, son dışa aktarma seçenekleri, vaka no / analist adı.
- Log içeriği saklanmaz.
