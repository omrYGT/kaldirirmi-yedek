# kaldirirmi-yedek

`kaldirirmi` Supabase projesinin `public` şemasının haftalık yedeği. **Özel depo, herkese açma** (yedekler tüm verileri içerir).

- Zamanlama: her Pazar 03:37 TR (00:37 UTC), ayrıca elle: **Actions → Yedek → Run workflow**.
- Çıktı: `yedekler/YYYY-MM-DD.sql.gz` (`pg_dump --schema=public --no-owner --no-privileges`, PostgreSQL 17 istemcisi).
- `yedekler/ozet.json`: tablo başına satır sayıları (`fps_bildirimleri`, `istek_sinirlari`, `oyun_istekleri`, `tahmin_oylari`, `tetikler`).
- 12 haftadan (84 gün) eski `.sql.gz` dosyaları silinir. Silinen dosyalar git geçmişinde kalır, yani depo zamanla büyür. Veri küçük olduğu sürece sorun değil.

## İş ne zaman hata verir (GitHub e-posta atar)

- `SUPABASE_DB_URL` sırrı yoksa ya da bağlantı kurulamazsa.
- Döküm boş, yarım ya da beklenen tablolardan biri eksikse.
- Bir tablonun satır sayısı önceki haftaya göre belirgin azaldıysa: önceden >0 iken 0 olduysa ya da düşüş hem %20'yi hem 5 satırı aştıysa. `istek_sinirlari` (hız sınırı tablosu, doğal olarak boşalır) bu kontrole girmez. Eşikler `yedek.yml` içindeki `env:` bölümünde.

Hata durumunda o haftanın yedeği **commit edilmez**; önceki yedekler ve `ozet.json` aynen kalır. Düşüş bilinçliyse (ör. elle temizlik yaptıysan): **Run workflow → "Satır sayısı düşüşünü bilerek kabul et"** kutusunu işaretleyip çalıştır.

E-postaların gelmesi için: GitHub → Settings → Notifications → **Actions** bildirimleri açık olmalı ("Only notify for failed workflows" yeterli).

## Sır (SUPABASE_DB_URL)

Bağlantı adresi yalnızca GitHub sırrında durur, hiçbir dosyada yer almaz.

1. Supabase Dashboard → proje → **Connect** → **Session pooler** bağlantı dizesini kopyala:
   `postgresql://postgres.<proje-ref>:[ŞİFRE]@aws-…-eu-central-1.pooler.supabase.com:5432/postgres`
   - **Direct connection** (`db.<ref>.supabase.co`) yalnızca IPv6 destekler; GitHub runner'larından bağlanamaz.
   - **Transaction pooler** (port 6543) `pg_dump` için uygun değil. Session pooler (5432) kullan.
2. `[ŞİFRE]` yerine veritabanı şifresini yaz. Şifrede `@ : / ? # %` gibi karakterler varsa URL-kodla (ör. `@` → `%40`).
3. GitHub → bu depo → **Settings → Secrets and variables → Actions → New repository secret**
   - Name: `SUPABASE_DB_URL`
   - Secret: yukarıdaki dize

> **Supabase veritabanı şifresi değişirse** (Dashboard → Project Settings → Database → Reset database password) bu sırrı da aynı yerden **Update** ile güncelle. Güncellemezsen bir sonraki Pazar işi kimlik doğrulama hatasıyla düşer.

## Geri yükleme

Yedek yalnızca `public` şemasını içerir (tablolar, veriler, fonksiyonlar, tetikleyiciler). `auth`, `storage` gibi Supabase şemaları içinde yoktur. Sahiplik ve GRANT'ler dökümde yer almaz.

### Yerel Postgres'e / boş bir test veritabanına

PostgreSQL 17 istemcisi (`psql`) gerekir.

```bash
# 1) Yedeği seç
DOSYA=yedekler/2026-12-13.sql.gz

# 2) Boş bir test veritabanı oluştur
createdb -h localhost -U postgres kaldirirmi_test

# 3) Yükle
gunzip -c "$DOSYA" | sed '/^CREATE SCHEMA public;$/d' | psql -h localhost -U postgres -d kaldirirmi_test -v ON_ERROR_STOP=1

# 4) Kontrol: sayılar yedekler/ozet.json ile tutmalı
psql -h localhost -U postgres -d kaldirirmi_test -c "
  select 'fps_bildirimleri', count(*) from public.fps_bildirimleri union all
  select 'istek_sinirlari',  count(*) from public.istek_sinirlari  union all
  select 'oyun_istekleri',   count(*) from public.oyun_istekleri   union all
  select 'tahmin_oylari',    count(*) from public.tahmin_oylari    union all
  select 'tetikler',         count(*) from public.tetikler;"
```

Docker ile hızlı bir geçici Postgres 17:

```bash
docker run --rm -d --name pg-test -e POSTGRES_PASSWORD=test -p 5432:5432 postgres:17
gunzip -c "$DOSYA" | sed '/^CREATE SCHEMA public;$/d' | docker exec -i pg-test psql -U postgres -v ON_ERROR_STOP=1
```

`sed` satırı, döküm `CREATE SCHEMA public;` içeriyorsa onu atlar (boş veritabanında `public` zaten vardır). Windows PowerShell'de `gunzip`/`sed` yoksa Git Bash içinden çalıştır.

Bir fonksiyon Supabase'e özel bir şeye (ör. `auth.uid()`, `anon` rolü, bir eklenti) dayanıyorsa düz Postgres'te `ON_ERROR_STOP=1` o satırda durur. O durumda `-v ON_ERROR_STOP=1` olmadan yükle ve çıkan hataları gözden geçir: tablolar ve veriler yine de yüklenir.

### Supabase'e geri yükleme (felaket durumu)

Önce yukarıdaki gibi **test veritabanında doğrula**. Sonra hedef projede `public` şeması boşken (yeni proje ya da tablolar silinmiş) yükle:

```bash
gunzip -c "$DOSYA" | sed '/^CREATE SCHEMA public;$/d' | psql "<Session pooler bağlantı dizesi>" -v ON_ERROR_STOP=1
```

Tablolar zaten varsa `CREATE TABLE` hatası alırsın. Var olan bir canlı veritabanının üzerine yazma.
