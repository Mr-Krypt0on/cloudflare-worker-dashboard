# Cloudflare Worker Dashboard (cloudflare-worker-dashboard)
داشبورد دوتابی برای مشاهدهٔ تحلیل ترافیک شبیه‌سازی‌شده و تولید اسنیپت‌های آمادهٔ Cloudflare Worker.

## معرفی
این داشبورد دو تب دارد: تب Analytics با کارت‌های آماری، دکمهٔ شبیه‌سازی ساعت بعد و جدول لاگ‌های درخواست، و تب Worker Snippets که با چند گزینهٔ قابل ویرایش، کد جاوااسکریپت آماده برای الگوهای رایج Worker تولید می‌کند. تمام داده‌ها به‌صورت محلی در مرورگر ساخته می‌شوند و هیچ اتصال واقعی به Cloudflare وجود ندارد. کد تولیدشده فقط یک قالب شروع است و پیش از استقرار در محیط واقعی باید بازبینی و تست شود.

## ویژگی‌ها
- دو تب مجزا با ناوبری accessible برای تحلیل ترافیک و تولید کد Worker
- کارت‌های آماری: درخواست‌های امروز، تعداد خطا با نرخ درصدی، تأخیر p50 و p95
- دکمهٔ Simulate next hour برای جهش واقع‌گرایانهٔ اعداد و افزودن لاگ‌های تازه
- جدول لاگ‌های درخواست با زمان، مسیر، کد وضعیت رنگی و مدت پاسخ
- سه قالب آمادهٔ کد: CORS Proxy، Echo Request و Redirect Map با گزینه‌های قابل ویرایش
- دکمهٔ کپی با روش جایگزین برای مرورگرهای فاقد Clipboard API
- یادآوری واضح در رابط کاربری مبنی بر شبیه‌سازی محلی داده‌ها

## اجرای محلی
فایل `index.html` را باز کنید — بدون نیاز به نصب، سرور یا هیچ وابستگی‌ای.

## انتشار روی GitHub Pages
1. یک ریپوی جدید با نام `cloudflare-worker-dashboard` بسازید و فایل‌های این پوشه را آپلود کنید
2. در Settings بخش Pages، گزینه «Deploy from a branch» با Branch = main و پوشه / (root) را انتخاب کنید
3. بعد از یکی دو دقیقه سایت روی این آدرس فعال می‌شود: `https://<username>.github.io/cloudflare-worker-dashboard/`

## ساخت Release
در تب Releases یک Release با تگ `v1.0.0` بسازید و هر سه فایل پوشه `release-assets/` را ضمیمه کنید:
- `cloudflare-worker-dashboard-launcher.exe` : اجراکننده ویندوز
- `cloudflare-worker-dashboard-portable.zip` : نسخه پرتابل
- `cloudflare-worker-dashboard-launcher-source.zip` : سورس اجراکننده

## ساختار پروژه
```
index.html
README.md
LICENSE
start.bat
launcher/launcher.c
release-assets/
```

## لایسنس
این پروژه تحت لایسنس MIT منتشر شده است (فایل LICENSE).
