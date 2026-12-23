========================================================================
دليل بناء وتثبيت نسخة الأندرويد (APK و AAB) — Year 7 Term 1 Math
إعداد: أ. هشام المصري — Smart School
(تشمل جميع إصلاحات الرسوم الهندسية والزوايا والتوازي والتعامد)
========================================================================

[الطريقة الأولى — بناء APK و AAB تلقائياً عبر GitHub Actions (بدون Android Studio)]
1. أنشئ مستودعاً على GitHub (أو ارفع هذه الملفات إلى مستودعك الحالي) مع التأكد من رفع مجلد `.github` المخفي.
2. افتح تبويب Actions ← اختر "Build Android App (APK & AAB)" (سيبدأ تلقائياً عند الرفع).
3. بعد 3–4 دقائق ستجد ملفين جاهزين للتحميل في أسفل صفحة التشغيل (Artifacts):
   - Year7-Term1-Math-Android-APK : يحتوي على `Year7_Term1_Math_Android.apk` جاهز للتثبيت المباشر على أي هاتف أندرويد ويعمل بدون إنترنت وبأيقونة Smart School.
   - Year7-Term1-Math-Android-AAB : يحتوي على `Year7_Term1_Math_PlayStore.aab` جاهز للتوقيع والرفع على متجر Google Play.

[الطريقة الثانية — البناء المحلي عبر Android Studio]
1. فك الضغط وافتح Terminal داخل المجلد.
2. نفّذ الأوامر:
   npm install
   npx cap add android
   npx cap sync android
   npx cap open android
3. من Android Studio اختر Build ← Build APK(s) أو Generate Signed Bundle / APK.
