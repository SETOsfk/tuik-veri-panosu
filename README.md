# TÜİK Veri Panosu

**Türkiye'nin resmî istatistikleri, güncel ve anlaşılır hâliyle tek bir yerde.**

🔗 **Canlı pano:** https://setosfk.github.io/analyses/tuik-gostergeler/

TÜİK verilerini her gün güncel hâliyle, anlamlı grafikler ve istatistik testleriyle izleyebilseydik nasıl olurdu? Ya da bir rapor için gereken veriyi birkaç dakikada toplayabilseydik?

Bugün bir haber, ödev ya da sunum için TÜİK verisi gerektiğinde iş uzun sürüyor. Önce doğru tabloyu buluyorsunuz, sonra Excel'i indirip temizliyorsunuz, en son grafiği kendiniz çiziyorsunuz. Bu pano o işi birkaç dakikaya indiriyor. Aradığınız göstergeyi yazıyorsunuz ve grafiği kısa yorumuyla birlikte karşınızda buluyorsunuz. İki göstergeyi karşılaştırıp aradaki ilişkiyi test ediyorsunuz ve sonucu düzenlenebilir bir rapor olarak indiriyorsunuz.

![Genel bakış](ekranlar/1_genel-bakis.jpg)

## Kimin işine yarar?

- **Gazeteciler ve içerik üreticileri** "Kira ne kadar arttı?" sorusunun cevabını grafiği, kaynağı ve akış koduyla birlikte birkaç saniyede buluyor.
- **Öğrenciler ve araştırmacılar** veriyi CSV ya da Excel olarak indiriyor ve iki göstergenin ilişkisini anlamlılık testiyle görüyor.
- **Analistler ve küçük işletmeler** enflasyonu, iş gücünü, konut satışlarını ve güven endekslerini tek ekranda izliyor, kendi panolarını kuruyor.
- **Merak eden herkes** grafikleri istatistik bilmeden okuyabiliyor, çünkü her grafiğin üstünde sade bir soru, altında tek cümlelik cevabı yazıyor.

## Ne sunuyor?

**12 konu, günde iki güncelleme.** Pano fiyatları, iş gücünü, nüfusu, milli geliri, enerjiyi, dış ticareti, çevreyi, eğitimi, ulaştırmayı, tarımı, turizmi ve ekonomik güveni kapsıyor. Veriler TÜİK'in resmî SDMX servisinden günde iki kez (10:15 ve 18:15) kendiliğinden çekilir. Her grafiğin altında kaynak ve akış kodu yazar; her grafik CSV, Excel ve PNG olarak indirilir.

**Gündelik dille arama.** "kira", "Almanya" ya da "otomobil" yazınca o kelimenin geçtiği grafikler, TÜFE maddeleri ve TÜİK veri setleri listelenir. "ev" yazana konut, "zam" yazana enflasyon verileri gelir. Bir veri setine tıklayınca açıklaması ve grafiği küçük bir pencerede açılır.

| Arama | Veri seti önizleme |
|---|---|
| ![Arama](ekranlar/2_arama.jpg) | ![Önizleme](ekranlar/3_veri-seti-onizleme.jpg) |

**Karşılaştır, test et, rapora dök.** İki gösterge seçince pano ilişkiyi ölçer (Pearson ve Spearman), anlamlılığını test eder ve sonucu sade Türkçeyle yorumlar. Ortak zaman eğiliminden doğan yanıltıcı ilişkiler, dönemden döneme farklarla ayrıca sınanır. Toplu taramada p değerleri Benjamini-Hochberg ile düzeltilir. Seçilen göstergelerden otomatik bir pano kurulur ve sonuç PDF, Word ya da HTML rapor olarak indirilir.

![Karşılaştır](ekranlar/4_karsilastir-test.jpg)

**Birlikte okununca ortaya çıkanlar.** Pano 126 analiz sunuyor. Bunların 11'i farklı veri setlerini yan yana koyan, elle yazılmış analizler. Geri kalanlar her güncellemede kendiliğinden yeniden hesaplanıyor: her göstergenin uzun vadeli eğilimi (Mann-Kendall testi), kadın-erkek gibi gruplar arasındaki farklar ve konular arası ilişkiler test ediliyor. Örneğin resmî işsizlik oranı %8,3 iken atıl iş gücü eklenince oran %31,6'ya çıkar (Ekim 2026). Ön görüler son dönemlerin eğiliminin bir adım uzatılmasıdır, resmî tahmin değildir.

| Analizler | Konu sayfası |
|---|---|
| ![Analizler](ekranlar/5_analizler.jpg) | ![Konu sayfası](ekranlar/6_konu-sayfasi.jpg) |

## Nasıl çalışıyor?

```
TÜİK SDMX servisi ──► tuik.py ──► JSON · CSV · Excel ──► tuik.js (d3) ──► pano
   (günde 2 kez,         │                                  │
    GitHub Actions)      └─► analizler.py + otomatik.py      └─► arama · karşılaştırma · rapor
```

| Dosya | Görevi |
|---|---|
| `tuik.py` | Veriyi TÜİK SDMX servisinden çeker; JSON, CSV, Excel dosyalarını ve konu sayfalarını üretir |
| `konular.py` | Konuları, grafikleri ve KPI kartlarını tanımlar |
| `analizler.py` | Veri setlerini birlikte okuyan 11 analizi hesaplar |
| `otomatik.py` | Her seriden eğilim, grup farkı ve ilişki analizlerini kendiliğinden üretir |
| `ceviri.py` | Panonun İngilizce sürümü için çevirileri uygular |
| `tuik.js` | d3 ile grafikleri çizer; arama, karşılaştırma, istatistik testleri ve rapor buradadır |
| `theme.css` | Görünüm (açık ve koyu tema) |
| `TASARIM.md` | Tasarım ilkeleri ve istatistik yöntemi |

Bu depo panonun kaynak kodunun bir kopyasıdır. Canlı pano ve günde iki kez çalışan güncelleme görevi [portfolyo deposunda](https://github.com/SETOsfk/SETOsfk.github.io/tree/main/analyses/tuik-gostergeler) çalışır.

Kaynak: TÜİK. Pano bağımsız bir çalışmadır ve TÜİK ile resmî bir bağı yoktur.

---

**English:** What if you could follow Türkiye's official statistics live, with clear charts and tested results, and turn them into a report in minutes? This open dashboard covers 12 TÜİK topics, refreshes twice a day from TÜİK's SDMX API via GitHub Actions, and lets you download every chart. You can search in plain words, compare two indicators with a significance test and a plain-language reading, build your own dashboard and export an editable report.

Hazırlayan: [Sertan Şafak](https://setosfk.github.io)
