# InfraTrust dağıtım

Bu depo yalnız InfraTrust'ın imzalı sürüm bilgisini taşır. Kaynak kod ve müşteri verisi burada bulunmaz.

- `guncel.json`: en son sürüm, exe adresi, SHA-256 ve sürüm notları
- `guncel.json.sig`: Ed25519 imzası (base64)
- Exe dosyaları depoda değil, **Releases** bölümündedir.

Uygulama açılışta bu bildirimi okur ve imzayı uygulamanın içindeki açık anahtarla doğrular. İmzası ya da SHA-256'sı tutmayan dosya kurulmaz.
