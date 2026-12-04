# Merih Filiz — GitHub Profile Pack

Hedef depo: `merihfiliz/merihfiliz` (profil deposu)

## 1. Dosyaları yükle

1. ZIP'i çıkar.
2. `README.md` dosyasını `merihfiliz/merihfiliz` deposunun köküne yükle.
3. ZIP içindeki `.github/workflows/` klasöründeki üç YAML dosyasını aynı klasör yapısını koruyarak yükle.
4. `main` dalına commit et.

## 2. GitHub Actions yazma iznini aç

Depoda **Settings → Actions → General → Workflow permissions** bölümüne gir.
**Read and write permissions** seçip kaydet.

## 3. 3D takvimi çalıştır

1. **Actions** sekmesine gir.
2. Soldan **Generate 3D Contribution Calendar** seç.
3. **Run workflow** düğmesine bas.
4. İşlem yeşil tik ile tamamlanınca depoda `profile-3d-contrib/` klasörünün oluştuğunu kontrol et.

README'deki görsel şu dosyayı kullanır:
`profile-3d-contrib/profile-night-rainbow.svg`

Eğer workflow kırmızı olursa Actions içindeki başarısız adımın hata metnini paylaş; ona göre düzeltelim.

## 4. GitHub Metrics dashboard'u çalıştır

Metrics için ayrı bir token gerekir:

1. GitHub **Settings → Developer settings → Personal access tokens** bölümünden bir token oluştur.
2. Token'a en azından profil bilgilerini ve hedef depoyu okuyabilecek izinleri ver. Fine-grained token kullanıyorsan `merihfiliz/merihfiliz` deposunu seç; repository contents için **Read and write** izni ver.
3. Depoda **Settings → Secrets and variables → Actions → New repository secret** yolunu aç.
4. Secret adını tam olarak `METRICS_TOKEN` yap ve oluşturduğun token'ı değer olarak gir.
5. **Actions → GitHub Metrics → Run workflow** ile çalıştır.
6. İşlem başarılı olunca deponun kökünde `github-metrics.svg` dosyası oluşmalı/güncellenmeli.

README bu dosyayı doğrudan çağırır. Token'ı README'ye veya herkese açık bir dosyaya yazma.

## 5. Katkı animasyonları (Snake + Pac-Man)

**Actions → Generate Contribution Arcade → Run workflow** ile çalıştır. Başarılı olunca `output` dalı oluşur ve animasyonlar görünür.

## Görünmeyen diğer kartlar

- GitHub Stats ve Top Languages: üçüncü taraf `github-readme-stats` servisini kullanır. Bu servis zaman zaman limit veya erişim sorunu yaşayabilir.
- Contribution Activity: üçüncü taraf `github-readme-activity-graph` servisini kullanır; GitHub Actions ayarı gerektirmez.
- Achievements bölümünü üçüncü taraf kupa görseline bağlı kalmaması için rozetli **Focus & Highlights** alanına çevirdim. Bunlar GitHub'ın resmi başarımları değil, profil ilgi alanlarını gösteren rozetlerdir.

## Bilmen gerekenler

- Bu paket GitHub deposunu otomatik değiştirmez; dosyaları senin yüklemen gerekir.
- Workflow'lar ilk çalıştırmada birkaç dakika sürebilir.
- Spotify ve WakaTime bu sürüme dahil değil.
