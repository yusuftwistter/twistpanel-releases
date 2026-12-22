# Twistpanel

![Lisans: Kapalı Kaynak — Tüm Hakları Saklıdır](https://img.shields.io/badge/Lisans-Kapal%C4%B1%20Kaynak%20(T%C3%BCm%20Haklar%C4%B1%20Sakl%C4%B1d%C4%B1r)-red)
![Hedef Sistem: Debian 13 (trixie)](https://img.shields.io/badge/Sistem-Debian%2013%20(trixie)-blue)

Hafif, güvenlik öncelikli, Rust ile geliştirilmiş tek ikililik **hosting yönetim paneli**.

> **Kapalı Kaynak Bildirimi:** Bu depo yalnızca **Twistpanel**'in resmi derlenmiş sürümlerini ([Releases](https://github.com/yusuftwistter/twistpanel-releases/releases)), sürüm notlarını, dokümantasyonu ve hata bildirimlerini içerir. Kaynak kodu kapalıdır; tüm hakları saklıdır ([LICENSE](LICENSE)).

---

## Öne Çıkan Özellikler

- **Güvenlik öncelikli mimari:** Web arayüzü ayrıcalıksız çalışır; ayrıcalıklı sistem işlemleri yalnızca Unix soketi ve kısa ömürlü imzalı belirteçlerle konuşan ayrı bir ajan süreç tarafından yürütülür.
- **Kuantum sonrası (PQ) hibrit TLS:** TLS 1.3 ve `X25519MLKEM768` hibrit anahtar değişimi; yönetim yüzeyi yalnızca güvenli yönetim ağına (NetBird) bağlanır.
- **Zorunlu güçlü kimlik doğrulama:** Argon2id, zorunlu TOTP (2FA), tek kullanımlık yedek kodlar, Passkey (WebAuthn), yeniden doğrulama (step-up) ve SHA-256 hash zincirli değiştirilemez denetim kaydı.
- **Eksiksiz hosting yönetimi:** Hesaplar ve paket kotaları (Linux kullanıcısı, systemd dilimi, PHP-FPM, XFS kotası), nginx & ACME HTTPS, MariaDB veritabanı yönetimi, Posta (Stalwart + Webmail), DNS, SFTP (chroot), Cron, şifreli yedekleme, WAF/ClamAV güvenliği ve MCP entegrasyonu.
- **İki arayüz stili:** Sakin ve okunaklı **Gündelik** (açık/koyu) ve klavye odaklı **Komut merkezi** (açık/koyu).

---

## İndirme ve Doğrulama

Resmi derlenmiş Linux (`x86_64`, Debian 13) paketleri [Releases](https://github.com/yusuftwistter/twistpanel-releases/releases) sayfasında yayımlanır. Her sürümde arşiv dosyası ve `SHA256SUMS` birlikte sunulur:

```bash
# Örnek: v1.0.0 sürümünü indirip SHA-256 bütünlüğünü doğrulama
VER="v1.0.0"
curl -fLO "https://github.com/yusuftwistter/twistpanel-releases/releases/download/${VER}/twistpanel-${VER}-linux-x86_64.tar.gz"
curl -fLO "https://github.com/yusuftwistter/twistpanel-releases/releases/download/${VER}/SHA256SUMS"
sha256sum -c SHA256SUMS

# İkiliyi ve sertleştirilmiş systemd birimlerini çıkar
tar -xzf "twistpanel-${VER}-linux-x86_64.tar.gz"
./bin/twistpanel version
```

---

## Hata Bildirimi ve Güvenlik

- **Hata veya öneri:** [Issues](https://github.com/yusuftwistter/twistpanel-releases/issues) sekmesinden bildirebilirsiniz.
- **Güvenlik açıkları:** Lütfen herkese açık Issue açmadan önce [SECURITY.md](SECURITY.md) yönergesini izleyin.

## Lisans

Telif Hakkı (c) 2026 Twistpanel. **Tüm hakları saklıdır.** Bu yazılım açık kaynak değildir; ayrıntılar için [LICENSE](LICENSE) dosyasına bakın.
