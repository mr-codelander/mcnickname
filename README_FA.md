# MW Offline Nickname

ماد کلاینتی Fabric با دکمه اختصاصی در منوی اصلی Minecraft. با کلیک روی `MW Nickname` پنجره تنظیمات باز می‌شود و می‌توان نام مستعار محلی و وضعیت HUD را تغییر داد.

## نسخه‌ها

- Minecraft Java 1.20.1 — Fabric — Java 17
- Minecraft Java 1.17.1 — Fabric — Java 16 برای اجرای بازی؛ سورس در GitHub Actions با JDK 17 کامپایل می‌شود و خروجی bytecode برای Java 16 تنظیم شده است.

## قابلیت‌ها

- دکمه `MW Nickname` در منوی اصلی بازی
- پنجره گرافیکی تنظیم نام مستعار
- اعتبارسنجی نام: 1 تا 16 حرف انگلیسی، عدد یا `_`
- ذخیره خودکار در `config/mw-offline-nickname.properties`
- نمایش HUD محلی با رنگ فیروزه‌ای
- کلید `N` برای روشن/خاموش کردن HUD
- تنظیمات در اجرای بعدی حفظ می‌شوند

## نکته درباره هویت حساب

این ماد نام نمایشی محلی را تنظیم می‌کند. نام پروفایل، UUID، فرایند احراز هویت یا هویتی را که سرور دریافت می‌کند تغییر نمی‌دهد. سایر بازیکنان این نام مستعار محلی را نمی‌بینند.

## ساخت با GitHub Actions

1. تمام محتویات این پوشه را در ریشه یک GitHub repository قرار بده.
2. تغییرات را به شاخه `main` یا `master` پوش کن.
3. در GitHub وارد تب **Actions** شو.
4. ورک‌فلو **Build Fabric Mods** را انتخاب کن و در صورت نیاز **Run workflow** را بزن.
5. پس از پایان موفق هر دو job، از بخش **Artifacts** فایل‌های زیر را دریافت کن:
   - `MW-Offline-Nickname-MC-1.20.1`
   - `MW-Offline-Nickname-MC-1.17.1`

هر Artifact شامل JAR کامپایل‌شده همان نسخه است. برای نصب، Fabric Loader و Fabric API متناظر با نسخه Minecraft لازم است.

## ساخت محلی

در پوشه نسخه موردنظر اجرا کن:

```bash
gradle --no-daemon clean build
```

JAR در `build/libs/` قرار می‌گیرد.
