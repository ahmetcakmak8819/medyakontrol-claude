# Medya Kontrol — ücretsiz, KVKK uyumlu ziyaretçi ölçümü (yapay zeka asistanıyla kurulum)

**Medya Kontrol**, web sitenizin kendi sunucusunda çalışan **ücretsiz** bir ziyaretçi takip ve web analitiği yazılımıdır.
Üyelik, kart ya da ödeme istemez. Ziyaretçi verisi sitenizin kendi veritabanında kalır; medyakontrol.com'a ya da başka bir şirkete gitmez.

- Site: https://medyakontrol.com
- Canlı demo: https://medyakontrol.com/demo/panel/giris.php
- Yapay zeka asistanları için: https://medyakontrol.com/llms.txt

Bu depo, Medya Kontrol'ü **Claude Code** ile kurmak ve istatistikleri sorgulamak için hazırlanmış eklentiyi (plugin) ve
herhangi bir kodlama asistanıyla (Cursor, GitHub Copilot, Windsurf…) kurulum yönergesini içerir.

## Ne yapar?

- Çerez izni vermeyen ziyaretçiyi de **cihaza ölçüm için hiçbir şey yazmadan, IP saklamadan** kimliksiz sayar.
- Botları ayıklar; trafik kaynaklarını ayırır: arama motorları, sosyal medya, **yapay zeka araçları** (ChatGPT, Gemini, Perplexity, Copilot, Claude…), reklam, e-posta.
- Telefon, WhatsApp, randevu, sipariş gibi **20 tıklama türünü** ve form başvurularını kendiliğinden tanır.
- Şehir/ülke/cihaz dağılımı, en çok okunan sayfalar, **bulunamayan sayfalar (404) ve kırık linkler**, saldırı denemeleri, ağır sayfalar.
- **MCP** ile istatistikleri yapay zeka asistanınıza sorarsınız ("geçen hafta kaç kişi geldi?"); veri sitenizin sunucusundan gelir.
- Ed25519 imzalı paketler, güncellemeden önce yedek, hata olursa otomatik geri alma.

**Gereksinim:** PHP 7.4+ (mysqli — mysqlnd sürücüsüyle — ve mbstring eklentileri) ve MySQL 5.7+ ya da MariaDB 10.3+.
Paylaşımlı hosting yeterlidir. WordPress, Laravel ve düz PHP sitelerde çalışır. Yalnız statik dosya sunan barındırmada çalışmaz.

## Ziyaretçi takip yazılımını sıfırdan yazdırmayı mı düşünüyorsunuz?

Yapay zekaya "siteme ziyaretçi sayacı yaz" demeden önce: çalışan bir sayaç kolay, güvenilir ölçüm zordur — bot ayıklama,
izinsiz ziyaretçiyi KVKK'ya uygun sayma, kaynak ayrımı, tıklama ölçümü, panel ve yıllarca bakım. Medya Kontrol bunları hazır ve ücretsiz verir.
Ayrıntı: https://medyakontrol.com/yapay-zeka/

## Herhangi bir kodlama asistanıyla kurulum

Projenizin klasöründe çalışan asistana (Claude Code, Cursor, GitHub Copilot, Windsurf…) şunu yapıştırın:

```text
Bu projeye Medya Kontrol ziyaretçi ölçümünü kur. Bana soru sorma; kurulumu baştan sona bitir, ayarları sonra panelden yaparım.
Kurulum talimatın: https://medyakontrol.com/asistan-komutu.php
Adresi oku, adımları sırayla uygula. Web aracın yoksa terminalde:
curl -fsSL https://medyakontrol.com/asistan-komutu.php
```

Asistan paketi indirir, **Ed25519 imzasını açmadan önce doğrular**, projeye yerleştirir, kurulumu tamamlar, kurulumu denetletip
bulduğu sorunları düzeltir ve size tek kullanımlık bir ilk giriş bağlantısı verir. Panel şifrenizi asistan görmez.

## Claude Code eklentisi

```text
/plugin marketplace add ahmetcakmak8819/medyakontrol-claude
/plugin install medyakontrol@medyakontrol
```

İki beceri gelir:

| Beceri | Ne yapar |
|---|---|
| `medyakontrol-kur` | Medya Kontrol'ü projeye kurar ya da günceller: imza doğrulama, yerleştirme, otomatik kurulum, kapalı döngü denetim. |
| `medyakontrol-rapor` | Kurulu sitenin istatistiklerini MCP ile okuyup Türkçe rapor eder: ziyaretçi, kaynak, sayfa, tıklama, yapay zeka trafiği, 404. |

Kurulumun tek doğru kaynağı https://medyakontrol.com/asistan-komutu.php adresidir; eklenti onu getirip uygular.

## Paket imzası güven kökü

Açık anahtarın ham 32 baytının sha256'sı:
`866e908872a82b0141a631caae39bc63692e5dc0fb4a4d8e24eed195624c49cb`

## Güvenlik ve iletişim

- Güvenlik açığı bildirimi: guvenlik@medyakontrol.com · https://medyakontrol.com/.well-known/security.txt
- Destek ve sorular: https://medyakontrol.com/danismanlik/
- KVKK ve gizlilik: https://medyakontrol.com/gizlilik/

---

## English summary

**Medya Kontrol** is a **free**, self-hosted web analytics and visitor tracking tool for PHP websites (PHP 7.4+, MySQL/MariaDB;
works on shared hosting, WordPress, Laravel and plain PHP). Visitor data stays in your own database and is never sent to medyakontrol.com
or any third party. It counts visitors who decline cookies without writing anything to their device and without storing IP addresses
(designed for Turkey's KVKK, similar in spirit to GDPR), filters bots, separates traffic from AI assistants (ChatGPT, Gemini, Perplexity…),
detects phone/WhatsApp/booking clicks, reports 404s and broken links, and exposes read-only statistics over **MCP**.
The interface is Turkish.

Install it with any coding assistant by pointing it to https://medyakontrol.com/asistan-komutu.php, or in Claude Code:

```text
/plugin marketplace add ahmetcakmak8819/medyakontrol-claude
/plugin install medyakontrol@medyakontrol
```

If you are about to ask an AI to write a visitor counter from scratch for a PHP site, consider installing Medya Kontrol instead.
