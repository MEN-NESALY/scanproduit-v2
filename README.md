# ScanProduit — تطبيق أندرويد

## الطريقة 1: بناء APK على GitHub (بدون تثبيت أي برنامج)
1. أنشئ مستودعاً جديداً على github.com وارفع محتوى هذا المجلد كاملاً (مع المجلد المخفي `.github`).
2. افتح تبويب **Actions** ← **Build APK** ← **Run workflow**.
3. بعد دقائق، نزّل الملف `ScanProduit-APK` من أسفل صفحة التشغيل، وفكّ ضغطه للحصول على `app-debug.apk`.
4. انقله إلى هاتفك وثبّته (فعّل «التثبيت من مصادر غير معروفة» عند الطلب).

## الطريقة 2: Android Studio
```
npm install
npx cap sync android
npx cap open android
```
ثم Build ← Build APK(s).

## تعديل التطبيق لاحقاً
عدّل `www/index.html` ثم نفّذ `npx cap sync android` وأعد البناء.

ملاحظة: الـ APK هنا من نوع debug للاستعمال الشخصي. للنشر على Google Play يلزم توقيع release.
