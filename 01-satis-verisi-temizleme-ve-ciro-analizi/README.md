# KNIME ile Satış Verisi Temizleme ve Ciro Analizi (ETL Projesi)

Bu proje, gerçek hayat senaryolarındaki gibi bozuk, eksik ve tutarsız kayıtlar içeren bir e-ticaret satış veri setinin **KNIME Analytics Platform** kullanılarak uçtan uca temizlenmesini, ürün kataloğu ile birleştirilmesini ve kategori bazlı net ciro raporuna dönüştürülmesini kapsar.

## KNIME İş Akışı (Workflow)

![KNIME Workflow](images/workflow_genel_gorunum.png)

## Proje Özeti: Öncesi ve Sonrası

| Kontrol Alanı | Ham Veri (Öncesi) | Temiz Veri (Sonrası) | Kullanılan KNIME Düğümleri |
| :--- | :--- | :--- | :--- |
| **Toplam Kayıt** | 250 satır (tekrarlayan siparişler, aykırı değerler) | 192 benzersiz ve geçerli satır | `Duplicate Row Filter`, `Row Filter` |
| **Fiyat & İndirim** | Metin (`TL`, `%`), negatif değerler, boş hücreler | Sayısal (`Float`), sıfır eksik, geçerli aralık | `String Manipulation`, `String to Number` |
| **Sipariş Tarihi** | 3 farklı metin formatı (`-`, `.`, `/`) | Standart `Date` (`yyyy-MM-dd`) | `String Manipulation`, `String to Date&Time` |
| **Kategorik Sütunlar** | Yazım/harf farkları (`kredi kartı`, `Bilinmiiyor`), boşlar | Standart kategoriler + `Bilinmiyor` | `Missing Value`, `Rule Engine`, `String Manipulation` |
| **Aykırı & Geçersizler** | `Adet = 999`, `Urun_Kodu = URN-999`, çift boşluklu isimler | Tamamen elendi / normalize edildi | `Statistics`, `Row Filter`, `String Manipulation` |

## Analiz Bulguları (Tamamlanan 89 Sipariş)

Ürün kataloğu (`urun_katalogu.csv`) ile birleştirme (`Joiner`) ve indirim sonrası net ciro hesaplaması (`Math Formula`) sonucunda toplam **607.475 TL** net ciro elde edilmiştir:

| Kategori | Sipariş Adedi | Toplam Net Ciro (TL) |
| :--- | :---: | :---: |
| **Elektronik** | 36 | 252.099,5 |
| **Mobilya** | 16 | 227.280,0 |
| **Ev Aletleri** | 17 | 79.902,0 |
| **Aksesuar** | 13 | 31.777,5 |
| **Aydınlatma** | 7 | 16.416,0 |
| **Toplam** | **89** | **607.475,0** |

* **Lider Kategori:** Elektronik, 36 sipariş ve 252.099,5 TL ile hem adet hem ciroda ilk sırada yer almaktadır.
* **En Yüksek Sepet Ortalaması:** Mobilya kategorisi, yalnızca 16 siparişle 227.280 TL ciroya ulaşarak sipariş başına ~14.205 TL ortalama tutar yakalamıştır.

## Klasör Yapısı

```text
├── data/
│   ├── raw/          # kirli_satis_verisi.csv, urun_katalogu.csv
│   └── processed/    # temiz_satis_verisi.csv, ciro_ozeti.csv
├── workflow/         # satis_veri_temizleme.knwf
├── images/           # workflow_genel_gorunum.png
└── README.md
