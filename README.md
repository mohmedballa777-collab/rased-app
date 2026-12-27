# مشروع راصد RASED – جاهز للبناء عبر GitHub Actions

**المطور:** مهندس محمد مصطفى بله  
**الهاتف:** 0118222700  
**البريد الإلكتروني:** Mohmedballa777@gmail.com  
**معرف الحزمة:** `com.future.rased`

## كيف تحصل على ملف APK تلقائياً عبر GitHub (بدون Android Studio)
1. فك الضغط عن ملف `rased_android_project.zip`.
2. افتح موقع **GitHub** وسجّل الدخول، ثم أنشئ مستودعاً جديداً (**New repository**) باسم `rased-app`.
3. اضغط **uploading an existing file** وارفع **جميع الملفات والمجلدات** الموجودة داخل الحزمة (تأكد من وجود مجلد `.github/workflows/build-apk.yml` ومجلد `www`).
4. بعد الضغط على **Commit changes**، اذهب إلى تبويب **Actions** أعلى المستودع.
5. ستجد عملية باسم **Build RASED Android APK** تعمل تلقائياً (تستغرق عادةً 3–5 دقائق).
6. بعد ظهور العلامة الخضراء ✅، اضغط عليها ثم نزّل الملف **`RASED-debug-apk`** من قسم **Artifacts**؛ ستجد بداخله **`app-debug.apk`** جاهزاً للتثبيت على هاتف Android.

## لنشر التطبيق كرابط ويب مباشر (GitHub Pages)
1. داخل المستودع اذهب إلى **Settings ← Pages**.
2. اختر فرع `main` ومجلد `/www` ثم اضغط **Save**.
3. خلال دقيقة ستحصل على رابط HTTPS شغال يمكنك فتحه من أي هاتف.
