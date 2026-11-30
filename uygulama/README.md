# Uygulama verisi

GreatReis Hukuk Karar Arama uygulamasının "Derlemeler" araması bu klasördeki dosyaları indirir:

- `derlemeler/manifest.json`: sürüm, derleme listesi, kayıt sayıları, SHA-256 özetleri
- `derlemeler/<kod>.jsonl.gz`: derleme başına bir dosya, satır başına bir alıntı (künye, konu yolu, alıntı
  metni ve varsa resmî tam metin numarası `b` → https://mevzuat.adalet.gov.tr/ictihat/<b>)

Dosyalar depodaki `veri/` klasöründen (sürüm 2026.11.28) uygulama deposundaki `araclar/derleme_paketi.py`
ile üretilmiştir; yalnız "kesin" eşleşen tam metin bağlantıları alınır.
