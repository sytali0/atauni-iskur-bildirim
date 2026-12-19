<a id="top"></a>

# Atatürk University İŞKUR Announcement Tracker & Notification Bot

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/Automation-GitHub%20Actions-2088FF?logo=githubactions&logoColor=white)
![Notifications](https://img.shields.io/badge/Alerts-WhatsApp%20%7C%20Telegram-25D366?logo=whatsapp&logoColor=white)

> 🇬🇧 **English** | [🇹🇷 Türkçe](#-türkçe)

A serverless 24/7 monitoring bot powered by **GitHub Actions** that tracks **Atatürk University İŞKUR Youth Program** lottery results and official announcements—even when your computer is off—and delivers instant notifications via **WhatsApp** or **Telegram**.

## What It Monitors

1. **Atatürk University Official Announcement & News APIs (`atauni.edu.tr`):** Directly checks the homepage, All Announcements, SKS Department, and Student Affairs endpoints. Automatically detects attached **PDF / Excel result lists** and includes them in the alert.
2. **Google News RSS Feed:** Captures verified press announcements while filtering out clickbait headlines (*"has it been announced?"*, *"when?"*).
3. **Deduplication State (`seen_items.json`):** Guarantees each announcement triggers only **one** notification.

## Quick Setup (3 Minutes)

### Step 1 — Choose a Notification Channel

- **Option A — Green-API (WhatsApp, Free Developer Plan):**
  1. Register at [console.green-api.com](https://console.green-api.com/) and create a free **Developer** instance.
  2. Scan the QR code from WhatsApp (*Linked Devices → Link a Device*).
  3. Add GitHub Repository Secrets: `WHATSAPP_PHONE`, `GREENAPI_INSTANCE_ID`, `GREENAPI_API_TOKEN`.
- **Option B — Telegram Bot (Fastest Setup):**
  1. Create a bot via **`@BotFather`** (`/newbot`) and copy the token (`TELEGRAM_BOT_TOKEN`).
  2. Start the bot, then retrieve your numeric ID from **`@userinfobot`** (`TELEGRAM_CHAT_ID`).
  3. Add both as GitHub Repository Secrets.
- **Option C — CallMeBot (Optional Legacy WhatsApp Gateway):**
  Add `WHATSAPP_PHONE` (with country code) and `CALLMEBOT_APIKEY`.

### Step 2 — Deploy via GitHub Actions

1. Fork or upload `notifier.py`, `seen_items.json`, and `.github/workflows/check_iskur.yml` to a GitHub repository.
2. Go to **Settings → Secrets and variables → Actions** and add the secrets from Step 1.

### Step 3 — Send a Test Alert

1. Open the **Actions** tab and select **"Atatürk Üniversitesi İŞKUR Kura Takip ve WhatsApp Bildirim"**.
2. Click **Run workflow**, set `test_mode` to **`true`**, and run.
3. Once verified, the workflow automatically polls every 10 minutes.

---

## 🇹🇷 Türkçe

[⬆️ Back to English / İngilizce'ye Dön](#top)

Bu sistem, **Atatürk Üniversitesi İŞKUR Gençlik Programı** kura sonuçları ve duyuruları yayınlandığı anda **bilgisayarınız kapalı olsa bile** 7/24 bulut üzerinde (**GitHub Actions**) kontrol ederek **WhatsApp** veya **Telegram** üzerinden anında bildirim gönderir.

### Neleri Takip Eder?
1. **Atatürk Üniversitesi Resmi Duyuru & Haber Sistemi (`atauni.edu.tr`):** Ana sayfa, Tüm Duyurular, SKS Daire Başkanlığı ve Öğrenci İşleri API'lerini doğrudan tarar. Duyuru içerisindeki **PDF / Excel (Asil & Yedek isim listesi)** dosyalarını otomatik algılar ve mesaja ekler.
2. **Google Haberler RSS Akışı:** Gerçek kura sonucu haberlerini yakalar; sahte/clickbait haberleri otomatik filtreler.
3. **Tekrarlı Mesaj Koruması (`seen_items.json`):** Aynı duyuru için yalnızca **1 kez** bildirim gönderir. *(2 Kasım 2026 tarihli protokol haberi `wp-29703` önceden kaydedilmiştir.)*

### 3 Dakikada Kurulum Rehberi

1. **Bildirim Kanalı Seçimi:**
   - **Seçenek A — Green-API (WhatsApp, Ücretsiz):** [console.green-api.com](https://console.green-api.com/) üzerinden ücretsiz *Developer* instance oluşturup QR kodu telefonunuzdan okutun. GitHub Secrets olarak `WHATSAPP_PHONE`, `GREENAPI_INSTANCE_ID` ve `GREENAPI_API_TOKEN` ekleyin.
   - **Seçenek B — Telegram Bot (En Hızlısı):** `@BotFather` ile bot oluşturup `TELEGRAM_BOT_TOKEN` alın, `@userinfobot` ile `TELEGRAM_CHAT_ID` öğrenin ve GitHub Secrets olarak ekleyin.
   - **Alternatif (CallMeBot):** `WHATSAPP_PHONE` ve `CALLMEBOT_APIKEY` secret'larını tanımlayın.
2. **GitHub Actions Kurulumu:** `notifier.py`, `seen_items.json` ve `.github/workflows/check_iskur.yml` dosyalarını deponuza yükleyin ve **Settings → Secrets and variables → Actions** altından anahtarlarınızı ekleyin.
3. **Test Mesajı:** **Actions** sekmesinde ilgili iş akışını seçip **Run workflow** → `test_mode: true` ile test edebilirsiniz. Sonrasında sistem her 10 dakikada bir otomatik kontrol yapar.
