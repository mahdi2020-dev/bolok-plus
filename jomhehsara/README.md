# جزوه‌سرا · راهنمای کامل محصول و عملیات

فرانت استاتیک: **[bolokapp.ir/jomhehsara](https://bolokapp.ir/jomhehsara/)**  
API / پول / فایل: اپ لیارا **`backendpy`** · `pamphlet_marketplace_api.py` · Postgres لیارا  

اسناد همسایه: [`../README.md`](../README.md) (کل بلوک پلاس) · [`../../backend/README.md`](../../backend/README.md)

**پایلوت فعلی:** پیراپزشکی · دانشگاه علوم پزشکی شهید بهشتی  
رشته‌ها: علوم آزمایشگاهی · رادیولوژی · رادیوتراپی  

**دیپلوی را خودت بزن** (`bolok_plus` استاتیک + `backendpy`). ایجنت دیپلوی اجرا نمی‌کند.

---

## نقشهٔ صفحات

| فایل | نقش |
|------|-----|
| `index.html` | فروشگاه عمومی (مهمان + لاگین) |
| `item.html` | صفحهٔ محصول · سطح کیفیت · پیش‌نمایش · خرید · گزارش |
| `read.html` | مطالعهٔ تمام‌صفحه بعد از خرید |
| `login.html` | ورود OTP / رمز · رفرال `?ref=` |
| `account.html` | داشبورد (overview · shop · library · mine · wallet · …) |
| `submit.html` | ثبت · ویرایش/آپدیت (`?id=&mode=update`) · تحویل پیش‌سفارش (`?id=&mode=fulfill`) |
| `learn.html` | آموزش / راهنما / قوانین (سه هاب) |
| `payment.html` | بازگشت زرین‌پال (`?kind=purchase\|units\|service`) |
| `verify.html` | استعلام گواهی انتشار |
| `guide/` | `learn-curriculum.json` + اسکرین‌شات‌های آموزش |
| ریشهٔ سایت `pay/` | پل شاپرک اپ (`/pay/start.html` · `/pay/callback.html`) |

اسکریپت/استایل: `jomhehsara.js` · `jomhehsara.css` · نشست از `../site-api.js`.

---

## هشدار VPN / DNS (الزام UX)

پاپ‌آپ مودال فقط وقتی **واقعاً اختلال اتصال مرتبط با VPN/DNS** تشخیص داده شود:

| وضعیت | رفتار |
|--------|--------|
| API زنده + کشور `IR` / `local` | **هیچ پیامی نشان داده نمی‌شود** (حتی اگر timezone گوشی تهران نباشد) |
| API زنده + IP خارج (کشور غیر ایران) | پاپ‌آپ: سایت با VPN/DNS روشن درست کار نمی‌کند → **خاموش کنید** |
| API قطع + timezone غیر `Asia/Tehran` | همان پاپ‌آپ (احتمال زیاد VPN/DNS) |
| API قطع + timezone تهران | **بدون** پیام VPN (قطع عمومی شبکه؛ هرگز «VPN را روشن کنید» گفته نمی‌شود) |

- کپی همیشه دستور **خاموش کردن** است؛ هرگز «روشن کنید».  
- منبع سیگنال: `GET /api/site/network-advisory` (`cf-ipcountry` و مشابه).  
- بستن پاپ‌آپ تا پایان روز نشست در `sessionStorage` ذخیره می‌شود.

---

## پیش‌سفارش جزوه · Playbook

جریان جدا از خرید جزوهٔ منتشرشده: نویسنده بدون ZIP لیست می‌شود؛ خریدار پیش‌پرداخت می‌کند (اسکرو نزد پلتفرم)؛ بعد از آپلود فایل و تأیید ادمین دسترسی باز می‌شود.

### قواعد قطعی

| موضوع | قاعده |
|--------|--------|
| ثبت | تیک «پیش‌سفارش» کنار ناشناس در `submit.html` → مرحلهٔ ZIP رد می‌شود |
| آزمون | تاریخ‌ساعت شمسی در UI · ذخیره ISO/UTC · موعد تحویل سالم = `exam_at − ۱۰ روز` |
| ویترین | فقط بعد از تأیید ادمین (`preorder_listed`) · کارت/CTA «پیش‌سفارش» نه خرید عادی |
| پول | همان مدل خرید (زرین‌پال / واحد) · تا تحویل `escrow_status=held` · بدون دانلود/مطالعه |
| دیرکرد | از بعد از T−۱۰ تا T−۵: اگر آپلود+تأیید ادمین شود → **۲۰٪ جریمه روی سهم نویسنده** (به پلتفرم) |
| انصراف / ازدست‌رفتن مهلت | عودت کامل همهٔ پیش‌سفارش‌ها + strike اعتبار (۲ بار → تعلیق طبق قانون فعلی) |
| برداشت | بعد از تأیید تحویل: سهم نویسنده → `wallet_held_irt` · قابل برداشت از **۱۰ روز بعد** (`author_release_at`) |
| تبدیل | «جزوه‌های من» → `submit.html?id=…&mode=fulfill` با ZIP+کاور اجباری → `pending_review` |

### وضعیت‌ها

```text
preorder_pending_review  →  (ادمین approve_preorder)
preorder_listed          →  خریداران اسکرو می‌پردازند
  → نویسنده mode=fulfill + ZIP
pending_review           →  (ادمین publish)
published                · اسکرو آزاد · قفل ۱۰روزه نویسنده
  یا preorder_cancelled  · عودت کامل
```

### نقش‌ها

| نقش | کار |
|-----|-----|
| نویسنده | تیک پیش‌سفارش · تاریخ آزمون · تعهد · بدون ZIP · بعداً fulfill یا انصراف |
| خریدار | پیش‌سفارش در فروشگاه · پرداخت · کتابخانه «در انتظار تحویل» تا انتشار |
| ادمین | تأیید لیستینگ · تأیید فایل/آزادسازی اسکرو · عودت دسته‌ای · KPI اسکرو |

### پول و اسکرو

| مرحله | رفتار |
|--------|--------|
| پرداخت پیش‌سفارش | `purchase_kind=preorder` · `escrow_status=held` · کیف نویسنده هنوز شارژ نمی‌شود |
| تأیید فایل (published) | اسکرو → سهم نویسنده به `wallet_held_irt` (+ جریمه ۲۰٪ اگر دیر) · سفیر/جوایز طبق سهم‌بندی |
| ۱۰ روز بعد | `held_released_at` · انتقال به `wallet_balance_irt` (قابل تسویه شبا) |
| عودت | واحد به `wallet_units` برمی‌گردد یا تومان به کیف خریدار (همان الگوی گزارش) |

### API

| اندپوینت | نقش |
|----------|-----|
| ایجاد/PATCH `is_preorder` · `exam_at` · `preorder_commitment_accepted` | نویسنده |
| `POST …/mine/{id}/submit` بدون فایل | صف لیستینگ |
| `POST …/mine/{id}/submit` با ZIP از `preorder_listed` | fulfill |
| `POST …/mine/{id}/cancel-preorder` | انصراف نویسنده |
| `POST …/item/{id}/purchase` روی `preorder_listed` | خریدار اسکرو |
| ادمین `approve_preorder` / `cancel_preorder` / `publish` | عملیات |
| `GET …/library/me` | شامل awaiting_delivery |
| مایگریشن | `139_pamphlet_preorder.sql` |

### دیپلوی پیش‌سفارش

1. مایگریشن `139` روی Postgres لیارا  
2. دیپلوی `backendpy`  
3. استاتیک `bolok_plus/jomhehsara` (`css/js?v=146+`)  
4. بیلد ادمین Flutter  
5. تست: لیستینگ بدون ZIP → تأیید → پیش‌خرید → fulfill → publish → اسکرو/قفل

---

## مسیر خریدار

```text
فروشگاه → جست‌وجو / فیلتر → item.html
  → پیش‌نمایش رایگان (سواپ + زوم مدرن، بدون نوار اسلایدر قدیمی)
  → خرید زرین‌پال  یا  پرداخت با واحد کیف
  → payment.html → confirm API
  → کتابخانه / read.html · دانلود با واترمارک موبایل

پیش‌سفارش: کارت ویژه → پرداخت اسکرو → کتابخانه «در انتظار تحویل»
  → بعد از تأیید فایل: دانلود/مطالعه مثل خرید عادی
```

### پیش‌نمایش رایگان

| کل صفحات | صفحات رایگان |
|----------|--------------|
| &lt; ۶ | ۱ |
| ۶–۱۰ | ۳ |
| ≥ ۱۱ | ۵ |

`GET /api/site/pamphlets/item/{id}/preview` — فقط جزوهٔ `published`.

### خرید

`POST /api/site/pamphlets/item/{id}/purchase`

| روش | رفتار |
|-----|--------|
| `pay_with=zarinpal` | مبلغ = قیمت لیست · StartPay روی `payment.zarinpal.com` · callback `payment.html?kind=purchase` |
| `pay_with=units` | کسر `unit_count` از `wallet_units` · بدون درگاه |

- `already_owned` اگر قبلاً خریده.  
- نویسنده نیاز به خرید ندارد.  
- دانلود/مطالعه: خریدار verified حتی اگر جزوه موقتاً برای آپدیت از فروشگاه خارج شود (`pending_review`) دسترسی دارد.

### سطح کیفیت (کنار عنوان)

مقیاس ادمین: **A+++ · A++ · A+ · A · B · C · D · F**  
پیش‌فرض همه: **B · سالم و درست**  
روی `item` به‌جای پوستر کاور، کارت سطح نشان داده می‌شود. کاور در کارت‌های فروشگاه/مشابه است.

### گزارش تخلف / خطا

دلایل: `duplicate` · `copyright` · `scientific` · `typo`  

**فقط خریدار غیرمالک** (UI + API). نویسنده و مهمان/غیرخریدار نمی‌توانند گزارش بگذارند. `purchase_id` اجباری است.

### نظرات

فقط خریدار (یا در UI نویسنده برای مدیریت). درج `pending` → تأیید نویسنده → عمومی `approved`.

---

## مسیر نویسنده

```text
login → پروفایل کامل
  → ثبت عادی: submit.html (اطلاعات → ZIP+کاور → تعهد)
  → pending_review → (اختیاری needs_revision / آماده‌سازی)
  → ready_to_publish → confirm-publish → published
  → گواهی (verify.html)

پیش‌سفارش:
  تیک پیش‌سفارش کنار ناشناس → پرش از ZIP
  → تاریخ‌ساعت آزمون شمسی + تعهد
  → preorder_pending_review → تأیید ادمین → ویترین
  → جزوه‌های من: ⬆ fulfill (ZIP+کاور) یا ⊘ انصراف/عودت

آپدیت بعد از published یا rejected:
  جزوه‌های من → ↻ آپدیت جزوه
  → submit.html?id=…&mode=update
  → ZIP جدید اجباری · کاور قبلی قابل نگه‌داشتن
  → pending_review · خروج موقت از فروشگاه
  → ادمین با بج «آپدیت نویسنده» دوباره داوری می‌کند
```

### سه مرحلهٔ `submit.html`

1. **اطلاعات** — رشته، درس، محتویات، typed/handwritten، پوشش، سختی، ترم، استاد، نویسنده، واحد/قیمت یا رایگان، ناشناس، **پیش‌سفارش**  
2. **عنوان و فایل** — در حالت عادی: کاور + ZIP؛ در پیش‌سفارش لیستینگ: فقط متن (ZIP در `mode=fulfill`)  
3. **تعهد** — حق نشر + disclaimer سلامت (+ تعهد پیش‌سفارش و تاریخ آزمون) → `POST …/submit`

### داخل ZIP

حداقل یک PDF **عکس‌محور** (ترجیحاً نام استاندارد). اختیاری: رضایت استاد، پاسخنامه، Word، پیوست.  
کاور فروشگاه جدا از ZIP است. آموزش: `learn.html?hub=teach#raster-pdf` (PDF24).

### نام فایل PDF داخل ZIP

```text
bolok{واحد}_{درس‌انگلیسی}_{استاد}.pdf
مثال: bolok1_azimeni2_bolori.pdf
```

### وضعیت‌ها

```text
draft → pending_review ⇄ needs_revision
              ↓
   pending_payment → in_preparation → awaiting_author_approval
              ↓
        ready_to_publish → published
              ↓ (آپدیت نویسنده)
        pending_review → … → published
rejected → (آپدیت) → pending_review
```

| فلگ API | معنی |
|---------|------|
| `can_edit` | draft / pending_review / needs_revision / pending_payment |
| `can_update` | **published** یا **rejected** → دکمه آپدیت |
| `can_delete` | فقط پیش از انتشار نهایی در وضعیت‌های قابل حذف |
| `is_author_resubmit` / `was_edited` | صف ادمین: برچسب «آپدیت نویسنده» |

جزوهٔ منتشرشده را نویسنده حذف نمی‌کند. توقف فروش از ادمین/پشتیبانی است.

---

## داشبورد (`account.html`)

تب‌ها: **overview · shop · library · mine · services · certs · wallet · tickets · profile**

- **چیپ هدر:** موجودی تومان قابل تسویه + واحد خرید  
- **mine:** جدول کد/عنوان/سطح/دانلود/وضعیت/عملیات (ویرایش · آپدیت · پیام داور · انتشار · حذف) + مدیریت نظرات  
- **wallet:** شارژ سریع · پکیج واحد · تسویه شبا (حداقل ۵۰۰٬۰۰۰ تومان · کارمزد ۵٬۰۰۰)  
- **سفیر:** `login.html?ref=CODE` · سهم ۱۰٪ تا ۳۶۵ روز  

---

## آموزش · راهنما · قوانین (`learn.html`)

| هاب | `?hub=` | محتوا |
|-----|---------|--------|
| آموزش | `teach` | نگارش، Word، PDF24، ZIP، نام فایل |
| راهنما | `help` | خرید، کیف، تسویه |
| قوانین | `rules` | مالی، ناشناس، تخلف |

منبع: `guide/learn-curriculum.json`. `guide.html` → ریدایرکت به `learn.html`.

---

## قیمت جزوه (لیست واحدی)

`UNIT_TIER_PRICES_IRT` · `GET /api/site/pamphlets/meta` → `unit_pricing`

| واحد | تومان |
|------|--------|
| ۱ | ۹۹٬۰۰۰ |
| ۲ (پیش‌فرض) | ۱۹۹٬۰۰۰ |
| ۳ | ۲۹۹٬۰۰۰ |
| ۴ | ۳۹۹٬۰۰۰ |
| رایگان | ۰ |

داور می‌تواند واحد/قیمت را قفل کند (`price_locked`).

---

## پکیج شارژ واحد

`UNIT_PACKAGES` · `POST …/wallet/units/packages/{sku}/pay`

| SKU | واحد | تومان |
|-----|------|--------|
| `charge_99` | ۲ | ۹۹٬۰۰۰ |
| `charge_199` | ۴ | ۱۹۹٬۰۰۰ |
| `charge_399` | ۸ | ۳۹۹٬۰۰۰ |
| `charge_699` | ۱۴ | ۶۹۹٬۰۰۰ |
| `charge_999` | ۲۰ | ۹۹۹٬۰۰۰ |
| `units_6` | ۶ | ۲۹۹٬۰۰۰ |
| `units_12` | ۱۲ | ۵۹۹٬۰۰۰ |

موجودی قابل خرید برگشت به درآمد/تسویه ندارد؛ فقط مصرف در خرید جزوه.

> «لینک فروش محصول» پنل زرین‌پال جایگزین چک‌اوت سایت **نیست**.

---

## سهم فروش (۴۰ / ۴۰ / ۱۰ / ۱۰)

| سهم | ٪ |
|-----|---|
| نویسنده | ۴۰ |
| پلتفرم | ۴۰ (+ سهم سفیر اگر معرف معتبر نباشد) |
| سفیر | ۱۰ (تا ۳۶۵ روز) |
| صندوق جوایز | ۱۰ |

---

## زرین‌پال · شاپرک (عملیاتی)

```text
bolokapp.ir → Merchant API request
  → https://payment.zarinpal.com/pg/StartPay/{authority}
  → bolokapp.ir/jomhehsara/payment.html?kind=…
  → confirm API
```

| env لیارا | مقدار |
|-----------|--------|
| `ZARINPAL_ENABLED` | `true` |
| `ZARINPAL_MERCHANT_ID` | UUID کامل ۳۶ کاراکتر |
| `ZARINPAL_PAYMENT_PAGE_BASE` | `https://payment.zarinpal.com` |
| `ZARINPAL_ALLOW_SANDBOX` | `false` (لایو) |
| کالبک جزوه | `https://bolokapp.ir/jomhehsara/payment.html?kind=purchase\|units\|service` |
| `SITE_PUBLIC_URL` | `https://bolokapp.ir` |

- `payment.bolokapp.ir` فقط برای personalLink پنل است؛ StartPay مرچنت آنجا ۴۰۴ می‌دهد.  
- کد `-10`: IP خروجی لیارا را در تنظیمات فنی زرین‌پال ثبت کن.  
- کالبک هرگز دامنهٔ API (`iraniplanner.ir`) نباشد.

---

## ادمین (هماهنگ با سایت)

صفحه: `frontendadmin` · `pamphlet_marketplace_admin_screen.dart` · نقش‌ها: `site_manager` / `support_admin` / `pamphlet_editor`

### KPI (قابل‌ضربه)

| کاشی | پرش |
|------|-----|
| صف بررسی فایل | فیلتر `pending_review` |
| لیستینگ پیش‌سفارش | `preorder_pending_review` |
| ویترین پیش‌سفارش | `preorder_listed` |
| اسکرو نگه‌داشته | تب فروش · فیلتر پیش‌سفارش |
| تسویه / تیکت / گزارش / فروش | تب مربوط |

بج «اسکرو · قفل Nروزه» وقتی پیش‌سفارش فعال است.

### اکشن‌های بررسی

| وضعیت | اکشن |
|--------|------|
| `preorder_pending_review` | تأیید لیستینگ (`approve_preorder`) / رد — بدون اجبار ZIP |
| `pending_review` + پیش‌سفارش | تأیید فایل و آزادسازی اسکرو (`publish`) / عودت (`cancel_preorder`) |
| `pending_review` عادی | چک‌لیست · کیفیت A+++…F · قفل واحد · طلایی · publish / needs_revision / reject |
| ویترین/در حال بررسی پیش‌سفارش | عودت دسته‌ای خریداران |

### فروش و تسویه

- تب فروش: بج پیش‌سفارش / اسکرو نگه‌داشته / قفل تا تاریخ / عودت‌شده / جریمه ۲۰٪  
- فیلتر: همه · پیش‌سفارش/اسکرو · خرید عادی  
- تسویه: فقط از `wallet_balance_irt`؛ سهم پیش‌سفارش تا ۱۰ روز در `wallet_held`  

جزئیات پنل: [`../../frontendadmin/README.md`](../../frontendadmin/README.md)

مایگریشن‌های مرتبط: پیش‌سفارش (`139`) · کیفیت (`138`) · نظرات (`137`) · واحد (`136`)

---

## قوانین محصول (خلاصه)

- ارسال برای داوری **رایگان** است؛ قیمت نهایی را داور قفل می‌کند.  
- فروش **ناشناس** در ویترین ممکن است؛ هویت برای داوری/ادمین می‌ماند.  
- جزوه ≠ پروتکل درمان؛ بدون داده بیمار.  
- PDF باید **عکس‌محور** باشد (متن زنده قابل کپی رد می‌شود).  
- گزارش تخلف تأییدشده: استرداد مناسب خرید + جریمه + strike (۲ → تعلیق).  
- نظرات فقط خریدار؛ عمومی بعد از تأیید نویسنده.  
- پیش‌سفارش: اسکرو تا تحویل · جریمه ۲۰٪ دیرکرد · عودت کامل در انصراف/ازدست‌رفتن مهلت · قفل برداشت ۱۰روزه.

---

## چک‌لیست دیپلوی بعد از تغییر

1. مایگریشن/بک‌اند روی `backendpy` (برای پیش‌سفارش: `139_pamphlet_preorder.sql`)  
2. استاتیک `bolok_plus` (شامل `jomhehsara/` با کش `?v=146+`)  
3. بیلد ادمین (KPI / اسکرو / شیت لیستینگ)  
4. تست: فروشگاه · خرید عادی · لیستینگ پیش‌سفارش · پیش‌خرید اسکرو · fulfill · publish · عودت · پاپ‌آپ VPN · گزارش فقط خریدار
