# بلوک پلاس · `bolok_plus`

سایت استاتیک رسمی **[bolokapp.ir](https://bolokapp.ir)** — لایهٔ وب اکوسیستم **بلوک**.

**بلوک پلاس** پوشش همهٔ سطح وب است: خانه، مطالب آموزشی، بانک منابع، جزوه‌سرا، پل پرداخت. جزوه‌سرا ستون همین برند است، نه محصول جدا.

| | |
|---|---|
| **دامنه** | [bolokapp.ir](https://bolokapp.ir) (`CNAME`) |
| **ریپو** | [github.com/mahdi2020-dev/bolok-plus](https://github.com/mahdi2020-dev/bolok-plus) |
| **استک** | HTML · CSS · JS — بدون فریم‌ورک و بدون بیلد |
| **API** | `https://iraniplanner.ir` → failover `https://backendpy.liara.run` |
| **پشتیبانی** | sanjaporg@gmail.com |
| **فونت** | Vazirmatn FD خودمیزبان (`assets/fonts/vazirmatn-fd/`) |
| **اینماد** | کد `5130850` → باید [`/5130850.txt`](https://bolokapp.ir/5130850.txt) باز شود |
| **هاست** | لیارا Static (`liara.json` · `app: static`) · اختیاری Cloudflare Pages |

> **دیپلوی را خودت بزن.** ایجنت `liara deploy` / آپلود استاتیک اجرا نمی‌کند.  
> `README.md` و `_*.py` با `.liaraignore` روی هاست نمی‌روند — فقط برای توسعه‌دهنده است.

---

## فهرست

1. [نیچ محصول](#نیچ-محصول)
2. [نقشهٔ محصول](#نقشهٔ-محصول)
3. [ساختار پوشه](#ساختار-پوشه)
4. [پیش‌نمایش لوکال](#پیش‌نمایش-لوکال)
5. [دیپلوی](#دیپلوی)
6. [اینماد](#اینماد)
7. [خانه](#خانه--indexhtml)
8. [UX مشترک سایت](#ux-مشترک-سایت)
9. [API کلاینت · `site-api.js`](#api-کلاینت--site-apijs)
10. [مطالب آموزشی](#مطالب-آموزشی--education)
11. [بانک منابع](#بانک-منابع--resources)
12. [جزوه‌سرا](#جزوه‌سرا--jomhehsara)
13. [پل پرداخت شاپرک](#پل-پرداخت--pay)
14. [سئو و اعتماد](#سئو-ربات‌ها-اعتماد)
15. [بک‌اند وابسته](#بک‌اند-وابسته)
16. [چک‌لیست قبل از دیپلوی](#چک‌لیست-قبل-از-دیپلوی-سایت)
17. [اسناد مرتبط](#اسناد-مرتبط)

---

## نیچ محصول

محور رشد و پیام‌رسانی سایت (کپی خانه، CTA، کاتالوگ):

1. **تیزهوشان · ششم → هفتم**
2. **تیزهوشان · نهم → دهم**

کنکور سراسری، ارشد، بدون‌آزمون، مشاوره تحصیلی/روانشناسی حذف نیستند؛ اولویت برند روی دو گذر تیزهوشان است.

**استثنا:** ویترین جزوه‌سرا پایلوت **پیراپزشکی · بهشتی** است و پیام OG/اشتراک همان دانشکده را دارد — نه کپی تیزهوشان.

---

## نقشهٔ محصول

| ستون | مسیر | نقش |
|------|------|-----|
| **خانه و برند** | `/` | هیرو بلوک پلاس · دانلود اپ · شوت‌های اپ · مطالب · FAQ · اینماد |
| **مطالب آموزشی** | `/education/` | کنکور · مشاوره · ارشد · بدون‌آزمون · مشاوره تحصیلی/روانشناسی |
| **بانک منابع** | `/resources/` | کاتالوگ منتشرشدهٔ ادمین · فیلتر · جزئیات · مقایسه |
| **جزوه‌سرا** | `/jomhehsara/` | فروشگاه / انتشار / کیف / پیش‌سفارش · playbook جدا |
| **پرداخت** | `/pay/` | پل شاپرک زرین‌پال (`start` → درگاه → `callback`) |
| **حقوقی** | `/about.html` · `/terms.html` · `/privacy.html` | درباره · شرایط · حریم خصوصی |
| **جستجو / CMS** | `/search.html` · `/page.html` | جستجو + صفحات پویا از API |

WebView اپ بعداً همین دامنه را باز می‌کند: پایه `https://bolokapp.ir` · حقوقی `/terms.html` · `/privacy.html` · `/about.html`.

---

## ساختار پوشه

این ریپو = **ریشهٔ هاست استاتیک** (نه ریشهٔ مونوریپو `bolok_planner`). روی لیارا کل محتویات همین پوشه را بگذار.

```text
bolok_plus/
├── index.html                 خانه · هیرو · شوت اپ · FAQ · اینماد
├── styles.css · app.js        اسکلت کل سایت (هدر Smart Sticky، GSAP، دراور)
├── site-api.js                API_BASE + نشست + vault چندحسابه + آپلود
├── catalog-menu.js            پنل کشویی بانک منابع
├── download-menu.js           پنل دانلود اپ (بازار / مایکت)
├── comments.js                نظرات صفحات آموزشی
├── page.html · page-render.js رندر صفحات CMS از API
├── search.html                جستجوی مطالب (+ search-index.json)
├── about / terms / privacy    حقوقی
├── 404.html
├── education/                 ~۱۱۶ مقاله/هاب آموزشی
├── resources/                 بانک منابع کمک‌درسی
├── jomhehsara/                فروشگاه جزوه (+ README کامل)
├── pay/                       start.html + callback.html زرین‌پال
├── assets/                    لوگو، فونت، showcase، vendor (pdf.js)
├── scripts/                   sync-resources-sitemap.ps1
├── liara.json                 platform: static · app: static
├── liara_nginx.conf           کش · HSTS · CSP
├── robots.txt · sitemap*.xml · llms.txt
├── 5130850.txt                اینماد
├── CNAME                      bolokapp.ir
└── .well-known/security.txt
```

اسکریپت‌های `_*.py` فقط ژنراتور/پچ لوکال‌اند — روی سرور اجرا نمی‌شوند.

---

## پیش‌نمایش لوکال

```powershell
cd bolok_plus
npx --yes serve .
```

API همچنان `iraniplanner.ir` است. برای دیدن منطق جدید، `backendpy` لیارا باید نسخهٔ جدید باشد.

---

## دیپلوی

دو کار **جدا**:

### ۱) سایت استاتیک (همین ریپو)

کل **محتویات** را روی هاست استاتیک بگذار. اگر فونت، pdf.js، `discover/`، `gumhead.json`، Lottie یا `showcase/` عوض شده، `assets/` و `jomhehsara/assets/` را هم بفرست.

**لیارا Static (مسیر اصلی)**

- `liara.json` → `"platform": "static"`, `"app": "static"`
- `liara_nginx.conf` برای کش و CSP/HSTS
- بعد از تغییر: خودت دیپلوی کن (`liara deploy` از این پوشه)

**Cloudflare Pages (اختیاری)**

1. Upload static files یا Connect Git با Root = ریشهٔ همین ریپو
2. Build command خالی · Output `.` یا خالی
3. دامنهٔ `bolokapp.ir`

### ۲) API (`backendpy` در مونوریپو)

اگر `backend/` عوض شده، از ریشهٔ مونوریپو خودت:

```powershell
.\deploy-liara.ps1
# یا: liara deploy
```

سپس مایگریشن‌های جدید را روی Postgres لیارا اجرا کن. `DATABASE_URL` از env لیارا.

---

## اینماد

کد پیگیری: **`5130850`**

| روش | کار |
|-----|-----|
| **فایل (اصلی)** | [`5130850.txt`](5130850.txt) در ریشه → باید `https://bolokapp.ir/5130850.txt` باز شود |
| **متاتگ** | در `index.html`: `<meta name="enamad" content="5130850" />` |

بعد از تأیید دامنه، بج اینماد را داخل `#enamad` در `index.html` بگذار و اطلاعات کسب‌وکار فوتر را کامل کن.

---

## خانه · `index.html`

ترکیب یک‌صفحه‌ای برند (نه داشبورد):

| سکشن | محتوا |
|------|--------|
| **Hero** | لوگوی بلوک · تیتر برند · CTA دانلود / جزوه‌سرا / مشاوره |
| **Showcase** | ۷ شات واقعی اپ (`assets/showcase/`) |
| **مطالب** | کارت‌های کنکور ۱۴۰۵ + فوکوس تیزهوشان |
| **چرا بلوک** | بنتوی اپ + جزوه‌سرا + مشاوره |
| **FAQ** | پرسش‌های پرتکرار (+ JSON-LD `FAQPage`) |
| **فوتر** | لینک‌ها · اینماد · تماس |

اسکیما در `<head>`: `Organization` · `SoftwareApplication` · `WebSite` (+ `SearchAction`).

| شات | موضوع |
|-----|--------|
| `01-menu.png` | منوی برنامه‌ریزی |
| `02-advanced-plan.png` | بلوک‌ساز پیشرفته |
| `03-always-improving.png` | همیشه در حال بهبود |
| `04-mini-builder.png` | مینی بلوک‌ساز |
| `05-smart-recover.png` | جبران هوشمند ثبت ناقص |
| `06-stats.png` | آمار و نمودار |
| `07-timer.png` | کرنومتر / ثبت انجام |

---

## UX مشترک سایت

### هدر هوشمند (Smart Sticky) — `site-header--v36`

- اسکرول پایین → هدر دسکتاپ نرم مخفی؛ اسکرول بالا → برگشت فوری
- Sticky: glass + compact
- موبایل: جستجو و پروفایل همیشه در دسترس
- لینک **جزوه‌سرا** در ناو دسکتاپ و دراور (`app.js`)

### رفتارهای دیگر

- پنل دانلود اپ و پنل بانک منابع از هدر
- دکمه‌های مغناطیسی هیرو (`data-magnetic`)
- ظاهر جزوه‌سرا: نزدیک Gumroad / neo-brutal (صورتی `#FF90E8`، سایهٔ offset)

---

## API کلاینت · `site-api.js`

`window.BolokSite`:

| عضو | کار |
|-----|-----|
| `API_BASE` | پایهٔ فعال — ابتدا برند، در قطع TLS → برگ لیارا |
| `ensureReachable` / `usingLeafFailover` | پروب `/health` + سوئیچ خودکار |
| `api` / `apiForm` / `apiFormProgress` | fetch JSON / فرم / آپلود با progress |
| `getSiteSession` / `setSiteSession` | توکن `bolok_site_session` |
| `listVault` / `upsertVaultAccount` / … | تا **۵ حساب** موازی |
| `pdfUrl` / `fetchPdfBlob` / `fetchPdfBytes` / `mediaUrl` | PDF و رسانهٔ امن |

اگر `iraniplanner.ir` به‌خاطر TLS قطع باشد، کلاینت بدون دخالت کاربر به `backendpy.liara.run` می‌رود. CSP در `liara_nginx.conf` هر دو host را در `connect-src` دارد.

### کش‌باست (`?v=`)

بعد از هر تغییر CSS/JS، `?v=` همان صفحه‌هایی که فایل را لود می‌کنند را **بالا ببر** (کش ۷روزهٔ لیارا).

| سطح | نمونهٔ فعلی |
|-----|-------------|
| خانه | `styles.css?v=83` · `app.js?v=81` · `site-api.js?v=27` |
| بانک منابع | `styles.css?v=80` · `app.js?v=80` · `resources.js?v=71` |
| جزوه‌سرا | `jomhehsara.css?v=147` · `jomhehsara.js?v=147` · `site-api.js?v=29` |

---

## مطالب آموزشی · `education/`

حدود **۱۱۶** صفحهٔ HTML.

| مسیر | محتوا |
|------|--------|
| `education/index.html` | ورودی هاب |
| `education/konkour/` | کنکور سراسری ۱۴۰۵ |
| `education/konkour/moshavere/` | مشاوره کنکور |
| `education/konkour/arshad/` | کارشناسی ارشد |
| `education/konkour/gheyr-entefaee/` | پذیرش بدون آزمون / شهریه |
| `education/consult/` | هاب مشاوره تحصیلی / روانشناسی |

قواعد: مقالهٔ خالی حذف/ریتارگت؛ تاریخ رسمی داخل خود مقاله؛ منبع قطعی [سازمان سنجش](https://www.sanjesh.org)؛ نظرات با `comments.js`.

---

## بانک منابع · `resources/`

- لیست/فیلتر: `resources/index.html` + صفحات نوع
- جزئیات: `resources/item.html?id=<catalog_id>`
- داده از `/api/site/catalog/…` (کاتالوگ ادمین)

| صفحه | `kind` |
|------|--------|
| `book.html` | `book` |
| `video.html` | `video` |
| `flashcards.html` | `flashcards` |
| `official_textbook.html` | `official_textbook` |
| `platform.html` | `platform` |
| `professor_notes.html` | `professor_notes` |
| `reference.html` | `reference` |
| `self_exam.html` | `self_exam` |
| `exam_analysis.html` | `exam_analysis` |

متا را در ادمین → محتوا → منابع پر کن. قبل از دیپلوی در صورت نیاز:

```powershell
pwsh ./scripts/sync-resources-sitemap.ps1
```

---

## جزوه‌سرا · `jomhehsara/`

> **منبع حقیقت کامل (روند · قیمت · اسکرو · API · ادمین):** [`jomhehsara/README.md`](jomhehsara/README.md)

بازارچهٔ انتشار و فروش جزوه روی سایت بلوک. فرانت استاتیک؛ منطق و پول روی **`backendpy`**. پنل عملیات: ادمین Flutter → صفحهٔ جزوه‌سرا.

| موضوع | خلاصه |
|-------|--------|
| **پایلوت** | پیراپزشکی · علوم پزشکی شهید بهشتی (آزمایشگاهی · رادیولوژی · رادیوتراپی) |
| **قیمت** | واحدی ۱–۴ → ۹۹٬۰۰۰…۳۹۹٬۰۰۰ تومان (قفل داور) |
| **خرید** | زرین‌پال نقدی یا واحد کیف |
| **سهم** | ۴۰٪ نویسنده · ۴۰٪ پلتفرم · ۱۰٪ سفیر · ۱۰٪ جوایز |
| **پیش‌سفارش** | لیستینگ بدون ZIP → اسکرو → fulfill → آزادسازی · جریمه ۲۰٪ دیرکرد · قفل ۱۰روزه |
| **پیش‌نمایش** | کلیک/تپ → تمام‌صفحه · فلش RTL · سوایپ · زوم (`?v=147`) |
| **تسویه** | فقط از `wallet_balance_irt` · حداقل ۵۰۰٬۰۰۰ تومان |

### صفحات فرانت

| صفحه | کار |
|------|-----|
| `index.html` | فروشگاه · هیرو · پکیج واحد · فیلتر |
| `item.html` | محصول · پیش‌نمایش · خرید · نظرات |
| `read.html` | مطالعهٔ آنلاین بعد از خرید |
| `login.html` | OTP / رمز |
| `account.html` | داشبورد (کتابخانه · جزوه‌های من · کیف · …) |
| `submit.html` | ثبت / آپدیت / `mode=fulfill` پیش‌سفارش |
| `learn.html` | آموزش · راهنما · قوانین |
| `payment.html` | بازگشت زرین‌پال |
| `verify.html` | استعلام گواهی |

`guide.html` / `mine.html` / `wallet.html` → ریدایرکت به `learn` / تب‌های `account`.

### زرین‌پال (خلاصه)

- `ZARINPAL_ENABLED=true` روی لیارا · Merchant کامل ۳۶ کاراکتر در env
- دامنهٔ کالبک: **فقط `bolokapp.ir`**
- مسیرها: خرید جزوه · پکیج واحد · خدمات آماده‌سازی → `jomhehsara/payment.html?kind=…`
- جزئیات و جدول پکیج‌ها: [`jomhehsara/README.md`](jomhehsara/README.md)

### احراز هویت سایت

OTP / رمز · هدر `X-Bolok-Site-Session` · vault تا ۵ حساب · قفل ورود ناموفق سمت بک‌اند.

---

## پل پرداخت · `pay/`

برای پرداخت‌های شاپرکی خارج از UI جزوه‌سرا (یا جریان‌های مشترک):

| فایل | نقش |
|------|-----|
| `pay/start.html` | شروع → `payment.zarinpal.com` |
| `pay/callback.html` | بازگشت → verify API |

---

## سئو، ربات‌ها، اعتماد

| فایل | نقش |
|------|-----|
| `robots.txt` | Allow عمومی · Disallow `_*.py` · Sitemapها |
| `sitemap.xml` | صفحات ثابت + education |
| `sitemap.txt` | نسخهٔ متنی |
| `sitemap-resources.xml` | کاتالوگ (از اسکریپت sync) |
| `llms.txt` | خلاصهٔ برند برای مدل‌های زبانی |
| `.well-known/security.txt` | تماس امنیتی |
| `5130850.txt` | اینماد |
| `site.webmanifest` | PWA meta · theme خانه `#f4f4f0` |

`liara_nginx.conf`: دارایی‌ها ۷ روز immutable · HTML ~۵ دقیقه · CSP محدود به self + API + jsDelivr (GSAP) + اینماد · HSTS preload.

---

## بک‌اند وابسته

سایت استاتیک است؛ این‌ها فقط بعد از دیپلوی `backendpy` + مایگریشن Postgres لیارا زنده‌اند:

- کاتالوگ منابع و سئوی منبع
- جستجو / صفحات CMS
- ورود سایت، OTP، vault
- جزوه‌سرا (خرید، اسکرو، کیف، نظرات، گواهی)
- نظرات education

```text
مرورگر (bolokapp.ir)
        │  HTTPS
        ▼
  فایل‌های استاتیک لیارا / CF Pages
        │  fetch JSON / PDF
        ▼
  backendpy · iraniplanner.ir
        │
        ▼
  Postgres لیارا · Object Storage
```

---

## لینک‌های داخل اپ / ادمین

پایه: `https://bolokapp.ir`

| کاربرد | مسیر |
|--------|------|
| حقوقی | `/terms.html` · `/privacy.html` · `/about.html` |
| منابع | `/resources/` · `/resources/item.html?id=…` |
| جزوه‌سرا | `/jomhehsara/` |
| آموزش | `/education/` · `/education/konkour/` |
| جستجو | `/search.html?q=…` |
| دانلود | `/#download` |
| اینماد | `/5130850.txt` |

---

## چک‌لیست قبل از دیپلوی سایت

- [ ] `?v=` برای CSS/JS تغییرکرده bump شده (خانه / منابع / جزوه‌سرا جدا)
- [ ] لینک شکسته در education و خانه نیست
- [ ] `assets/` و `jomhehsara/assets/` کامل‌اند (فونت، showcase، discover، gumhead، pdfjs، learn)
- [ ] `5130850.txt` از دامنه باز می‌شود
- [ ] اگر کاتالوگ عوض شده: `scripts/sync-resources-sitemap.ps1`
- [ ] اگر API عوض شده: `backendpy` + مایگریشن لیارا (جزوه‌سرا: از جمله `139` پیش‌سفارش)
- [ ] CSP/`liara_nginx.conf` با CDNهای استفاده‌شده سازگار است
- [ ] تست دود: خانه · منابع · ورود جزوه‌سرا · پیش‌نمایش PDF · یک خرید آزمایشی

---

## اسناد مرتبط

| سند | محتوا |
|-----|--------|
| [`jomhehsara/README.md`](jomhehsara/README.md) | Playbook کامل جزوه‌سرا · پیش‌سفارش · پول · API |
| مونوریپو [`../README.md`](../README.md) | نمای کلی اکوسیستم بلوک |
| [`../frontend/README.md`](../frontend/README.md) | اپ کاربر Flutter |
| [`../backend/README.md`](../backend/README.md) | FastAPI · لیارا · مایگریشن |
| [`../frontendadmin/README.md`](../frontendadmin/README.md) | پنل ادمین · کاتالوگ · جزوه‌سرا |
