<div dir="rtl">

<div align="center">

[🇬🇧 English](README.md) | 🇮🇷 **فارسی**

# nomoreidea

**سورس [nomoreidea.ir](https://nomoreidea.ir) — سایت شخصی و دفترچه آزمایشگاه مهبد بمانی‌چم**
مهندسی برق (گرایش کنترل) · دانشگاه صنعتی امیرکبیر، تهران

[![Live](https://img.shields.io/badge/live-nomoreidea.ir-3b82f6?style=for-the-badge)](https://nomoreidea.ir/)
[![License: MIT](https://img.shields.io/badge/license-MIT-lightgrey?style=for-the-badge)](LICENSE)
[![Quality audit](https://img.shields.io/github/actions/workflow/status/Mahbodbe/nomoreidea/quality.yml?branch=main&label=quality%20audit&style=for-the-badge)](https://github.com/Mahbodbe/nomoreidea/actions/workflows/quality.yml)

</div>

---

## این ریپو چیه؟

یه پورتفولیوی استاتیک، دست‌ساز و دوزبانه (EN / فارسی). بدون فریم‌ورک، بدون باندلر، بدون ردیاب، بدون عکس استوک و بدون عدد ساختگی؛ هر کارت پروژه از یه ریپوی واقعی میاد که می‌تونی بازش کنی.

سایت به شکل دیتاشیت یه قطعهٔ خیالی به اسم **MB-1384** (پین‌اوت، مشخصات، یادداشت‌ها، لاگ آزمایشگاه) طراحی شده، نه قالب همیشگیِ «هیرو ← سه کارت ← CTA».

| نما | مسیر | توضیح |
|---|---|---|
| دیتاشیت آزمایشگاه | [`/`](https://nomoreidea.ir/) · [`/lab/`](https://nomoreidea.ir/lab/) | دیتاشیت تعاملی MB-1384 و دفترچه آزمایشگاه |
| نمای میز کار | [`/classic/`](https://nomoreidea.ir/classic/) | میز کار تیرهٔ مات با اسیلوسکوپ زنده |
| فارسی | `/fa/`، `/fa/lab/`، `/classic/fa/` | آینهٔ کامل RTL همهٔ صفحه‌ها |

## امکانات

- **ایندکس زندهٔ پروژه‌ها.** بخش پروژه‌ها به گیت‌هاب وصله. ریپوی جدید push کنی، کارتش خودکار با خلاصه‌ای از README همون ریپو ساخته میشه.
- **چهار تم.** Cobalt Night (پیش‌فرض)، Paper، CRT و Ember. با دکمهٔ `◑` یا کلید `T` عوض میشه. انتخاب اعتبارسنجی و ذخیره میشه و `theme-color` / `color-scheme` قبل از اولین رندر ست میشن تا فلاش نداشته باشیم.
- **کاملاً دوزبانه.** انگلیسی و فارسی با RTL واقعی (کلید `L` یا دکمهٔ زبان).
- **کامند پالت.** `Ctrl+K` / `⌘K` برای پرش به بخش‌ها، ریپوها، تم و زبان.
- **ترمینال تعاملی.** کلید `~` با دستورهای `ls`، `cat <repo>`، `stats`، `theme`، `goto` و غیره.
- **فیلتر و مرتب‌سازی.** جستجو با `/`، چیپ موضوعی، مرتب‌سازی بر اساس تاریخ پوش / ستاره / نام.
- **کیبورد-محور.** نقشهٔ میانبرها زیر `?`، اسکرول-اسپای و احترام به reduced-motion.
- **دانلود رزومه** (PDF فارسی و انگلیسی در [`resume/`](resume/)).
- **قابل نصب.** وب‌مانیفست، فاویکون، تصویر Open Graph، `sitemap.xml` و `robots.txt`.

## ایندکس چطور تازه می‌مونه؟

1. **همگام‌سازی شبانه.** [`sync-projects.yml`](.github/workflows/sync-projects.yml) اسکریپت [`tools/sync_projects.py`](tools/sync_projects.py) رو اجرا می‌کنه که `data/projects.json` (لیست ریپوها و خلاصهٔ READMEها) رو بازتولید و کامیت می‌کنه.
2. **اول اسنپ‌شات.** صفحه از اسنپ‌شات کامیت‌شده رندر میشه؛ پس حتی اگه گیت‌هاب در دسترس نباشه یا rate-limit بشه، ایندکس هیچ‌وقت خالی نمیشه.
3. **خلاصهٔ تنبل + کش.** متن اضافهٔ کارت‌ها فقط وقتی به دید برسن با `IntersectionObserver` گرفته و در `localStorage` کش میشه.

سنجاق یا مخفی کردن ریپوها از [`content/site.json`](content/site.json).

## استک فناوری

```
HTML5 · CSS3 (متغیرهای سفارشی، رنگ OKLCH، Grid)
جاوااسکریپت خالص ES2020 — بدون فریم‌ورک، بدون Build Step در زمان اجرا، بدون ردیاب
Python 3 (فقط stdlib) برای ساخت محتوا و همگام‌سازی گیت‌هاب
GitHub Actions (سینک شبانه، آدیت کیفیت) · GitHub Pages برای هاست
```

## ساختار مخزن

```
nomoreidea/
├── content/                 # منبع حقیقت همهٔ متن‌ها
│   ├── en.json  fa.json     #   رشته‌های UI (EN / FA)
│   ├── projects.json        #   صفحه‌های پروژه‌های شاخص
│   └── site.json            #   ریپوهای سنجاق‌شده / مخفی
├── src/template.html        # اسکلت صفحه
├── tools/
│   ├── build.py             # محتوا + تمپلیت ← صفحه‌های تولیدشده
│   ├── sync_projects.py     # گیت‌هاب ← data/projects.json
│   ├── audit.py             # آدیت ریسپانسیو و کنتراست با headless Chromium
│   └── audit-ci.py          # نسخهٔ CI
├── css/  tokens.css site.css
├── js/   app.js data.js i18n.en.js i18n.fa.js site-config.js
├── data/projects.json       # اسنپ‌شات تولیدشده (شبانه خودکار کامیت میشه)
├── images/  fonts/  icons/  resume/
├── index.html  lab/  classic/  fa/  404.html  sitemap.xml   # تولیدشده
└── .github/workflows/       # quality.yml · sync-projects.yml
```

> **صفحه‌ها تولیدی‌ان.** `index.html`، `fa/`، `lab/`، `classic/`، `projects/` و `sitemap.xml` رو دستی ادیت نکن. `content/*` یا `src/template.html` رو عوض کن و دوباره بیلد بگیر.

## اجرای لوکال

```bash
git clone https://github.com/Mahbodbe/nomoreidea.git
cd nomoreidea

python tools/sync_projects.py   # اختیاری: تازه‌سازی data/projects.json (از GitHub API)
python tools/build.py           # بازتولید همهٔ صفحه‌ها

python -m http.server 8000      # بعد باز کن http://127.0.0.1:8000
```

## گیت کیفیت

[`tools/audit.py`](tools/audit.py) با headless Chromium و پروتکل CDP هر صفحه رو در شش عرض (۳۲۰ تا ۱۹۲۰ پیکسل) لود می‌کنه و روی این موارد fail میشه:

- اسکرول افقی در هر ویوپورت
- تارگت لمسی کوچکتر از ۴۴×۴۴ پیکسل
- شکستن متن کلیک‌شونده به دو خط
- خطای کنتراست WCAG AA روی نودهای متنی

```bash
pip install websockets
python tools/audit.py http://127.0.0.1:8000/index.html
```

همین چک روی هر push و pull request در CI هم اجرا میشه ([`quality.yml`](.github/workflows/quality.yml)).

## نکات طراحی

- **توکن‌های قفل‌شده.** هر رنگ و فونت از متغیرهای CSS نام‌دار در `css/tokens.css` میاد؛ هیچ hex سرگردونی در `site.css` نیست.
- **محتوای صادقانه.** آمار ساختگی نداریم و داده‌های ریپو از GitHub API میاد.
- **بدون کروم فیک.** نه نوار مرورگر فیک، نه قاب گوشی، نه پنجرهٔ IDE؛ اسکرین‌شات‌ها واقعی و داخل `<figure>` هستن.
- **دسترسی‌پذیری.** حلقهٔ فوکوس مرئی، ناوبری کامل با کیبورد، پشتیبانی reduced-motion.

## مجوز

[MIT](LICENSE). اگه سیستم طراحی به دردت خورد آزادانه ازش استفاده کن. یه ⭐ هم همیشه خوشحالم می‌کنه.

<div align="center">

ساخته [مهبد بمانی‌چم](https://github.com/Mahbodbe) · تهران · ۱۴۰۵
[nomoreidea.ir](https://nomoreidea.ir) · [LinkedIn](https://www.linkedin.com/in/mahbod-bemanicham-048b252ab) · [تلگرام](https://t.me/Mb_Mb84) · [ایمیل](mailto:mahbod2023@gmail.com)

</div>

</div>
