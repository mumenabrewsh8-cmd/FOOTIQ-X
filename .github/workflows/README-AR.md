# FOOTIQ X — مشروع أندرويد (جاهز لـ GitHub Actions)

هذا مشروع Android لتغليف لعبة **FOOTIQ X** الأصلية (مع كامل أنماط اللعب، الحسابات، Supabase، والتحديات) داخل تطبيق أندرويد احترافي بملء الشاشة.

## ما تم تجهيزه وإصلاحه
- الحفاظ على ملف اللعبة الأصلي `app/src/main/assets/index.html` دون أي تعديل أو حذف.
- أيقونة تطبيق احترافية متكيفة (Adaptive Icon) لهواتف أندرويد الحديثة، مع أيقونات PNG بديلة للنسخ الأقدم (Android 6 إلى 7.1).
- شاشة افتتاحية أصلية (Splash Screen) بلون الهوية `#071426`.
- وضع ملء الشاشة الحديث (Immersive Fullscreen) عبر `WindowInsetsControllerCompat`.
- تفعيل `JavaScript` و`DOM Storage` لحفظ التقدم محلياً، مع صلاحية الإنترنت لـ Supabase وخط Alexandria.
- معالجة زر الرجوع في أندرويد وفتح الروابط الخارجية في المتصفح.
- إعداد `.github/workflows/build-apk.yml` باستخدام `gradle/actions/setup-gradle@v4` (Gradle 8.7) وأمر `gradle assembleDebug` — **لا يحتاج إلى ملف `gradlew` ولا `gradle-wrapper.jar`**.
- ترقية `actions/setup-java@v4` إلى `actions/setup-java@v5` لإزالة التحذير.
- إضافة `gradle/wrapper/gradle-wrapper.properties` مضبوطاً على Gradle 8.7.

## ملاحظة حول `gradlew` و`gradle-wrapper.jar`
لم يتم تضمين `gradle-wrapper.jar` في هذه النسخة لأن بيئة التجهيز غير متصلة بالإنترنت. ومع ذلك، فإن ملف `build-apk.yml` يثبّت Gradle 8.7 تلقائياً في GitHub Actions ويبني الـ APK مباشرة بدون الحاجة إليه.

## التحقق والقيود
- تم فحص ملفات XML وYAML وHTML وبنية المشروع.
- لم يتم تشغيل بناء APK فعلي داخل بيئة التجهيز لعدم وجود Android SDK أو Gradle محلياً؛ البناء الفعلي يتم عبر GitHub Actions.
