# TROÇKİ22

Statik site kaynakları. Ana giriş dosyası `index.html`; sayfalar, stiller ve görseller birlikte yayımlanır.

## Cloudflare Pages ayarları

- Git deposu: `trocki59-byte/Trocki22`
- Production branch: `main`
- Framework preset: `None`
- Build command: `python3 scripts/build-site.py`
- Build output directory: `dist`
- Root directory: boş

Hazırlama komutu yerel dosya bağlantılarını kontrol eder. Eksik bir görsel, stil veya betik varsa yayın durdurulur. Yalnızca site dosyaları `dist` içine kopyalanır.

Önce Pages önizleme adresi doğrulanır; ardından özel alan adı bağlanır. Bu depoyu hazırlamak tek başına Inetmar veya alan adı ayarlarını değiştirmez.

## Eksik dosyaların tamamlanması

`Trocki22 - Eksik dosyalari topluca al` iş akışı, mevcut sitedeki eksik `assets` dosyalarını almayı dener. Tüm dosyalar bulunursa depoya kaydeder. Bulunamayan dosyalar aktarım raporunda belirtilir.

## Troçki-Cafe proje sayfası

`projeler.html` kartı `trocki-cafe.html` kullanım/kurulum sayfasına açılır. PNG ve SVG karekodlar güncel uygulamanın GitHub Pages adresini içerir. `assets/downloads/trocki-cafe-web.zip`, 2 Aralık 2026 tarihli hazırlanmış web sürümünün anlık kopyasıdır; `SURUM.txt` dosyasında kaynak commit kayıtlıdır. Paket uygulama kurucusu değildir. İndirme sayfasında Supabase kurulumu ve normal tarayıcı kullanımının kurulum gerektirmediği açıklanır. İndirme dosyaları `assets` altında olduğundan mevcut site hazırlama betiğiyle birlikte yayınlanır.

Troçki-Cafe indirilebilir paketi PWA manifesti, servis çalışanı, çevrimdışı bağlantı ekranı ve kurulum ikonlarını da içerir. Güncel pakette kişisel kafenin varsayılan Supabase bağlantısı çıkarılmıştır; canlı uygulama aynı özel projeye bağlı kalır. Windows/Android kurulumu uygulamadaki Yükle düğmesiyle tarayıcı tarafından yapılır, ZIP bir EXE/APK yükleyicisi değildir.
