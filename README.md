# 🎮 AI Gaming News Scanner

<div align="center">

![n8n](https://img.shields.io/badge/n8n-Workflow%20Automation-orange?style=for-the-badge&logo=n8n)
![Claude](https://img.shields.io/badge/Claude%20Haiku%20%2B%20Sonnet-AI%20Powered-8A2BE2?style=for-the-badge&logo=anthropic)
![Telegram](https://img.shields.io/badge/Telegram-Notification-2CA5E0?style=for-the-badge&logo=telegram)
![RSS](https://img.shields.io/badge/7%20RSS%20Sources-Auto%20Monitoring-orange?style=for-the-badge&logo=rss)

**7 farklı oyun haber kaynağını her 2 saatte bir tarayıp, yalnızca viral potansiyelli haberleri Claude AI ile 30-45 saniyelik Reels senaryolarına dönüştüren ve Telegram'a ileten tam otomatik içerik üretim sistemi.**

</div>

---

## 🏗️ Sistem Mimarisi

```
┌─────────────────────────────────────────────────────────────────┐
│                     KAYNAK KATMANI (Her 2 Saatte Bir)          │
│                                                                 │
│  📰 PC Gamer    📰 Eurogamer    📰 Gematsu    📰 GamesIndustry  │
│  📰 IGN TR      📰 Merlin'in Kazanı           📰 Mobidictum     │
└──────────────────────────┬──────────────────────────────────────┘
                           │  (Max 10 haber / tetikleyici)
                           ▼
┌─────────────────────────────────────────────────────────────────┐
│              AŞAMA 1: CLAUDE HAIKU — VIRAL PUANLAMA            │
│                                                                 │
│  Haber başlığı + içeriğini analiz eder.                        │
│  1-10 arası VİRAL PUAN atar (JSON çıktısı).                    │
│                                                                 │
│  🔴 1-3 → Kurumsal/PR haberleri → OTOMATİK ELENİR             │
│  🟡 4-6 → Düşük ilgi → ELENİR                                 │
│  🟢 7-10 → Viral potansiyel → SONRAKİ AŞAMAYA GEÇ             │
└──────────────────────────┬──────────────────────────────────────┘
                           │  (Yalnızca Puan ≥ 8 geçer)
                           ▼
┌─────────────────────────────────────────────────────────────────┐
│           AŞAMA 2: CLAUDE SONNET — SENARYO ÜRETİMİ            │
│                                                                 │
│  Viral haberi alır, tam prodüksiyon senaryosu üretir:          │
│                                                                 │
│  🎬 HOOK          → İzleyiciyi ilk 3 saniyede tutacak kanca    │
│  🎙️ DIŞ SES       → Max 80 kelime, akıcı Türkçe anlatı        │
│  🖼️ B-ROLL        → Gameplay/görsel önerileri                  │
│  💬 CALL TO ACTION → Yorum/paylaşım tetikleyici kapanış        │
└──────────────────────────┬──────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────────┐
│                  AŞAMA 3: TELEGRAM BİLDİRİMİ                   │
│                                                                 │
│  ✅ Tam senaryo + kaynak linki ile mesaj gönderilir            │
│  ✅ Hata durumunda akış durur, atlanmaz                        │
└─────────────────────────────────────────────────────────────────┘
```

### Akıllı Maliyet Optimizasyonu
Bu sistem **iki kademeli AI** kullanarak maliyet ve kaliteyi dengeler:
- **Claude Haiku** (Hızlı & Ucuz): Yüzlerce haberi filtreler, %90'ını eleyip maliyeti minimize eder.
- **Claude Sonnet** (Güçlü & Kaliteli): Yalnızca geçen haberlere premium içerik üretir.

---

## 🚀 Kurulum

### Ön Gereksinimler

| Araç | Versiyon | Notlar |
|------|----------|--------|
| [n8n](https://n8n.io) | ≥ 1.0 | Self-hosted veya Cloud |
| Anthropic API Key | — | [platform.anthropic.com](https://console.anthropic.com/) |
| Telegram Bot Token | — | [@BotFather](https://t.me/BotFather) üzerinden oluştur |
| Telegram Chat ID | — | Hedef kanal veya grup |

### Adım Adım Kurulum

#### 1. n8n'e Credential Ekle

**Anthropic Credential:**
1. n8n'de `Settings → Credentials → New Credential` yolunu izle
2. **Anthropic** seç → API Key'ini gir → Kaydet
3. Oluşan Credential ID'yi not al

**Telegram Credential:**
1. `Settings → Credentials → New Credential`
2. **Telegram** seç → Bot Token'ını gir → Kaydet

#### 2. Workflow'u İçe Aktar

1. `workflow.json` dosyasını aç
2. Şu alanları **kendi değerlerinle** değiştir:

```json
// Telegram node'unda:
"chatId": "[YOUR_TELEGRAM_CHAT_ID]"

// Her iki Anthropic model node'unda:
"credentials": {
  "anthropicApi": {
    "id": "[YOUR_ANTHROPIC_CREDENTIAL_ID]"
  }
}

// Telegram node credentials kısmında:
"credentials": {
  "telegramApi": {
    "id": "[YOUR_TELEGRAM_CREDENTIAL_ID]"
  }
}
```

3. n8n'de `Workflows → Import from File` ile içe aktar
4. Credential'ları node'larda seç
5. Workflow'u **Aktif** et

#### 3. Telegram Chat ID Bulma

**Kanal/Grup için:**
```
@userinfobot'a mesaj at veya kanalını forward et
→ Chat ID "-100xxxxxxxxxx" formatında olur
```

**Kişisel mesaj için:**
```
@userinfobot'a /start yaz
→ ID numaranı verir
```

---

## 🔧 Yapılandırma Seçenekleri

### Eşik Ayarı (Viral Puan Filtresi)

`workflow.json`'daki `IF` node'unda `value2` değerini değiştirerek hassasiyeti ayarla:

```json
"value2": 8   // Yalnızca 8+ puan alanlar (varsayılan — çok seçici)
"value2": 7   // 7+ puan alanlar (daha fazla haber)
"value2": 6   // 6+ puan alanlar (daha geniş kapsam)
```

### Tarama Sıklığı (Cron)

Her RSS trigger'ındaki `cronExpression` değerini değiştir:

```
"0 */2 * * *"   → Her 2 saatte bir (varsayılan)
"0 */1 * * *"   → Her saatte bir
"0 8,20 * * *"  → Günde 2 kez (08:00 ve 20:00)
"0 9 * * *"     → Her gün saat 09:00'da
```

### Haber Kaynakları

RSS trigger node'larındaki `feedUrl` değerlerini değiştir veya yeni trigger ekle:

```
PC Gamer:        https://www.pcgamer.com/rss/
Eurogamer:       https://www.eurogamer.net/feed
Gematsu:         https://www.gematsu.com/feed
GamesIndustry:   https://www.gamesindustry.biz/feed/news
IGN TR:          https://tr.ign.com/feed.xml
Merlin'in Kazanı: https://www.merlininkazani.com/rss
Mobidictum:      https://mobidictum.com/tr/feed/
```

---

## 🤖 Teknoloji/AI Haberlerine Uyarlama

Bu sistemi **Teknoloji veya Yapay Zeka haberleri** için kullanmak için yalnızca 3 şey değiştir:

### 1. RSS Kaynaklarını Değiştir

```
# Teknoloji/AI için önerilen kaynaklar:
https://techcrunch.com/feed/
https://feeds.feedburner.com/oreilly/radar/atom
https://www.theverge.com/rss/index.xml
https://venturebeat.com/feed/
https://www.wired.com/feed/rss
https://bringist.com/feed/  (Türkçe)
https://webtekno.com/rss    (Türkçe)
```

### 2. Puanlama Prompt'unu Güncelle

`Gemini Flash` node'undaki prompt'ta şu satırları düzenle:

```
# ÇÖP kategorisine ekle:
- Rutin yazılım güncellemeleri, minor versiyon notları
- Şirket iş ortaklığı duyuruları

# VİRAL kategorisine güncelle:
- GPT-5, Gemini Ultra, Claude 4 gibi büyük model duyuruları
- Büyük teknoloji şirketlerinde kitlesel işten çıkarmalar
- Apple, Google, Microsoft ürün sızıntıları (leaks)
- AI'ın insan işini geçtiğine dair çarpıcı araştırmalar
- Büyük güvenlik açıkları veya veri ihlalleri
```

### 3. Senaryo Prompt'unu Güncelle

`Claude Sonnet` node'undaki prompt'ta hedef kitleyi değiştir:

```
# Oyun → Teknoloji için:
"Sen teknoloji dünyasını çok iyi bilen, 
meraklı ve analitik bir tech içerik üreticisisin."

# Hook stilini değiştir:
"🎬 HOOK: Teknoloji meraklılarını ilk 3 saniyede 
şaşırtacak istatistik veya soru:"
```

---

## 📊 İzleme ve Sorun Giderme

### Yaygın Sorunlar

| Sorun | Neden | Çözüm |
|-------|-------|-------|
| Hiç mesaj gelmiyor | Puan eşiği çok yüksek | `value2`'yi 7'ye düşür |
| Telegram hatası | Yanlış Chat ID | `-` işaretini unutma (gruplar negatif) |
| Anthropic hatası | API limit | `retryOnFail: true` zaten aktif |
| Çok fazla mesaj | Eşik çok düşük | `value2`'yi 9'a çıkar |

### Akış Sağlığını Kontrol Et

n8n'de `Executions` sekmesinden:
- ✅ Başarılı çalışmaları izle
- ❌ Hatalı çalışmalarda node detaylarına bak
- 📊 Her haber için Haiku'nun verdiği puanı `Gemini Flash` node output'undan oku

---

## 📁 Proje Yapısı

```
ai-gaming-news-scanner/
├── workflow.json          # n8n workflow (maskelenmiş — güvenli)
├── README.md              # Bu dosya
└── .gitignore             # Hassas dosyaları korur
```

> **⚠️ Not:** Orijinal `Oyun Haberleri - Akıllı Reels & Fallback Sistemi.json` dosyası `.gitignore` tarafından hariç tutulmuştur. Asla commit etme.

---

## 🤝 Katkı

Bu projeyi fork'layıp kendi nişinize uyarlamaktan çekinme. Pull request'ler açıktır.

---

## 📄 Lisans

MIT License — Ticari ve kişisel kullanım serbesttir.
