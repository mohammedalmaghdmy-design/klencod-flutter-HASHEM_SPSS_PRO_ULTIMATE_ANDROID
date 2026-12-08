# HASHEM SPSS PRO ULTIMATE — Android / Flutter

هذه حزمة مشروع Flutter أولية متقدمة لتشغيل واجهة إحصائية محلية داخل Android WebView.

## المحتويات
- `lib/main.dart`: غلاف Flutter وتهيئة WebView.
- `assets/web/index.html`: واجهة ULTIMATE ومحرك التحليلات المحلي.
- `assets/web/original_source.html`: نسخة المصدر الأصلي كما استلمناها، محفوظة للرجوع.
- `android/`: إعداد Android الأساسي.

## التحليلات الموجودة في واجهة HTML
- Descriptive Statistics وFrequencies.
- Pearson وSpearman Correlation.
- Simple Linear Regression (الوصفية الأساسية؛ لا يتضمن اختبار F للانحدار أو فترات الثقة).
- One-Sample وIndependent وPaired T-Tests.
- One-Way ANOVA.
- Mann–Whitney U وWilcoxon Signed-Rank وKruskal–Wallis (تقريبات طبيعية؛ بعض تصحيحات التعادل غير مطبقة).
- Crosstabs + Pearson Chi-Square.
- Chi-Square Goodness of Fit بافتراض تساوي التكرارات المتوقعة.
- Cronbach's Alpha للمتغيرين المحددين فقط (ليس بديلاً عن تحليل مقياس متعدد البنود).
- رسوم Histogram وBar وLine وScatter وBoxplot وPie.
- Data View وVariable View وTransform، واستيراد/تصدير CSV وحفظ/فتح JSON محلياً.

## ملاحظات مهمة عن الجودة
- هذه نسخة تطويرية وليست برنامجاً مكافئاً بالكامل لـ IBM SPSS.
- لا تدعم ملفات SPSS SAV حالياً.
- اختبارات Mann–Whitney وWilcoxon وKruskal–Wallis تستخدم تقريباً طبيعياً ولا تطبق كل تصحيحات التعادل؛ يجب الحذر في العينات الصغيرة.
- الانحدار لا يعرض حالياً جدول ANOVA للانحدار أو فترات الثقة.
- اختبار Cronbach's Alpha الحالي يقتصر على متغيرين مختارين، لذلك يلزم تطويره إلى اختيار مجموعة عناصر قبل استخدامه في دراسة فعلية.
- استيراد الملفات وتنزيلها عبر WebView قد يختلف حسب إصدار Android/Plugin، ويجب اختباره داخل Klencod وعلى الهاتف.
- لم يتم بناء APK في بيئة الإنشاء الحالية، ولم يتم اختباره على هاتف فعلي. لا تعتبر ZIP APK جاهزاً للتثبيت.

## البناء
1. استورد ZIP في Klencod IDE.
2. افتح المشروع وانتظر حل اعتماديات Flutter.
3. نفّذ `flutter pub get` إن طلبت البيئة ذلك.
4. ابنِ APK من خيار Build APK / Android APK في Klencod.
5. ثبّت APK واختبر استيراد CSV، تنزيل التقارير، حفظ JSON، والتحليلات.

إذا كانت Klencod لا تولّد ملفات Android Gradle الناقصة تلقائياً، أنشئ مشروع Flutter جديداً فارغاً من داخل IDE ثم انسخ `lib/` و`assets/` و`pubspec.yaml` إليه.
