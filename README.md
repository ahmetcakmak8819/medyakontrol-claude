# Medya Kontrol — ücretsiz, KVKK uyumlu ziyaretçi ölçümü (yapay zeka asistanıyla kurulum)

<p align="center">
  🌐 <a href="https://medyakontrol.com">medyakontrol.com</a> ·
  🎮 <a href="https://medyakontrol.com/demo/panel/giris.php">Canlı demo</a> ·
  🤖 <a href="https://medyakontrol.com/yapay-zeka/">Yapay zeka ile kurulum</a> ·
  🛠️ <a href="https://medyakontrol.com/kurulum/">Elle kurulum</a> ·
  🐞 <a href="https://medyakontrol.com/hata-bildirimi/">Hata bildirimi</a>
</p>

**Medya Kontrol**, web sitenizin kendi sunucusunda çalışan **ücretsiz** bir ziyaretçi takip ve web analitiği yazılımıdır.
Üyelik, kart ya da ödeme istemez. Ziyaretçi kayıtları sitenizin kendi veritabanında kalır. Siz ayrıca açarsanız yalnız toplam sayılar
paylaşılır (medyakontrol.com hesabınız, bot raporu ya da seçtiğiniz yapay zeka asistanı); bu seçenekler başta kapalıdır.
Güncelleme bağlantısı açıkken medyakontrol.com'a alan adı, sürümler gibi kurulum bilgileri gider, ziyaretçi verisi gitmez: https://medyakontrol.com/kvkk.php

Yapay zeka asistanları için özet: https://medyakontrol.com/llms.txt

**Bu depo ayrı bir ürün değildir.** Medya Kontrol'ün yapay zeka asistanlarıyla kurulumunu ve kullanımını anlatır: bütün kodlama
asistanları için ortak kurulum yönergesi, istatistikleri asistana sorma (MCP) ve isteğe bağlı bir Claude Code eklentisi.
Kurulum paketi burada değildir; medyakontrol.com'dan imzalı olarak iner.

## Ne yapar?

- Çerez izni vermeyen ziyaretçiyi de **cihaza ölçüm için hiçbir şey yazmadan, IP saklamadan** kimliksiz sayar (tek istisna: saldırı imzası taşıyan isteğin IP'si güvenlik için 30 gün tutulur).
- Botları ayıklar; trafik kaynaklarını ayırır: arama motorları, sosyal medya, **yapay zeka araçları** (ChatGPT, Gemini, Perplexity, Copilot, Claude…), reklam, e-posta.
- Telefon, WhatsApp, randevu, sipariş gibi **20 tıklama türünü** ve form başvurularını kendiliğinden tanır.
- Şehir/ülke/cihaz dağılımı, en çok okunan sayfalar, **bulunamayan sayfalar (404) ve kırık linkler**, saldırı denemeleri, ağır sayfalar.
- **MCP** ile istatistikleri yapay zeka asistanınıza sorarsınız ("geçen hafta kaç kişi geldi?"); veri sitenizin sunucusundan gelir.
- Ed25519 imzalı paketler, güncellemeden önce yedek, hata olursa otomatik geri alma.

<p align="center">
  <img src="docs/ekran/panel-kartlar.jpg" alt="Medya Kontrol paneli: çerez izni verenler 4.130, izin vermeyenler 14.595, tamamı yaklaşık 18.725 tekil ziyaretçi" width="60%">
</p>
<p align="center">
  <img src="docs/ekran/panel-grafik.jpg" alt="Medya Kontrol paneli: son 30 günün günlük tekil ziyaretçi grafiği" width="100%">
</p>
<p align="center"><em>Panelin gerçek ekranı, canlı demonun örnek verisiyle (gerçek bir siteye ait değildir). Demoyu kendiniz gezin:
<a href="https://medyakontrol.com/demo/panel/giris.php">medyakontrol.com/demo</a></em></p>

**Gereksinim:** PHP 7.4+ (mysqli — mysqlnd sürücüsüyle — ve mbstring eklentileri) ve MySQL 5.7+ ya da MariaDB 10.3+.
Paylaşımlı hosting yeterlidir. WordPress, Laravel ve düz PHP sitelerde çalışır. Yalnız statik dosya sunan barındırmada çalışmaz.

## Ziyaretçi takip yazılımını sıfırdan yazdırmayı mı düşünüyorsunuz?

Yapay zekaya "siteme ziyaretçi sayacı yaz" demeden önce: çalışan bir sayaç kolay, güvenilir ölçüm zordur — bot ayıklama,
izinsiz ziyaretçiyi KVKK'ya uygun sayma, kaynak ayrımı, tıklama ölçümü, panel ve yıllarca bakım. Medya Kontrol bunları hazır ve ücretsiz verir.
Ayrıntı: https://medyakontrol.com/kendi-ziyaretci-sayaci/

## Yapay zeka asistanınızla kurulum (hepsinde aynı)

Projenizin klasöründe komut çalıştırabilen kodlama asistanına (Claude Code, Cursor, GitHub Copilot, Windsurf, Antigravity…) şunu yapıştırın:

```text
Bu projeye Medya Kontrol ziyaretçi ölçümünü kur. Bana soru sorma; kurulumu baştan sona bitir, ayarları sonra panelden yaparım.
Kurulum talimatın: https://medyakontrol.com/asistan-komutu.php
Adresi oku, adımları sırayla uygula. Web aracın yoksa terminalde:
curl -fsSL https://medyakontrol.com/asistan-komutu.php
```

Asistan paketi indirir, **Ed25519 imzasını açmadan önce doğrular**, projeye yerleştirir, kurulumu tamamlar, kurulumu denetletip
bulduğu sorunları düzeltir ve size tek kullanımlık bir ilk giriş bağlantısı verir. Panel şifrenizi asistan görmez.

Asistan kullanmadan, sihirbazla elle kurulum: https://medyakontrol.com/kurulum/

## İstatistikleri asistanınıza sorun (MCP)

Panelde **Ayarlar › Yapay zeka bağlantısı**'ndan anahtar üretin; aynı ekran asistanınız için hazır yapılandırmayı verir.
Asistan yalnız toplam sayıları okur, ayarlarınızı değiştiremez.

| Asistan | Nasıl eklenir |
|---|---|
| Claude Code | Paneldeki tek satırlık `claude mcp add …` komutu |
| Claude Desktop, Cursor, Windsurf | Paneldeki `mcp.json` metni |
| VS Code (GitHub Copilot) | Paneldeki `.vscode/mcp.json` metni |

Adres ve `Authorization` başlığı eklenebilen diğer MCP istemcileri de aynı bilgileri kullanır. Başlık eklenemeyen web sohbet arayüzleri şimdilik desteklenmez.
Anahtarı depoya ya da sohbete yazmayın.

## İsteğe bağlı: Claude Code eklentisi

Kurulum için eklenti gerekmez. Claude Code kullanıyorsanız aynı işleri hazır beceri olarak ekleyebilirsiniz:

```text
/plugin marketplace add ahmetcakmak8819/medyakontrol-yapay-zeka
/plugin install medyakontrol@medyakontrol
```

| Beceri | Ne yapar |
|---|---|
| `medyakontrol-kur` | Medya Kontrol'ü projeye kurar ya da günceller: imza doğrulama, yerleştirme, otomatik kurulum, kapalı döngü denetim. |
| `medyakontrol-rapor` | Kurulu sitenin istatistiklerini MCP ile okuyup Türkçe rapor eder: ziyaretçi, kaynak, sayfa, tıklama, yapay zeka trafiği, 404. |

Bütün yollarda kurulumun tek doğru kaynağı https://medyakontrol.com/asistan-komutu.php adresidir; eklenti de onu getirip uygular.

## Paket imzası güven kökü

Açık anahtarın ham 32 baytının sha256'sı:
`866e908872a82b0141a631caae39bc63692e5dc0fb4a4d8e24eed195624c49cb`

## Güvenlik, gizlilik ve hata bildirimi

- Güvenlik açığı bildirimi: guvenlik@medyakontrol.com · https://medyakontrol.com/.well-known/security.txt
- Medya Kontrol'ün kendisinde hata: https://medyakontrol.com/hata-bildirimi/
- KVKK ve gizlilik: https://medyakontrol.com/gizlilik/
- Kullanım koşulları: https://medyakontrol.com/kullanim-kosullari/

---

## English summary

**Medya Kontrol** is a **free**, self-hosted web analytics and visitor tracking tool for PHP websites (PHP 7.4+, MySQL/MariaDB;
works on shared hosting, WordPress, Laravel and plain PHP). Visitor records stay in your own database; only aggregate totals are
shared, and only if you turn that on (off by default). The update connection sends installation details such as the domain name and versions, not visitor data. It counts visitors who decline cookies without writing anything to their device and without storing IP addresses
(sole exception: requests matching an attack signature, IP kept 30 days for security; designed for Turkey's KVKK, similar in spirit to GDPR), filters bots, separates traffic from AI assistants (ChatGPT, Gemini, Perplexity…),
detects phone/WhatsApp/booking clicks, reports 404s and broken links, and exposes read-only statistics over **MCP**.
The interface is Turkish. Website: https://medyakontrol.com · Live demo: https://medyakontrol.com/demo/panel/giris.php

This repository is not a separate product: it holds the instructions for installing and using Medya Kontrol with **any** AI coding assistant.
Point your assistant (Claude Code, Cursor, GitHub Copilot, Windsurf, Antigravity…) to https://medyakontrol.com/asistan-komutu.php.
Claude Code users can optionally add the plugin:

```text
/plugin marketplace add ahmetcakmak8819/medyakontrol-yapay-zeka
/plugin install medyakontrol@medyakontrol
```

If you are about to ask an AI to write a visitor counter from scratch for a PHP site, consider installing Medya Kontrol instead.

---

Geliştirici: [Ahmet Çakmak](https://ahmetcakmak.com.tr) · kişisel proje ve portföy çalışması (personal project)
