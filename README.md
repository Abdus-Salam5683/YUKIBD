# SHUVRO. বিউটি স্টোর — পুরো ওয়েবসাইট (স্টোরফ্রন্ট + অ্যাডমিন + ব্যাকএন্ড, এক ফোল্ডারে)

একটা Next.js প্রজেক্টেই সব কিছু: গ্রাহকের ওয়েবসাইট, অ্যাডমিন প্যানেল আর API। আলাদা ফ্রন্টএন্ড/ব্যাকএন্ড সার্ভার লাগে না।
একই কোড আগে **Vercel**-এ, পরে **VPS**-এ চলবে।

| অংশ | যা ব্যবহার হয়েছে |
|---|---|
| ফ্রেমওয়ার্ক | Next.js 16 (App Router) + React 19 + TypeScript |
| ডেটাবেস | PostgreSQL (Vercel-এ Neon, VPS-এ নিজের Postgres) + Drizzle ORM |
| ছবি | Vercel-এ Vercel Blob, VPS-এ `public/uploads` (নিজে থেকে webp করে ছোট করা হয়) |
| ফন্ট | Fraunces, Inter, Hind Siliguri, Anek Bangla (প্রজেক্টের ভেতরেই, বাইরে থেকে লোড হয় না) |
| টেস্ট | Vitest (দামের হিসাব, ১৫টা) + API/পেজ স্মোক টেস্ট (১২৫টা চেক) |

## কোথায় কী

| ঠিকানা | কী |
|---|---|
| `/` | হোম: হিরো, কনসার্ন, ফ্ল্যাশ ডিল (কাউন্টডাউন), বেস্ট সেলার, Watch & shop ভিডিও, স্কিন কুইজ, রুটিন বিল্ডার, অথেন্টিসিটি চেক, কম্বো, টপ ব্র্যান্ড, রিভিউ |
| `/shop` | ক্যাটাগরি/কনসার্ন/স্কিন টাইপ/ব্র্যান্ড/দাম/free-from ফিল্টার, সাজানো (Best match সহ), আরও দেখুন |
| `/product/…` | গ্যালারি, স্কিন ম্যাচ %, সাইজ/শেড, **কোয়ান্টিটি ব্রেক উইজেট** (১·২·৩টা, প্রতিটা আইটেমের আলাদা সাইজ/শেড, বোনাস আনলক), ফ্রি ডেলিভারি বার, রিভিউ (ছবি সহ), রুটিন সম্পূর্ণ করুন, মোবাইলে নিচে স্টিকি বাটন |
| `/cart`, `/checkout` | পরে কিনব, কুপন, পয়েন্ট, জেলা/এলাকা, ডেলিভারি দিন, COD/bKash/Nagad/Rocket/ব্যাংক + TrxID, চেকআউটে টিয়ার চিপস, নম্বর দিয়ে তথ্য পূরণ |
| `/order/SH1001?t=…` | ধন্যবাদ পেজ, স্ট্যাটাস ট্র্যাকার, ইনভয়েস প্রিন্ট, রেফারেল শেয়ার, অগ্রিম পেমেন্ট |
| `/track`, `/account` | অর্ডার ট্র্যাক; ফোন + SMS কোড দিয়ে সাইন-ইন (পাসওয়ার্ড নেই), পয়েন্ট, লেভেল, আবার কিনুন |
| `/skin-profile`, `/verify`, `/wishlist`, `/brands` | স্কিন কুইজ ও সকাল/রাতের রুটিন, সিল কোড যাচাই, উইশলিস্ট, ব্র্যান্ড |
| `/p/…`, `/l/…` | About/Policy পেজ, ফেসবুক বিজ্ঞাপনের ল্যান্ডিং পেজ |
| **`/admin`** | অ্যাডমিন প্যানেল (বাংলা) — নিচে দেখুন |

পুরো সাইট EN/বাংলা দুই ভাষায় (উপরের সুইচ), মোবাইলে ৩৯০px থেকে ডেস্কটপ পর্যন্ত টেস্ট করা।

**অ্যাডমিন প্যানেল:** ড্যাশবোর্ড ও সেটআপ চেকলিস্ট · অর্ডার (ট্যাব, ফিল্টার, একসাথে কনফার্ম/হোল্ড/বুক/বাতিল, মডারেটরকে দেওয়া) · অর্ডারের বিস্তারিত (প্রোডাক্ট এডিট, পেমেন্ট যাচাই, কল স্ট্যাটাস, টাইমলাইন নোট, কুরিয়ারে বুক, ইনভয়েস ও লেবেল প্রিন্ট) · ম্যানুয়াল অর্ডার · অসম্পূর্ণ চেকআউট · পেমেন্ট যাচাই · কুরিয়ার ও COD · প্রোডাক্ট (ভ্যারিয়েন্ট, ছবি আপলোড, স্টক ইতিহাস, সিল কোড) · ক্যাটাগরি/ব্র্যান্ড/কনসার্ন · রিভিউ · ভিডিও · অফার (লাইভ প্রিভিউ, ভার্সন, শিডিউল, জরুরি বন্ধ সুইচ) · রুটিন ও কম্বো · গিফট · কুপন · ল্যান্ডিং পেজ বিল্ডার · গ্রাহক (ডেলিভারি সাকসেস %, ব্লক, পয়েন্ট) · SMS/কল লগ · ১৮টা রিপোর্ট (CSV) · খরচ · সেটিংস · ডেলিভারি চার্জ, নিয়ম ও সিমুলেটর · পেজ · টিম ও রোল · অ্যাক্টিভিটি লগ।

## তিনটা নিয়ম যা পুরো কোডে মানা হয়েছে

1. **সব টাকা পয়সায় পূর্ণসংখ্যা।** ৳৮৯৯ থাকে `89900`। অ্যাডমিনে টাকায় লিখলেই হবে।
2. **দাম সবসময় সার্ভারে হিসাব হয়** (`src/lib/pricing.ts`)। ব্রাউজারে দাম বদলালেও অর্ডারে সার্ভারের দামই যাবে।
3. **অর্ডারে দাম আর নাম কপি হয়ে থাকে।** পরে দাম বা অফার বদলালেও পুরনো অর্ডার বদলায় না।

---

## Vercel-এ ডিপ্লয় (আপনি নিজে করবেন)

রিপো: `hamim067/yukibd` → Vercel প্রজেক্ট `yukibd`। Build Command আগে থেকেই `npm run vercel-build` সেট করা — এটা প্রতি ডিপ্লয়ে মাইগ্রেশন চালায়, খালি ডেটাবেসে ডেমো ডেটা বসায়, তারপর বিল্ড করে।

1. **ডেটাবেস:** Vercel প্রজেক্ট → **Storage → Create → Neon (Postgres)**, রিজিয়ন Singapore → Connect to project। Vercel নিজে `DATABASE_URL` ইত্যাদি বসিয়ে দেবে।
   (Environment Variables-এ পুরনো ফাঁকা `DATABASE_URL` থাকলে আগে সেটা মুছে দিন।)
2. **ছবির জায়গা:** **Storage → Create → Blob** → Connect। (`BLOB_READ_WRITE_TOKEN` নিজে থেকে আসবে। না দিলে অ্যাডমিনে ছবি আপলোড কাজ করবে না।)
3. **Environment Variables** (Production + Preview):
   | নাম | মান |
   |---|---|
   | `AUTH_SECRET` | ৩২+ অক্ষরের র‍্যান্ডম লেখা (`node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"`) |
   | `ADMIN_EMAIL`, `ADMIN_PASSWORD` | মালিকের লগইন (প্রথম ডিপ্লয়ে তৈরি হয়) |
   | `SEED_DEMO_USERS` | টেস্টে `true`, লাইভে `false` |
   | `CRON_SECRET` | যেকোনো লম্বা র‍্যান্ডম লেখা (কুরিয়ার স্ট্যাটাস ক্রন) |
   | `PUBLIC_SITE_URL` | নিজের ডোমেইন হলে, যেমন `https://yukibd.com` |
4. **Deploy** চাপুন। তারপর `/api/health` খুললে `{"ok":true}` দেখাবে, `/admin`-এ লগইন করুন।
5. অ্যাডমিন ড্যাশবোর্ডের **সেটআপ চেকলিস্ট** ধরে কাজ করুন: যোগাযোগের তথ্য ও লোগো, পেমেন্ট নম্বর, ডেলিভারি চার্জ, পেজগুলোর `[YOUR …]` জায়গা, আসল প্রোডাক্ট ও ছবি।

## লোকাল কম্পিউটারে চালানো

```bash
npm install
cp .env.example .env          # DATABASE_URL আর AUTH_SECRET বসান
npm run db:migrate && npm run db:seed
npm run dev                   # http://localhost:3000 , অ্যাডমিন http://localhost:3000/admin
npm test                      # দামের হিসাবের টেস্ট
BASE_URL=http://localhost:3000 node tests/api-smoke.mjs   # খালি (নতুন) ডেটাবেসে পুরো স্মোক টেস্ট
```

স্কিমা বদলালে: `npm run db:generate` → `npm run db:migrate`। `drizzle/` ফোল্ডার গিটে রাখবেন।

## বাইরের সার্ভিস — চাবি বসালেই চালু (আগে থেকে টেস্ট করা যায়নি)

এগুলোর কোড ও সেটিংস তৈরি, কিন্তু আপনার অ্যাকাউন্টের চাবি ছাড়া সত্যিকারের SMS/কল/বুকিং পাঠিয়ে পরীক্ষা করা সম্ভব হয়নি। চালুর পর একটা করে টেস্ট অর্ডার দিয়ে দেখে নিন:

- **SMS** (BulkSMSBD বা যেকোনো লিংক-ভিত্তিক প্রোভাইডার): অ্যাডমিন → সেটিংস → SMS। "SMS ও কল লগ" পেজে টেস্ট SMS পাঠানো যায়। SMS না থাকলে সাইন-ইন কোড টেস্ট মোডে স্ক্রিনে দেখায় — **লাইভে সেটা বন্ধ করুন**।
- **অটো কনফার্মেশন কল (IVR):** প্রোভাইডারের লিংক ও চাবি দিন; ফলাফল `/api/webhooks/call`-এ আসে।
- **Steadfast ও Pathao:** চাবি দিলে অর্ডার থেকে বুক হয়, webhook (`/api/webhooks/steadfast`, `/api/webhooks/pathao`) ও ৬ ঘণ্টা পরপর ক্রনে স্ট্যাটাস আপডেট হয়।
- **কার্ড পেমেন্ট:** SSLCommerz/aamarPay অ্যাকাউন্ট লাগে, তাই চেকআউটে "শীঘ্রই আসছে" দেখায়। bKash/Nagad/Rocket "সেন্ড মানি + TrxID" পুরোপুরি কাজ করে।
- **Meta/GA4/TikTok পিক্সেল:** আইডি দিলেই ViewContent, AddToCart, InitiateCheckout, Purchase, Search যায়।

## পরে VPS-এ নেওয়া (প্রোডাকশন)

Ubuntu 22/24 VPS, কমপক্ষে ১ GB RAM। দুটো পথ আছে, যেকোনো একটা বেছে নিন।

### পথ ক: Node + PM2 + Nginx (সহজ)

```bash
# সার্ভারে একবার
sudo apt update && sudo apt install -y postgresql nginx certbot python3-certbot-nginx
curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash - && sudo apt install -y nodejs
sudo npm i -g pm2
sudo -u postgres psql -c "create user shuvro with password 'STRONG_PASSWORD';" -c "create database shuvro owner shuvro;"

# কোড
git clone https://github.com/USERNAME/shuvro-store.git && cd shuvro-store
cp .env.example .env   # DATABASE_URL=postgres://shuvro:STRONG_PASSWORD@localhost:5432/shuvro , AUTH_SECRET=...
npm ci && npm run db:migrate && npm run db:seed && npm run build
pm2 start ecosystem.config.cjs && pm2 save && pm2 startup

# ডোমেইন + HTTPS
sudo cp deploy/nginx.conf /etc/nginx/sites-available/shuvro   # ভেতরে yourshop.com বদলান
sudo ln -s /etc/nginx/sites-available/shuvro /etc/nginx/sites-enabled/ && sudo nginx -t && sudo systemctl reload nginx
sudo certbot --nginx -d yourshop.com -d www.yourshop.com
```

**আপডেট দেওয়া:** `git pull && npm ci && npm run db:migrate && npm run build && pm2 restart shuvro`

**কুরিয়ার স্ট্যাটাস (crontab, প্রতি ৬ ঘণ্টা):** `0 */6 * * * curl -s -H "Authorization: Bearer $CRON_SECRET" https://yourshop.com/api/cron/courier-sync`

**ছবি:** VPS-এ ছবি `public/uploads`-এ থাকে — ব্যাকআপে এই ফোল্ডারও রাখবেন (Docker-এ `uploads` ভলিউম)।

**ব্যাকআপ:** `deploy/backup.sh` প্রতিদিন ডেটাবেসের কপি রাখে, ১৪ দিন পর্যন্ত। crontab-এ যোগ করুন (ফাইলের ভেতরে নিয়ম লেখা আছে)।

### পথ খ: Docker

```bash
cp .env.example .env   # AUTH_SECRET, ADMIN_EMAIL, ADMIN_PASSWORD আর POSTGRES_PASSWORD=... যোগ করুন
docker compose up -d --build
docker compose run --rm migrate     # প্রথমবার: টেবিল + সিড
```
অ্যাপ `127.0.0.1:3000`-এ চলবে। ডোমেইনের জন্য উপরের Nginx আর certbot ধাপগুলো একইভাবে করুন।

### Vercel থেকে VPS-এ ডেটা সরানো

```bash
pg_dump "NEON_DIRECT_URL" --no-owner --no-acl > shuvro.sql
psql "postgres://shuvro:STRONG_PASSWORD@localhost:5432/shuvro" < shuvro.sql
```

---

## ডেটা স্কিমা

পুরো স্কিমা `src/db/schema.ts`-এ আছে, প্রতিটা অংশের সাথে মন্তব্য দেওয়া। SQL আকারে দেখতে চাইলে `drizzle/` ফোল্ডার।

**ক্যাটালগ**
- `products`: নাম, ব্র্যান্ড, ক্যাটাগরি, বিবরণ, ব্যাজ, স্ট্যাটাস (active / draft / archived), রেটিং।
- `product_options` → `product_option_values`: যেমন Size: 30ml/60ml, Shade: Ivory (রঙের কোড সহ)।
- `product_variants`: আসলে যা বিক্রি হয়। দাম, আগের দাম, **খরচ**, **স্টক**, SKU সব এখানে থাকে। প্রতিটা রং × সাইজ কম্বিনেশন আলাদা সারি, তাই "কালো/XL শেষ কিন্তু কালো/M আছে" ঠিকঠাক কাজ করে। `variant_option_values` জানায় কোন ভ্যারিয়েন্ট কোন অপশনের।
- `product_images`, `categories` (সাব-ক্যাটাগরি সহ), `brands`, `concerns` (Acne, Dry skin…), `product_concerns`।

**অফার**
- `offers`: নাম, স্ট্যাটাস, কোথায় চলবে (সব / নির্দিষ্ট প্রোডাক্ট / ক্যাটাগরি), প্রায়োরিটি, শুরু-শেষ সময়, কাউন্টডাউন বার, গিফট মোড (সব পাবে / একটা বাছবে)।
- `offer_tiers`: ১ থেকে ৫টা ধাপ। প্রতিটায় কয়টা, % বা প্রতি পিসে ৳ ছাড়, ব্যাজ, ছোট লেখা, ফ্রি ডেলিভারি আর ডিফল্ট কিনা।
- `gifts` আর `offer_tier_gifts`: কোন ধাপে কোন গিফট। গিফটের নিজের স্টক থাকে।
- `offer_versions`: প্রতিবার সেভ করলে পুরো কপি রাখা হয়। এক ক্লিকে আগের ভার্সনে ফেরা যায়।
- `bundles` → `bundle_steps` → `bundle_step_products`: রুটিন বান্ডেল, প্রতি ধাপে কয়েকটা প্রোডাক্ট থেকে বাছাই।
- `coupons`: % বা ৳ ছাড়, সর্বনিম্ন কেনা, সর্বোচ্চ ছাড়, মোট ব্যবহারের সীমা, এক নম্বর থেকে কতবার।

**অর্ডার**
- `customers`: ফোন নম্বর দিয়ে চেনা যায়। মোট অর্ডার, ডেলিভার্ড, বাতিল, রিটার্ন, ব্লক করা কিনা। ফ্রড ধরতে কাজে লাগে।
- `orders`: নম্বর SH1001 থেকে শুরু। স্ট্যাটাস (pending, on_hold, confirmed, packed, shipped, delivered, cancelled, returned), পেমেন্ট মেথড ও পেমেন্ট স্ট্যাটাস, TrxID (একটা TrxID একবারই চলে), অ্যাডভান্স, COD-তে কত টাকা নিতে হবে, কলের অবস্থা, কোন মডারেটরকে দেওয়া, ডুপ্লিকেট সন্দেহ, হোল্ডের কারণ, idempotency key।
- `order_items`: অর্ডারের সময়ের দাম, ছাড়, খরচ, কোন অফারের কোন ধাপ। বান্ডেল হলে ভেতরের প্রোডাক্টগুলো সহ।
- `order_gifts`, আর `order_events` (অর্ডারের সময়রেখা: কে কখন কী বদলেছে)।
- `shipments`: Steadfast বা Pathao বুকিং, ট্র্যাকিং, COD মেলানো। অ্যাডমিন থেকে বুক হয়, স্ট্যাটাস webhook ও ক্রনে আপডেট হয়।

**স্টোরফ্রন্ট ও গ্রাহক (নতুন)**
- `landing_pages`, `cms_pages` (About, Policy…), `shop_videos` (Watch & shop), `authenticity_codes` (সিল কোড যাচাই)।
- `checkout_drafts` (অসম্পূর্ণ চেকআউট), `otp_codes` (ফোনে সাইন-ইন), `point_transactions` (পয়েন্ট), `customer_payments` (bKash/Nagad TrxID যাচাই)।
- `shipping_rules` (৩টা নিলে ফ্রি ডেলিভারি ধরনের নিয়ম), `message_logs` (SMS ও কল), `media_files` (আপলোড করা ছবি)।

**অন্যান্য**
- `stock_movements`: স্টকের প্রতিটা বদলের ইতিহাস (বিক্রি, বাতিলে ফেরত, হাতে বদল, নতুন মাল)।
- `restock_requests`: "স্টক এলে জানাও"।
- `reviews`: অনুমোদনের পর দেখায়।
- `analytics_events`: অফার ফানেল (দেখা, কার্টে যোগ, অর্ডার, আয়)।
- `expenses`: খরচ।
- `audit_logs`: স্টাফের সব কাজের লগ।
- `shipping_zones`: ঢাকার ভেতর বা বাইরে, চার্জ আর সময়।
- `settings`: স্টোর-জুড়ে সেটিংস।
- `admin_users`: স্টাফ আর তাদের রোল।

## ডেমো লগইন (টেস্টিংয়ের জন্য)

`npm run db:seed` চালালে এই অ্যাকাউন্টগুলো তৈরি হয়। অ্যাডমিন প্যানেল: **`/admin`** (যেমন `https://আপনার-সাইট.vercel.app/admin`)।

| রোল | ইমেইল | পাসওয়ার্ড |
|---|---|---|
| owner (মালিক) | owner@yukibd.test | Owner@12345 |
| manager | manager@yukibd.test | Manager@12345 |
| moderator | moderator@yukibd.test | Moderator@12345 |
| packer | packer@yukibd.test | Packer@12345 |
| accountant | accountant@yukibd.test | Accountant@12345 |

`.env`-এ `ADMIN_EMAIL` আর `ADMIN_PASSWORD` দিলে মালিকের অ্যাকাউন্ট সেটা দিয়েই তৈরি হয়। ডেমো স্টাফ চান না হলে `SEED_DEMO_USERS=false` দিন।

> ⚠️ **লাইভ সাইটে যাওয়ার আগে:** এই পাসওয়ার্ডগুলো সবাই জানে। অ্যাডমিন → টিম ও রোল থেকে পাসওয়ার্ড বদলান বা ডেমো অ্যাকাউন্ট বন্ধ করুন, আর Vercel-এ `SEED_DEMO_USERS=false` দিন।

## স্টাফ রোল

| রোল | কী করতে পারে |
|---|---|
| owner (মালিক) | সব কিছু, স্টাফ যোগ ও বদল সহ |
| manager | স্টাফ ছাড়া সব |
| moderator | **শুধু নিজের ভাগে পড়া অর্ডার** দেখা, কল করা আর স্ট্যাটাস বদলানো। নতুন অর্ডার নিজে থেকে সবচেয়ে কম কাজ থাকা মডারেটরের কাছে যায় |
| packer | অর্ডার দেখা, শুধু "packed" আর "shipped" করা |
| accountant | অর্ডার দেখা, পেমেন্ট স্ট্যাটাস বদলানো, অ্যানালিটিক্স দেখা |

## অর্ডার নিলে যা যা নিজে থেকে হয়

- সার্ভার দাম আবার হিসাব করে। কার্টে কিছু বদলে গেলে (স্টক শেষ, অফার শেষ) `409 CART_CHANGED` ফেরত দেয়।
- স্টক কমে এমনভাবে যাতে শেষ পিসটা দুজন একসাথে কিনতে পারে না। একজন পাবে, অন্যজন "sold out" দেখবে।
- bKash, Nagad, Rocket আর ব্যাংকে TrxID লাগে। আগে ব্যবহার হওয়া TrxID নেওয়া হয় না। সেটিংসে চালু থাকলে COD-তেও ডেলিভারি চার্জের TrxID লাগে।
- একই ফোন থেকে ২৪ ঘণ্টায় আবার অর্ডার এলে "ডুপ্লিকেট সন্দেহ" চিহ্ন বসে। ব্লক করা নম্বর থেকে, বা আগে ২টা বা তার বেশি বাতিল বা রিটার্ন থাকলে, অর্ডার **on_hold**-এ যায়।
- `Idempotency-Key` হেডার পাঠালে দুবার চাপলেও একটাই অর্ডার হয়।
- বাতিল বা রিটার্ন করলে স্টক আর গিফট ফেরত যায়। ডেলিভার্ড হলে COD-র পেমেন্ট "paid" হয় আর কাস্টমারের রেকর্ড আপডেট হয়।

---

## API

সব রিকোয়েস্ট আর রেসপন্স JSON-এ। কিছু ভুল হলে এরকম ফরম্যাটে আসে: `{ "error": { "code": "...", "message": "...", "details": ... } }`

### স্টোরফ্রন্ট (লগইন লাগে না)

| মেথড ও পথ | কাজ |
|---|---|
| `GET /api/health` | সার্ভার আর ডেটাবেস চলছে কিনা |
| `GET /api/store` | সেটিংস, ক্যাটাগরি, কনসার্ন, ডেলিভারি জোন, কাউন্টডাউন বার, বান্ডেল |
| `GET /api/products?category=skincare&concern=acne&q=serum&maxPrice=150000&inStock=1&sort=price_asc&page=1&limit=24` | প্রোডাক্ট লিস্ট (sort: popular, price_asc, price_desc, rating, new) |
| `GET /api/products/:slug` | প্রোডাক্ট পেজ: ছবি, অপশন, ভ্যারিয়েন্ট, চালু অফারের ধাপ ও গিফট |
| `POST /api/cart/quote` | কার্টের দাম, নাজ ("আরও ১টা নিলে…"), গিফট, ডেলিভারি চার্জ |
| `POST /api/orders` | অর্ডার দেওয়া |
| `GET /api/orders/track?order=SH1001&phone=017…` | অর্ডার ট্র্যাক (আইডি আর ফোন দুটোই লাগে) |
| `POST /api/events` | অফার দেখা বা কার্টে যোগের হিসাব |
| `POST /api/restock` | স্টক এলে জানানোর অনুরোধ |
| `POST /api/reviews` | রিভিউ (অনুমোদনের পর দেখাবে) |

কার্ট বা অর্ডারের বডি:
```json
{
  "items": [
    { "variantId": "…", "qty": 2 },
    { "bundleId": "…", "productIds": ["ধাপ১-প্রোডাক্ট", "ধাপ২-প্রোডাক্ট", "ধাপ৩-প্রোডাক্ট"], "qty": 1 }
  ],
  "shippingZone": "inside_dhaka",
  "couponCode": "WINTER",
  "name": "Nusrat Jahan", "phone": "01712345678", "district": "Dhaka", "area": "Mirpur",
  "address": "House 12, Road 5, Section 10",
  "paymentMethod": "bkash", "trxId": "9A7B3C2D1E"
}
```
শেষের ঠিকানা আর পেমেন্টের অংশ শুধু `/api/orders`-এ লাগে।

### অ্যাডমিন (লগইন লাগে)

`POST /api/admin/auth/login` → `{ email, password }`। এটা কুকি সেট করে, আর Postman-এ পরীক্ষার জন্য `token`-ও ফেরত দেয়। Postman-এ `Authorization: Bearer <token>` হেডার দিয়ে পাঠাবেন।

| পথ | মেথড | কাজ |
|---|---|---|
| `/api/admin/auth/me`, `/auth/logout` | GET, POST | কে লগইন করা আছে, লগআউট |
| `/api/admin/offers` | GET, POST | অফার লিস্ট, নতুন অফার |
| `/api/admin/offers/:id` | GET, PUT, DELETE | এডিট (ধাপ, ছাড়, গিফট, কোথায় চলবে) |
| `/api/admin/offers/check` | POST | সেভ না করেই ভুল আর মার্জিন সতর্কতা দেখা |
| `/api/admin/offers/:id/versions`, `/rollback` | GET, POST | আগের ভার্সনের লিস্ট দেখা, আগের ভার্সনে ফেরা |
| `/api/admin/gifts(/:id)` | GET, POST, PUT, DELETE | গিফট আর তার স্টক |
| `/api/admin/bundles(/:id)` | GET, POST, PUT, DELETE | রুটিন বান্ডেল |
| `/api/admin/products(/:id)` | GET, POST, PUT, DELETE | প্রোডাক্ট, অপশন, ভ্যারিয়েন্ট, দাম, খরচ। DELETE আসলে আর্কাইভ করে |
| `/api/admin/variants/:id/stock` | GET, POST | স্টকের ইতিহাস দেখা, স্টক বসানো বা যোগ করা `{ mode: "set" \| "add", value }` |
| `/api/admin/taxonomy` | GET, POST | ক্যাটাগরি, ব্র্যান্ড, কনসার্ন |
| `/api/admin/orders` | GET | অর্ডার লিস্ট (status, q, from, to, payment, duplicate ফিল্টার) |
| `/api/admin/orders/:id` | GET, PATCH | স্ট্যাটাস, পেমেন্ট, কলের অবস্থা, মডারেটর বদল, নোট, ঠিকানা এডিট |
| `/api/admin/customers(/:id)` | GET, PATCH | কাস্টমার, তার ডেলিভারি সাফল্যের হার, ব্লক করা |
| `/api/admin/analytics?from=&to=` | GET | অফার ফানেল, আয়, AOV, কত % অর্ডারে অফার বা গিফট, দৈনিক বিক্রি, সেরা প্রোডাক্ট, লাভ |
| `/api/admin/settings` | GET, PUT | ফ্রি ডেলিভারির সীমা, কুপন অফারের সাথে চলবে কিনা, অ্যাডভান্স, পেমেন্ট নম্বর, পিক্সেল |
| `/api/admin/coupons(/:id)` | GET, POST, PUT, DELETE | কুপন |
| `/api/admin/shipping-zones` | GET, PUT | ডেলিভারি জোন ও চার্জ |
| `/api/admin/users(/:id)` | GET, POST, PUT | স্টাফ (শুধু মালিক) |
| `/api/admin/reviews(/:id)` | GET, PATCH | রিভিউ অনুমোদন |
| `/api/admin/audit-logs`, `/restock-requests` | GET | কাজের লগ, স্টকের অপেক্ষায় থাকা কাস্টমার |

---

## ফোল্ডার

```
src/app/(shop)/**         গ্রাহকের ওয়েবসাইটের পেজ
src/app/admin/**          অ্যাডমিন প্যানেল (/admin), প্রিন্ট পেজ
src/app/api/**            সব API রুট (স্টোরফ্রন্ট, অ্যাডমিন, webhook, cron)
src/components/shop/**    স্টোরফ্রন্টের কম্পোনেন্ট (হেডার, কার্ড, প্রোডাক্ট পেজ, চেকআউট…)
src/components/admin/**   অ্যাডমিনের কম্পোনেন্ট
src/app/globals.css       ডিজাইন সিস্টেম (রং, বাটন, ফর্ম) — ডিজাইন PDF অনুযায়ী
src/lib/pricing.ts        দামের ইঞ্জিন (টেস্ট করা)
src/lib/orders.ts         অর্ডার, স্টক, স্ট্যাটাস, পয়েন্ট
src/lib/storefront.ts     স্টোরফ্রন্টের ডেটা
src/lib/settings.ts       সেটিংস (গোপন চাবি মাস্ক করা)
src/lib/courier.ts, notify.ts, customer-auth.ts, reports.ts, i18n.ts
src/db/schema.ts          ডেটাবেস স্কিমা
drizzle/                  মাইগ্রেশন SQL (গিটে রাখবেন)
scripts/                  migrate.ts, seed.ts
deploy/                   nginx.conf, backup.sh
tests/                    ইউনিট ও স্মোক টেস্ট
```
# YUKIBD
# YUKIBD
# YUKIBD
