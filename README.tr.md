# MatchFlow

İki Excel veya CSV dosyasını karşılaştırıp tutmayan kayıtları gösteren Windows masaüstü programı.

[English](README.md)

![Sonuç ekranı](images/4_results.png)

> Bu bir tanıtım deposudur. MatchFlow kapalı kaynaklıdır; kodu ve programı burada yayımlanmıyor. Ekran görüntüleri ve örnek raporlar programın gerçek çıktısıdır, veriler uydurmadır.

## Hangi derdi çözüyor?

ERP stok listesi ile depo sayımı, siparişler ile teslimatlar, CRM ile muhasebe: birbirini tutması gereken ama tutmayan iki dosya. Elle kontrol uzun sürer; sık kullanılan arama formülleri de mükerrer kayıtları, silinen baştaki sıfırları ve farklı yazılmış sayıları kaçırabilir.

## Ne yapıyor?

- Kayıtları bir veya birden fazla anahtar sütunla eşleştirir, sütun adları farklı olsa bile
- Metin, sayı ve tarihleri karşılaştırır; mutlak veya yüzdesel tolerans tanır
- Eşleşen, farklı, eksik, mükerrer ve geçersiz kayıtları ayırır
- Değerin nasıl okunduğunu önceden gösterir; yanlış ondalık ayırıcı erken fark edilir
- Sonuç güvenilir değilse uyarır, örneğin hiç hesaplanmamış formüllerde
- Türkçe veya İngilizce, grafikli Excel raporu hazırlar
- İnternetsiz çalışır, kaynak dosyaları değiştirmez

## Ekranlar

| Dosyalar | Eşleştirme |
|---|---|
| ![Dosyalar](images/1_files.png) | ![Eşleştirme](images/2_mapping.png) |
| **Kurallar** | **Sonuçlar** |
| ![Kurallar](images/3_rules.png) | ![Sonuçlar](images/4_results.png) |

## Excel raporu

![Microsoft Excel'den alınan özet sayfası](images/6_excel_report.png)

[Örnek Türkçe raporu](sample/matchflow_rapor_tr.xlsx) açabilir, kaynak dosyalara [sample](sample) klasöründen bakabilirsiniz.

## Denetimler

| Kontrol | Sonuç |
|---|---|
| Windows 11'de otomatik testler | 667 geçti, kapsam %95 |
| Raporların Microsoft Excel'de açılması | Onarım uyarısı yok; sayılar elle yazılmış beklentiyle aynı |
| Excel satır sınırı | 1.100.000 kayıt iki sayfaya bölündü, kayıp yok |
| Dosya başına 100.000 satır, 8 sütun | Karşılaştırma dizüstünde prizde yaklaşık 4, pilde 9 saniye |
| Formüle benzeyen metinler | Raporda yazı olarak kalıyor |

Büyük Excel dosyalarını okumak ve yazmak karşılaştırmadan uzun sürer: 100.000 satırda okuma dosya başına yaklaşık 10, rapor 19 saniye.

## Kullanılanlar

Python 3.12, pandas, NumPy, openpyxl, XlsxWriter, PySide6 (Qt), pytest, mypy, PyInstaller

## Nasıl geliştirildi?

Amacı, kapsamı ve kararları ben belirledim. Kod yapay zekâ desteğiyle (Claude) yazıldı; her aşama, sonrakine geçmeden ikinci bir yapay zekâ modeliyle (ChatGPT) gözden geçirildi.

## Durum

Sürüm adayı 1.0.0-rc.1. Program şu an satışta veya indirmeye açık değil. Excel karşılaştırma ve mutabakat hizmeti sunmak için kendim kullanıyorum.

**Kubilay Alıcı**, endüstri mühendisi · [GitHub profili](https://github.com/Kubilayalici)

© 2026 Kubilay Alıcı. Tüm hakları saklıdır.
