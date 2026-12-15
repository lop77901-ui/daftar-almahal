# دفتر المحل: مشروع تحويل إلى APK

## الطريقة 1: بدون Android Studio (بناء سحابي على GitHub)
1. أنشئ مستودعاً خاصاً (Private) على GitHub وارفع محتويات هذا المجلد إليه.
2. افتح تبويب Actions ثم Build APK ثم Run workflow (أو ينبني تلقائياً مع أول رفع).
3. بعد 5 إلى 10 دقائق نزّل `daftar-almahal-apk` من نهاية صفحة التشغيل. بداخله `app-debug.apk`.
4. انقله للموبايل وثبّته (اسمح بالتثبيت من مصدر غير معروف).

## الطريقة 2: على جهازك (Node 20 و JDK 17 و Android Studio)
    npm install
    npx cap add android
    # أضف في android/app/src/main/AndroidManifest.xml قبل <application>:
    #   <uses-permission android:name="android.permission.CAMERA" />
    #   <uses-permission android:name="android.permission.VIBRATE" />
    npx cap sync android
    npx cap open android      # ثم Build > Build APK

## تعديل التطبيق
غيّر `www/index.html` فقط ثم ابنِ من جديد (`npx cap sync android`).

## للبيع للزبائن
نسخة debug تصلح للتجربة. للتوزيع وقّع نسخة release بمفتاحك الخاص:
Build > Generate Signed Bundle / APK، واحتفظ بملف المفتاح وكلمته، فإذا ضاعا لا تتحدث التطبيقات المثبتة.
