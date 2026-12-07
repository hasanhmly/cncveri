# Sünger Kesim ve Plaka CNC Günlüğü (Cloudflare, düz dosya düzeni)

Bu sürümde klasör yok, tüm dosyalar ana dizinde. GitHub'a sürükle-bırak ile sorunsuz yüklenir.

1. Cloudflare'de D1 veritabanı oluştur (adı `kesim`), Database ID'yi kopyala.
2. `wrangler.jsonc` dosyasında `BURAYA-D1-KIMLIGINI-YAZ` yerine bu ID'yi yaz.
3. Bu klasörün içindeki **tüm dosyaları** GitHub deposuna yükle (`.assetsignore` dahil).
4. Worker adı `cncverin` olmalı (wrangler.jsonc'deki `name` ile aynı).
5. Worker'da Settings → Variables and secrets: `KULLANICILAR`, `TOKEN_SECRET` (Secret), istersen `SUNGER_KODU`, `PLAKA_KODU`.

Sünger ekranı `/sunger`, plaka ekranı `/plaka` adresindedir.
