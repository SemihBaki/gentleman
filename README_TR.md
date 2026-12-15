# GENTLEMAN – iPhone'a kurulabilir ilk sürüm

## Özellikler
- Kıyafet adı, kategori, renk, marka, mevsim, not ve fotoğraf ekleme
- Kıyafetleri IndexedDB üzerinde cihazda saklama
- Gardıroptaki kayıtlı parçalardan kategori/renk temelli kombin oluşturma
- Eksik kıyafet kategorilerini gösterme
- JSON yedek alma ve geri yükleme
- Service Worker ile çevrimdışı açılış ve sürüm güncelleme altyapısı

## iPhone'a yükleme
Bu proje App Store uygulaması değil, Safari üzerinden ana ekrana eklenen bir PWA'dır. Kurulum için HTTPS adresinde yayınlanmalıdır.

1. ZIP'i bilgisayarda aç.
2. Dosyaları bir GitHub deposuna yükle.
3. GitHub'da Settings > Pages bölümüne gir.
4. Deploy from a branch seç; `main` ve `/ (root)` seçip kaydet.
5. Yayınlanan `https://...github.io/...` adresini iPhone'da Safari ile aç.
6. Paylaş düğmesi > Ana Ekrana Ekle > Ekle.
7. Ana ekrandaki GENTLEMAN simgesinden aç.

## Veri saklama ve önemli sınırlar
- Kıyafet kayıtları ve fotoğrafları IndexedDB ile bu cihazın tarayıcı verisinde saklanır.
- Safari web sitesi verilerini silmek uygulama kayıtlarını silebilir. Ayarlar bölümünden düzenli JSON yedeği al.
- JSON yedeği kıyafet kayıtlarını taşır; fotoğraflar bu ilk sürümde JSON yedeğine dahil edilmez.
- Bu sürümde otomatik bulut senkronizasyonu yoktur. Başka iPhone/iPad ile ortak kullanım için kullanıcı hesabı ve güvenli bulut veritabanı (ör. Supabase/Firebase) eklenmelidir.
- Uygulama güncellemeleri yayınlanan dosyalar değiştirildiğinde ve servis çalışanı yeni sürümü aldığında gelir. Kullanıcı kıyafetleri uygulama sürümünden bağımsız olarak cihaz veritabanında tutulur.
- Kombin motoru ilk sürümde kategori ve renk önceliklerine göre basit kural tabanlıdır; görsel yapay zekâ analizi değildir.

## Geliştirme notu
Yeni sürüm yayınlarken `sw.js` içindeki CACHE adını değiştirin (ör. `gentleman-v1.0.1`). Böylece tarayıcı yeni dosyaları önbelleğe alır.
