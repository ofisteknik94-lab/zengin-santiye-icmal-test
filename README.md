# Zengin İzolasyon – Şantiye İcmal Paneli

Bu klasör, `zengin-santiye-icmal-test` GitHub deposuna yüklenecek bağımsız test panelidir. Mevcut canlı şantiye raporu uygulamasına dokunmaz.

## GitHub'a yükleme
1. Bu ZIP'i bilgisayarınıza çıkarın.
2. GitHub'da `ofisteknik94-lab/zengin-santiye-icmal-test` deposunu açın.
3. **Add file → Upload files** seçin.
4. Bu klasörün içindeki `index.html` ve `README.md` dosyalarını yükleyin (klasörün kendisini değil).
5. **Commit changes** ile kaydedin.
6. Depoda **Settings → Pages** bölümüne girin. `Deploy from a branch` / `main` / `/ (root)` seçip kaydedin.

## Veri bağlantısı
Panel, Supabase `get_icmal_dashboard()` RPC fonksiyonunu çağırır. Supabase URL ve publishable key dosyada tanımlıdır. Secret key kullanılmaz.

Not: Panelin açılması, mevcut rapor uygulamasından verilerin otomatik aktarıldığı anlamına gelmez. Önce RPC'nin döndürdüğü veri yapısı doğrulanır; ardından rapor uygulamasının test kopyasına otomatik aktarım bağlantısı eklenir. Canlı uygulama değiştirilmez.
