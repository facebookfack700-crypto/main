# Voter Search BD — Main System

এই রিপোতে ভোটার সার্চ সিস্টেমের সবকিছু একসাথে আছে: ওয়েবসাইট, JSON API, Telegram bot আর টুলস।

## কী কী আছে

| ফাইল/ফোল্ডার | কাজ |
|---|---|
| `index.html` | পুরো ওয়েবসাইট (UI + লজিক) |
| `script_3_search-core.js` | সার্চ ইঞ্জিন (বাংলা/বাংলিশ ম্যাচিং, ইনডেক্স, ফাজি স্কোরিং) |
| `districts.js` | জেলা তালিকা (জেনারেটেড ফাইল) |
| `api/districts.json` | **মূল কনফিগ** — সব জেলা, ডেটা URL, বিভাগ |
| `tools/build-districts.js` | `api/districts.json` → `districts.js` বানায় |
| `bot/telegram-bot.js` | Telegram বট (কোনো npm প্যাকেজ লাগে না) |
| `bot/README.md` | বট চালানোর নিয়ম |
| `script_1_meta.js`, `script_2_sample.js` | শুরুর মেটা/নমুনা (index.html সরাসরি লোড করে; জেলার meta/sample আসে ডেটা রিপো থেকে) |
| `DATA_STATUS.md` | পুরো ডেটা সেটআপের ইতিহাস ও বিস্তারিত |
| `LICENSE` | লাইসেন্স |

## ডেটা কোথায়

মূল ভোটার ডেটা (৬৪ জেলা, ~১৫ GB) আলাদা ১৬টা রিপোতে:
`facebookfack700-crypto/Bangladesh-voter-database-1` … `-16`
(প্রতি রিপো ১ GB-এর নিচে; `api/districts.json`-এ প্রতিটার URL আছে)

## লাইভ

- সাইট: `https://facebookfack700-crypto.github.io/Bangladesh-votar-gov/`
- JSON API: `https://facebookfack700-crypto.github.io/Bangladesh-votar-gov/api/districts.json`

## কীভাবে ব্যবহার

### ১. লোকালে সাইট চালানো
```sh
cd main-repo
python3 -m http.server 8080
# ব্রাউজারে: http://localhost:8080
```
(ডেটা রিমোট URL থেকে আসে, তাই ইন্টারনেট লাগবে)

### ২. Telegram বট চালানো
1. Telegram-এ `@BotFather` → `/newbot` → টোকেন নিন
2. ```sh
   TELEGRAM_BOT_TOKEN=123456:ABC-DEF... node bot/telegram-bot.js
   ```
3. কমান্ড: `/districts`, `/s <জেলা> <নাম>`, `/v <জেলা> <নম্বর>`, `/y <জেলা> <সাল>`

### ৩. নতুন জেলা যোগ করা বা URL বদলানো
1. `api/districts.json` এডিট করুন
2. ```sh
   node tools/build-districts.js
   ```
3. `districts.js` নতুন করে তৈরি হবে → কমিট করে পুশ করুন

### ৪. অন্য কেউ ব্যবহার করতে চাইলে
পুরো ফোল্ডার কপি করে `api/districts.json`-এর URL গুলো নিজের ডেটা রিপোর দিকে বদলালেই নিজের সাইট দাঁড়িয়ে যাবে।

## নিয়ম
- পুরনো ডেটা কখনো মুছবেন না
- প্রতিটা ডেটা রিপো ১ GB-এর নিচে রাখুন; বড় হলে নতুন রিপো
- ময়মনসিংহ/সিলেটের মতো পুরনো এন্ট্রি ডুপ্লিকেট হলে সার্চে একই লোক দুইবার আসবে — নতুন পূর্ণ জেলা যোগ করলে পুরনো কভারড এন্ট্রি সরিয়ে দিন
- টোকেন কোথাও লিখে রাখবেন না (শুধু environment variable)
