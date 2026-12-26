# مصاريفي AI | Masareefy AI (Android 0.4)

مشروع تجريبي أصلي مخصص لهاتف Nothing Phone (2a) بمعمارية ARM64. الواجهة بالعربية والعملة ريال سعودي. لا توجد صلاحية INTERNET في Manifest ولا أي API خارجي.

## 1. تشغيل التطبيق (بعد بناء APK)

1. ثبّت APK وافتح التطبيق. من الإعدادات فعّل استقبال الرسائل وامنح صلاحية SMS والإشعارات.
2. إذا لم يكن اسم المرسل ضمن القائمة المعروفة، أضفه حرفياً في الإعدادات.
3. عند وصول عملية شراء مطابقة، تُحفظ فوراً وتظهر في «بانتظار المراجعة». اضغط الإشعار لتأكيد المكان ونوع المنتجات. لا يجبر التطبيق النظام على فتح نافذة أثناء استخدام تطبيق آخر.
4. يمكن استيراد الرسائل السابقة من الإعدادات بعد منح READ_SMS. أو الصق رسالة شراء واحدة يدوياً إذا لم يسمح النظام بقراءة SMS. لا تلصق OTP.
5. في صفحة المراجعة، يمكن اقتراح مكان وتصنيف سابقين، أو إضافة إحداثيات موقع الهاتف الحالي بإذن مستقل. هذا لا يعني أن الإحداثيات هي موقع عملية الشراء القديمة.
6. في كشف الحساب اختر الفترة والبنك وابحث باسم المكان أو نوع المنتجات أو آخر أربعة أرقام للبطاقة. صدّر Excel (.xlsx) وPDF باستخدام منتقي الملفات. التصدير يضم النتائج الظاهرة وغير المصنفة أيضاً، والملفات المصدرة غير مشفرة.
7. يمكن تفعيل قفل البصمة القوية أو رمز الجهاز من الإعدادات. يعود القفل عند إعادة فتح التطبيق بعد 60 ثانية في الخلفية أو عند بدء عملية التطبيق من جديد.

## 2. ذكاء اصطناعي محلي

يتضمن المشروع مكتبة llama.cpp (b6500) الأصلية المبنية لمعمارية ARM64، بالإضافة إلى كود المصدر، عبر JNI، بمعالجة CPU على ARM64، أربعة threads، ونافذة سياق 2048، وحد أقصى 256 token لكل جواب. يحرر السياق والموديل بعد كل استدعاء لتقليل الذاكرة. لا يحتاج مفتاح API.

حمّل ملف الموديل مرة واحدة من:
https://huggingface.co/ggml-org/Qwen3-1.7B-GGUF/blob/main/Qwen3-1.7B-Q4_K_M.gguf

- اسم الملف: Qwen3-1.7B-Q4_K_M.gguf
- حجم الملف: 1.28 GB تقريباً. اترك مساحة إضافية للاستيراد.
- SHA256: d2387ca2dbfee2ffabce7120d3770dadca0b293052bc2f0e138fdc940d9bc7b5
- لا يضم المشروع أوزان الموديل. من الإعدادات اضغط «استيراد الموديل من الهاتف»، وسيتم نسخ الملف والتحقق من SHA256 قبل استخدامه. استخدم هذا الإصدار المحدد فقط.
- المساعد يتلقى سؤال المستخدم والإحصاءات المحلية المحسوبة، وليس الرسائل الأصلية. الموديل يمكن أن يخطئ؛ أرقام كشف الحساب المحسوبة بالهللات الصحيحة هي المرجع.
- الذاكرة المحلية تعتمد على ربط اسم التاجر بالتصنيف والمكان الذي صححته. التصنيف الثابت للدانوب وهنقرستيشن اقتراح أولي. للمتاجر المجهولة، يقترح الموديل تصنيفاً عند فتح المراجعة إذا كان مثبتاً؛ المستخدم يؤكد الاقتراح. لا توجد إعادة تدريب لأوزان الموديل.
- قبل استيراد الموديل، تظهر ملخصات رقمية محلية فقط. لا يشتغل نموذج لغوي حينها.

## 3. البناء من المصدر

متطلبات: Android Studio حديث، JDK 17 أو 21، Android SDK 35 وBuild Tools 35.0.0. تحتاج اتصال إنترنت أثناء تنزيل تبعيات التطوير، لا أثناء تشغيل التطبيق.

من جذر المشروع:

```bash
./gradlew :app:assembleDebug :app:testDebugUnitTest
```

إذا لم تكن Gradle wrapper موجودة، استعمل Gradle 8.9 محلياً بدلاً من ./gradlew.

البناء الافتراضي يضم المكتبة الأصلية المبنية مسبقاً في app/src/main/jniLibs/arm64-v8a. لإعادة بناء llama.cpp من المصدر، ثبّت NDK 27.2.12479018 وCMake 3.22.1، وتأكد من وجود مجلد app/src/main/cpp/llama.cpp (النسخة b6500). إذا لم يكن موجوداً شغّل tools/fetch-llama.sh.

```bash
./gradlew -PlocalAI=true :app:assembleDebug :app:testDebugUnitTest
```

الناتج: app/build/outputs/apk/debug/app-debug.apk. نسخة debug لتجربة شخصية فقط. للنشر العام يلزم إصدار release موقّع ومراجعة سياسات Google Play المتعلقة بصلاحيات SMS.

## 4. الخصوصية والقيود

- قاعدة Room تعمل فوق SQLCipher. مفتاح قاعدة البيانات عشوائي 256-bit ومغلف بواسطة AES-GCM في Android Keystore. النسخ الاحتياطي التلقائي معطّل؛ لا يوجد استرداد بيانات سحابي. قفل البصمة هو قفل على الواجهة وليس شرطاً لفك مفتاح قاعدة البيانات، حتى تتمكن عملية استقبال SMS من الحفظ في الخلفية.
- لا يحفظ التطبيق أصل الرسالة أو الرصيد أو OTP. يحتفظ بآخر 4 أرقام فقط إن وجدت وباسم التاجر/المستفيد والمبلغ والوقت والتصنيف ورسوم الحوالة. يُسجل النصوص المالية بالصيغة المدعومة فقط من أسماء المرسلين المحددة؛ اسم مرسل SMS وحده ليس إثباتاً لعملية مصرفية.
- Android يفرض قيوداً على RECEIVE_SMS وREAD_SMS؛ يجب أن يسمح مثبت التطبيق بهذه الأذونات المقيدة. قد يحتاج اختبار محلي عبر Android Studio/ADB أو استيراد الرسائل باللصق إن كان هاتفك يرفض الأذونات. قد تتأخر الإشعارات حسب إعدادات النظام.
- تاريخ الرسالة: شراء الراجحي يوم/شهر/سنة؛ حوالة صادرة سنة/شهر/يوم وفق العينة؛ برق سنة-شهر-يوم. إذا تعذر تحليل التاريخ، يستعمل وقت استلام SMS ويظهر تنبيه. يفترض توقيت السعودية.
- التطابق لتجنب التكرار مبني على البنك والنوع والمبلغ والرسوم والتاجر والبطاقة والتاريخ. عمليتان حقيقيتان متطابقتان خلال الدقيقة نفسها قد تُعاملان كتكرار؛ يلزم تأكيد ذلك خلال تجربة فعلية قبل الاعتماد على التطبيق لمطابقة كشف البنك الرسمي.
- الحوالات الصادرة تبقى منفصلة عن المشتريات. يمكنك اختيار «بين حساباتي» لاستثنائها من إجمالي الخارج؛ تظل الرسوم منفصلة. الحوالات الواردة والاسترجاع والسحب النقدي ليست مدعومة في هذه المرحلة.
- الموقع هو إحداثيات الجهاز الحالية فقط، ولا توجد خرائط أو geocoding خارجي. لم ينفذ أخذ الموقع في الخلفية عند وصول كل SMS.
- لا يوجد اتصال حسابات بنكية مباشر أو قراءة تفاصيل منتجات من رسالة البنك، ولا OCR للفواتير أو الصوت أو المزامنة السحابية أو كشف الاشتراكات والتنبؤ المتقدم. هذه وظائف مرحلة لاحقة.
- التقارير تعرض ميزانية شهرية اختيارية وتحذيراً داخل الشاشة عند تجاوزها. لا يوجد إنذار تلقائي لخطر الاحتيال أو قرارات مالية.
- قبل الاعتماد على التطبيق مع المال الحقيقي، اختبر كل صلاحية وتحقق من نتائج كل رسالة ومن شكل PDF وExcel على الهاتف. الأداء الفعلي للموديل على Nothing Phone (2a) غير مؤكد حتى اختبار الجهاز.

## 5. الاختبارات

BankParserTest.kt يضم اختبارات JUnit لصيغ الرسائل السبع؛ تم إخفاء بيانات البطاقة والحسابات والأسماء الشخصية في العينات. 
ParserSmoke.kt اختبار مستقل قابل للتشغيل بكمبايلر Kotlin دون Android SDK عبر tools/run-parser-smoke.sh. النتائج المتوقعة: المشتريات 88.75، الحوالات 3,107.00، الرسوم 1.15، إجمالي الخارج 3,196.90 ريال.

## روابط تقنية

- https://developer.android.com/reference/android/Manifest.permission#RECEIVE_SMS
- https://developer.android.com/guide/components/activities/background-starts
- https://github.com/sqlcipher/sqlcipher-android
- https://github.com/ggml-org/llama.cpp/tree/b6500
- https://huggingface.co/ggml-org/Qwen3-1.7B-GGUF

llama.cpp مرخص MIT (راجع ملف LICENSE الخاص به). تبعيات Android وSQLCipher تخضع لتراخيصها الأصلية. الموديل يُحمّل منفصلاً وفق رخصة مصدره.

## تحديث 0.2.0 — تجربة هاتف Nothing Phone 2a

- محلل الراجحي وبرق الأصلي محفوظ، مع محلل عام لرسائل الخصم والمشتريات والحوالات الصادرة بالريال السعودي، بالعربية والإنجليزية. يدعم أسماء المرسلين الشائعة وقائمة مرسلين إضافيين يحددها المستخدم: `اسم المرسل=اسم البنك` في كل سطر. أسماء المرسلين ليست إثباتاً لهوية البنك. الصيغ الجديدة تختبر برسائل اصطناعية، وليست معتمدة رسمياً من البنوك، وقد تحتاج أمثلة واقعية منقحة.
- يستبعد OTP والحوالات الواردة والرفض والاسترداد، ويرفض المبالغ المتعارضة. لا يقرأ الرسائل من خارج قائمة المرسلين المعروفة/المضافة في الاستيراد التلقائي. تحفظ المعاملات لا النص الخام.
- التحليل المحلي Qwen3 متاح كخيار احتياطي عند لصق رسالة لم يتعرف عليها المحلل، واختيار البنك صراحة. يقارن المقترح بالمبلغ ونوع العملية واسم التاجر الموجود في النص؛ يتطلب تأكيداً قبل الحفظ. لا يشغل الموديل في مستقبِل SMS بالخلفية بسبب وقت التنفيذ والذاكرة؛ تستخدم القواعد هناك. ملف GGUF منفصل كما في الإصدار السابق.
- تحسين اقتراح التصنيف بالقواعد وذاكرة التاجر. عند الموافقة على تذكر المكان والتصنيف في مراجعة سابقة يمكن إكمال العملية التالية للتاجر نفسه تلقائياً. التصنيف بالذكاء المحلي متاح عند المراجعة وفي الإعدادات حتى 30 عملية في الدفعة، ويظل خاضعاً للمراجعة. لا يتم تدريب أوزان النموذج؛ التعلم ذاكرة محلية.
- كشف PDF بحجم A4: ملخص، مبالغ مشتريات وحوالات ورسوم، أشرطة تصنيفات، جدول عربي RTL مع رؤوس متكررة وأرقام صفحات. الحقول الطويلة جداً يمكن اختصارها في PDF؛ Excel يحتفظ بالبيانات. ملف Excel يحسن عرض الأعمدة والتصفية ويحتفظ ببصمة العملية.
- النسخة التجريبية الجديدة ذات معرف مختلف `com.masareefy.ai.v2` حتى يمكن تثبيتها بجانب النسخة القديمة، لأن مفتاح توقيع النسخة القديمة غير متاح. لا تحذف النسخة القديمة. افتحها واختر كل العمليات وكل البنوك وصدّر Excel، ثم استورد الملف في الإعدادات الجديدة قبل استيراد SMS. لا تنقل صلاحيات الجهاز أو مفاتيح التشفير أو الموديل تلقائياً. ملف Excel القديم يسجل الوقت بالدقيقة فقط وقد لا يحتفظ ببصمة العمليات الأصلية.
- التحديثات المتوافقة مستقبلاً تحتاج نفس معرف الحزمة ونفس مفتاح التوقيع؛ يمكن بناء المشروع بتمرير `-PmasareefySigningFile=/path/to/retained-debug.keystore` (مفتاح تجريبي، ليس توقيع إنتاج). المفتاح الخاص ليس ضمن المصدر.

## تحديث 0.3.0 — تقارير بفترة وتصنيفات مخصصة

- في «كشف الحساب» اختر «الفترة» ثم «فترة مخصصة»، وحدد يوم البداية ويوم النهاية. كلا اليومين مشمولان بتوقيت الرياض؛ لا يمكن تصدير فترة معكوسة. تتوفر كذلك اليوم، أمس، آخر 7 أيام، هذا الأسبوع (الأحد إلى السبت)، الأسبوع السابق، هذا الشهر، الشهر السابق، هذا العام، وكل العمليات.
- اضغط «جميع تصنيفات المنتجات» واختر أي عدد من التصنيفات؛ تطبق الشروط مع البنك والبحث والفترة معاً على القائمة والإجماليات وملفات التصدير. لا يضاعف تحديد التصنيف الرئيسي وفرعه العملية نفسها. لإزالة جميع الشروط استخدم «إلغاء جميع عوامل التصفية».
- من الإعدادات > تصنيفات المنتجات أضف تصنيفاً رئيسياً أو اختر تصنيفاً رئيسياً موجوداً لإضافة فرع مثل «سيارة / غسيل». الأسماء الجديدة محفوظة في إعدادات التطبيق الخاصة، وتصنيف كل عملية وذاكرة التاجر في قاعدة SQLCipher الحالية. كما يمكن إضافة تصنيف رئيسي مباشرة من شاشة مراجعة العملية. لا تُغير هذه الميزة التصنيفات السابقة تلقائياً؛ يمكن تعديلها بمراجعة العملية.
- PDF يعرض الفترة المحددة حتى لو لم توجد فيها معاملات، والبنك والتصنيفات والبحث. Excel يضيف ورقة «معايير الكشف» ويحتفظ بورقة كشف الحساب وشكل الاستيراد السابق.
- هذا الإصدار يستخدم نفس معرف حزمة الإصدار 0.2.0 (com.masareefy.ai.v2) ونفس مفتاح التوقيع التجريبي المحفوظ. لا توجد تغييرات في مخطط قاعدة البيانات أو مفاتيح التشفير. ثبّته كتحديث فوق 0.2.0 دون حذف بيانات التطبيق. ينصح بتصدير نسخة Excel لكل العمليات كنسخة احتياطية قبل التحديث. لا يصلح كتحديث مباشر للإصدار 0.1.0 ذي المعرف/المفتاح المختلف.
- اختبار منتصف الليل بتوقيت السعودية، الفترات، التصفية المشتركة، التصنيفات الفرعية، وتصدير معايير التقرير وإعادة الاستيراد ضمن StatementFilterTest.

## تحديث 0.4.0 — المحافظ والتحويلات الداخلية

- صفحة «المحافظ» لإضافة حساب بنكي ومحفظة رقمية ومحفظة نقدية باسم فريد؛ لا حاجة إلى إدخال بيانات اعتماد البنك. يمكن ربط جهة SMS واختيار آخر أربعة أرقام للبطاقة. عند تعدد الحسابات، يحاول التطبيق التطابق الدقيق؛ الحالات الملتبسة تحتاج اختيار المحفظة في المراجعة.
- عند إضافة محفظة أدخل **الرصيد الحالي الحقيقي**، لا رصيد بداية استيراد الرسائل. يحفظ الحساب وقت تسجيل الرصيد؛ تبدأ معادلة الرصيد بعد ذلك الوقت لتجنب خصم عمليات سابقة كانت محتسبة فعلاً. زر «ضبط الرصيد» يعيد تسجيل نقطة الرصيد الحالية دون حذف العمليات. الرصيد المحسوب يعتمد على اكتمال تسجيل الحركات، وليس رصيداً متصلاً بالبنك.
- سجل مصروفاً نقدياً/يدوياً أو إيداعاً أو تحويلاً بين محافظك من زر «عملية». التحويل الداخلي صف واحد مرتبط بمحفظة مصدر ومحفظة وجهة: ينقص المصدر بالمبلغ والرسوم ويزيد الوجهة بالمبلغ، ولا يحتسب أصل المبلغ مصروفاً، ذهاباً وإياباً. الرسوم فقط تضاف إلى المصروفات. معادلة الرصيد لا تحتسب الإيداعات مصروفاً.
- عند وصول رسالة تحويل، افتح مراجعة العملية وحدد المحفظة المصدر والوجهة. إذا ظهر شحن محفظتك في رسالة البنك على هيئة شراء، حوّله في المراجعة إلى «تحويل أو شحن بين محافظي». لا يمكن استنتاج أن كل شراء لدى شركة مالية هو شحن لمحفظة شخصية.
- لو سجلت تحويلك يدوياً قبل وصول رسالة البنك، يبحث التطبيق عن مبلغ مماثل ومصدر مطابق خلال 24 ساعة. يعلق التحويل المشتبه بتكراره ويستثنيه مؤقتاً من إجماليات الرصيد والمصروف ثم يتيح «مطابقة» في المراجعة. للشراء عبر بطاقة الشحن يتطلب الاشتباه أيضاً مطابقة اسم التاجر مع المحفظة الوجهة؛ يمكن أيضاً مطابقة يدوية. تأكد أنه التحويل نفسه قبل الدمج. الدمج ذري داخل Room ويحفظ بصمة رسالة البنك ويحذف صف التحويل اليدوي المكرر ويحتفظ بالوجهة والرسوم (الأكبر من الرسوم المسجلة في الصفين لتجنب التكرار). إذا كان انتقالاً مختلفاً اختر «هذه عملية مختلفة» واحفظ. الرسائل الواردة والأرصدة البنكية لا تستورد تلقائياً؛ سجل الإيداعات الخارجية يدوياً ولا تسجل استلام تحويل داخلي مرة أخرى.
- من «كشف الحساب» حدد محفظة واحدة أو عدة محافظ أو كل المحافظ. يظهر التحويل الداخلي في تقرير المصدر والوجهة، لكن التقرير المجمع لا يكرر الصف، والرسوم تظهر في تقرير المصدر فقط. يمكن دمج فلتر المحفظة بالتصنيفات والفترة والبنك والبحث. PDF وExcel يظهران المحفظة المصدر والوجهة؛ إجماليات الإيداعات منفصلة. ملفات Excel التقارير ليست نسخة احتياطية كاملة من الرصيد أو إعداد المحافظ؛ لا تسترجع روابط المحافظ أو رصيدها الافتتاحي تلقائياً.
- مخطط Room ينتقل من الإصدار 1 إلى 2 عبر ترحيل غير هدّام؛ قاعدة SQLCipher ومفتاح Android Keystore الحاليان محفوظان. التحديث يستخدم com.masareefy.ai.v2 وتوقيع 0.2.0/0.3.0. لا تحذف الإصدار السابق. صدّر كشف Excel احتياطياً قبل التحديث. لم يختبر انتقال قاعدة البيانات المشفرة فعلياً على هاتف.

## تحديث 0.5.0 — الحوالات الواردة

- بطاقة مستقلة في الرئيسية وكشف الحساب تعرض إجمالي الحوالات الواردة، وزر عرض الوارد وزر تسجيل حوالة واردة يدوياً. اختر الحساب المستلم والمبلغ والوصف الاختياري والرسوم إن وجدت. تشمل الفلاتر نوع العملية إضافة إلى الفترة والبنك والمحافظ والتصنيف. يظهر الوارد في PDF وExcel منفصلاً عن المصروفات.
- محلل قواعد للحوالات الواردة وإيداعات بصيغ عربية وإنجليزية واضحة (مثل «حوالة محلية واردة بـSR» و«Credit Transfer Internal»). العينات الجديدة اصطناعية، لا رسائل حقيقية واردة من الراجحي وبرق حتى الآن. لا يقبل رسالة تحتوي رصيداً فقط أو مبلغاً ملتبساً أو حالة غير مكتملة أو رمز تحقق. النصوص غير المدعومة تحتاج تسجيلاً يدوياً؛ وقت الرسالة بديل للتاريخ غير المعروف. الذكاء المحلي الاحتياطي ما زال مخصصاً للمشتريات والصادرة.
- الحوالة الخارجية الواردة تزيد الرصيد المسجل للحساب المستلم بعد وقت ضبط الرصيد، ولا تعد مصروفاً. إذا ظهر تحويل صادر بنفس المبلغ خلال 24 ساعة من حساب آخر مرتبط أو العكس، يعلق التطبيق الصف الجديد للمراجعة. مطابقة الطرفين اختيارية بتأكيد المستخدم؛ يحافظ على بصمتي الرسالتين ويحسب العملية الداخلية مرة واحدة. يجب ربط الحسابين، وتطابق المبلغ، وعدم وجود رسوم على الوارد. لا يحاول استنتاج التحويلات الملتبسة أو مطابقة مبالغ مختلفة تلقائياً. إذا كانت رسالة شحن شراء يجب أولاً تحويلها إلى حوالة داخلية عبر المراجعة. التحقق من الرسائل الفعلية مطلوب.
- ترحيل Room من 2 إلى 3 يضيف رابط سجل الرسالة الواردة لعملية التحويل الصادرة دون حذف البيانات. الصف المربوط لا يظهر ثانية في التقرير. عند حذف التحويل الأصلي يعود الوارد للمراجعة. Excel ليس نسخة احتياطية كاملة من المحافظ وروابط المطابقة. لا يوجد اتصال خارجي أثناء الاستخدام. نفس معرف الحزمة ومفتاح التوقيع التجريبي لنسخ 0.2 إلى 0.4.

## تحديث 0.5.1 — صيغة حوالة واردة فعلية بالعربية

- دعم تفاصيل «عبر:INMA»، «مبلغ:SAR»، «الى:» أو «إلى:»، مع فصل الحساب المستلم عن سطر «من:» الرقمي واختيار اسم المرسل النصي. لا يستنتج البنك المستلم من كود جهة التحويل؛ يُحدد البنك حسب مرسل SMS المرتبط أو اختيار المستخدم عند اللصق. إذا لم يتطابق رقم الحساب المستلم مع محفظة، راجع الارتباط يدوياً.
- تحليل التاريخ ذي السنة القصيرة والشهر غير المصفّر (مثال 26/2/26)، إذا كان التاريخ صالحاً وغير ملتبس؛ إن تعددت التفسيرات، يُستخدم الأقرب بشكل فريد إلى استلام SMS خلال سبعة أيام وإلا يُستخدم وقت الاستلام مع علامة SMS.
- عند إعادة استيراد SMS سبق تسجيله في 0.5.0 من البنك نفسه وبصمة التاريخ السابقة، تُفحص البصمة القديمة لمنع التكرار؛ لا يتم تعديل المعاملات القديمة أو إعادة احتسابها تلقائياً. مطابقة الرسائل التي لصقت سابقاً بأوقات مختلفة ليست مضمونة.
- عينات الاختبارات مبنية على صيغة فعلية قدمها المستخدم، مع استبدال أسماء وأرقام الحسابات في ملفات الاختبار. ما زلنا بحاجة إلى عينة من برق للتحقق من الصيغة الواردة الخاصة به. التحديث لا يغير مخطط قاعدة البيانات.

## تحديث 0.6.0 — واجهة مالية وتخطيط ونسخة احتياطية

- لوحة رئيسية جديدة بألوان خضراء هادئة وبطاقات متباينة ومساحات واضحة: مجموع الأرصدة المحسوبة، التدفق الصافي للشهر، الوارد والخارج، اختصارات الدخل والمصروف، الحسابات، مخطط ستة أشهر، العمليات الحديثة والمعلقة. إخفاء الأرقام والعمليات الحديثة من الصفحة الرئيسية (ليس قفلاً عاماً لكل الشاشات).
- شاشة التخطيط تشمل الميزانيات الشهرية حسب التصنيف، أهداف الادخار، الفواتير والأقساط مع تاريخ استحقاق وتكرار شهري اختياري، والديون المدينة والدائنة. إضافة وتعديل وحذف وتسجيل تقدم جزئي. التنبيه للنسب 50/80/100 داخل التخطيط فقط. اقتراحات المدفوعات المتكررة من معاملات بمبالغ متقاربة في أشهر متتالية، تحتاج اعتماد المستخدم. التقدم والفواتير والديون سجلات متابعة منفصلة لا تسجل حركة بنكية أو تخصم رصيداً تلقائياً؛ سجّل الحركات من كشف الحساب. لا يوجد تنبيه خلفية لمواعيد الفواتير في هذه النسخة.
- الحوالات الواردة من SMS أو الإدخال اليدوي، تصنيفات دخل مستقلة قابلة للتعديل وذاكرة المرسل المحلية منفصلة عن ذاكرة المتجر؛ الحفاظ على منع احتساب التحويلات الداخلية مرتين. دعم صيغة الرسالة العربية الفعلية من 0.5.1، كما في الأعلى.
- اختيار 12 لغة (العربية والإنجليزية والهندية والأردية والفلبينية والبنغالية والمالايالامية والإندونيسية والنيبالية والتاميلية والتيلوغوية والسنهالية). ترجمة أولية للعناوين والقوائم الأساسية وليست تعريباً/ترجمة كاملة لكل الواجهات؛ العبارات التي لم تترجم تظهر بالإنجليزية أو العربية. التقارير والإشعارات الحالية تبقى غالباً بالعربية، وتحليل الرسائل بالعربية والإنجليزية. يطلب المساعد من الموديل الإجابة بلغة الواجهة؛ الجودة غير مضمونة، وملف النموذج ليس مضمناً.
- نسخ احتياطي محلي اختياري AES-256-GCM مع PBKDF2-HMAC-SHA256 (210000 دورة) وملح وnonce عشوائيين لكل ملف؛ يتضمن المعاملات والمحافظ والذاكرة والتخطيط وإعدادات التصنيف والمرسلين والميزانية واللغة. لا يتضمن مفتاح تشفير Android أو البصمة أو ملف GGUF. الاستعادة تستبدل قاعدة البيانات بعد تأكيد المستخدم وتحقق سلامة التشفير، وتوقف الاستقبال التلقائي لحين تفعيله. كلمة مرور 8 أحرف على الأقل، لا يمكن استعادتها؛ يفضل عبارة طويلة. ملفات Excel/PDF ليست بدائل النسخة الاحتياطية المشفرة. يجب تجربة دورة الاستعادة على الهاتف قبل الاعتماد عليها.
- ترحيل Room من 3 إلى 4 يضيف جدول التخطيط دون حذف الجداول الموجودة. نفس المعرف والمفتاح التجريبي؛ تثبيت كتحديث. نسخة Android فقط؛ OCR المحلي للصور، تقسيم الفاتورة، العملات المتعددة، فوائد بطاقات الائتمان، الربط التلقائي لسداد الديون، تذكير الخلفية، ترجمة التقارير والإشعارات بالكامل، نسخة iOS والنشر التجاري مراحل لاحقة. لا وصول, تحويل أو سحب فعلي من البنوك.

## تحديث 0.6.1 — التحويل الداخلي الصادر وتعديل الحسابات

- دعم صيغة «حوالة داخلية صادرة بـSR» بالإضافة إلى الصيغ السابقة؛ استخراج رقم الحساب المصدر من سطر «من»، واسم المستفيد من سطر «لـ»، والتاريخ والمبلغ. المصطلح «داخلية» لدى البنك لا يعني بالضرورة أن المستفيد صاحب التطبيق؛ تبقى حوالة صادرة حتى يؤكد المستخدم أنها بين محافظه.
- زر تعديل في بطاقة المحفظة: اختيار اسم البنك أو المحفظة من القائمة، اسم مخصص، نوع الحساب وجهة الرسائل، مع المحافظة على معرف الحساب والرصيد الابتدائي ووقت ضبطه وروابط العمليات السابقة. العمليات التي لم تربط قد ترتبط عند تطابق البيانات الجديدة.
- خانة منفصلة لآخر أربع أرقام من الحساب البنكي للحوالات، وأرقام البطاقات الرئيسية والإضافية للمشتريات. عند تعدد الحسابات أو عدم التطابق لا يخمن التطبيق؛ راجع العملية يدوياً. حقل البطاقة القديم يظل بديلاً للحوالة عندما لا يوجد رقم حساب منفصل. كشف تقارير مستقل متعدد الفلاتر حسب البطاقة لا يزال مرحلة لاحقة.
- الضغط على بطاقة الوارد في الرئيسية يفتح كل الفترات افتراضياً. عند مراجعة العملية تظهر حالة الارتباط وحالة الاستثناء بسبب ضبط الرصيد أو المطابقة.
- ترحيل Room من 4 إلى 5 يضيف حقلين فقط للمحافظ. النسخ الاحتياطية الجديدة تشمل الحقول الإضافية وتقبل النسخ الأقدم. تأخر استقبال SMS من نظام الهاتف لا يمكن التحقق منه في اختبار JVM؛ تأكد من منح إذن الاستقبال والقراءة ومن اسم المرسل.

### الإصدار 0.7.0 — الرسائل الذكية
- يستعمل المحلل السابق أولاً، ثم محلل مرن للصيغ العربية والإنجليزية، ثم صندوق مراجعة للرسائل المالية المحتملة من المرسلين المصرفيين المعروفين. يمكن إضافة مرسل جديد في الإعدادات. لا تُفحص محادثات المرسلين الآخرين ولا يُعتمد اسم المرسل كدليل على صحة الدفع.
- تستبعد المرحلة المرنة رموز التحقق المكتشفة والعمليات الفاشلة والمبالغ الملتبسة. لا تُسجل الرسائل غير المفهومة في الرصيد قبل المراجعة. تُحفظ الرسالة المعلقة في قاعدة SQLCipher المشفرة وتُمحى من سجل التطبيق بعد التأكيد أو التجاهل.
- عند فتح رسالة المراجعة، يقترح Qwen3 نوعها إذا تم استيراد ملف GGUF الصحيح. تعمل اقتراحات المبلغ والرسوم والطرف الآخر بقواعد محلية قابلة للتحقق؛ يمكن تعديلها قبل التأكيد. لا يُشغل النموذج في مستقبل SMS لتجنب مهلة Android واستهلاك البطارية. لا توجد إعادة تدريب لأوزان Qwen؛ يتعلم التطبيق قواعد محددة حسب بنك وبنية رسالة مؤكدة، ويعيد استخراج مبلغ الرسائل اللاحقة بدلاً من نسخ المبلغ السابق.
- الرسائل التي لا تتضمن دلالة مالية ومبلغاً بالريال قد لا تظهر في صندوق المراجعة. العمليات المردودة، العملات الأجنبية، الإعلانات والرسائل الملتبسة ليست مدعومة كعمليات تلقائية جديدة. يستخدم المحلل المرن وقت استلام الرسالة عندما لا تتوفر صيغة تاريخ مدعومة.
- تضيف ترقية Room 5→6 جدولين دون حذف البيانات. تُشمل قواعد التعلم في النسخة الاحتياطية المشفرة؛ الرسائل المعلقة والنصوص وسجل التجاهل ليست ضمنها، ويمكن إعادة استيراد الرسائل من الهاتف. نموذج Qwen غير مضمن في APK، ويُستورد مرة واحدة من الهاتف. لا يمكن ضمان تغطية جميع صيغ البنوك أو دقة النموذج.

### الإصدار 0.7.1 — مطابقة التحويلات بين الحسابات
- عند تأكيد التحويل بين حساباتك، يبحث التطبيق عن حوالة واردة مطابقة للمبلغ والحساب المستلم. إذا كانت المطابقة وحيدة خلال 15 دقيقة ولم تخالف أرقام الحسابات المعروفة، تُربط الحوالتان في معاملة قاعدة بيانات واحدة؛ يسجل المبلغ مرة واحدة ولا يدخل في الدخل أو المصروفات العامة، باستثناء الرسوم.
- عند وصول الحوالة الواردة بعد تأكيد التحويل، يُطبق نفس الربط. إذا كانت الحوالات متشابهة أو متأخرة، تُعرض للمطابقة اليدوية (حتى 24 ساعة). لا يعتبر التطبيق مجرد وجود مبلغ متساوٍ أو البنك نفسه إثباتاً أن الحوالة بين حسابات المستخدم.
- يحفظ التطبيق آخر 4 أرقام صريحة للطرف المقابل في الصيغ المدعومة؛ تظهر اقتراحات الوجهة للحوالات الداخلية للبنك نفسه، ويلزم اختيار الحسابين المختلفين. يُفضل رقم الحساب الصريح على الأرقام المخزنة كأرقام بطاقات قديمة. لا تدخل أرقام الحسابات الكاملة.
- في صفحة المحافظ يظهر تنبيه للمطابقات السابقة الفريدة؛ راجعها واعتمدها دون حذف رسالة البنك. لا يُعاد تعديل كل العمليات التاريخية تلقائياً خوفاً من مطابقة حوالات مستقلة. ترقية Room 6→7 تضيف حقلي الطرف المقابل دون حذف البيانات.

### الإصدار 0.7.2 — حوالة صادرة/واردة بين حساباتك
- دعم صيغة الراجحي الصريحة المكونة من عنوان «حوالة صادرة بين حساباتك» أو «حوالة واردة بين حساباتك»، ومبلغ ب:SR، ومن:، ول:، وتاريخ يوم/شهر/سنة. الرسالتان تعطيان هوية تحويل واحدة تعتمد على البنك، الحساب المصدر والمستلم، المبلغ ووقت البنك؛ لا تسجل كدخل أو مصروف مستقل. عندما تكون أرقام الحسابات الأربعة مسجلة بشكل فريد، يُعتمد التحويل تلقائياً؛ إذا كان حساب ناقصاً أو هناك مرشح لعملية يدوية، تبقى المراجعة مطلوبة.
- إذا كانت الرسالة قد عولجت بالقواعد القديمة، يحاول إعادة الاستيراد تصحيح السجل السابق غير المراجع فقط عند وجود علامة الاستيراد السابقة ومطابقة وحيدة وآمنة. لا تُحذف العمليات المراجعة أو المرتبطة؛ الحالات غير المؤكدة تتطلب مراجعة المستخدم. إن تكررت حوالتان حقيقيتان بمبلغ وتوقيت (دقيقة) وأطراف متطابقة فلا يمكن تمييزهما دون مرجع معاملة إضافي من البنك.
- تفعيل لقطات الشاشة افتراضياً بطلب المستخدم، مع مفتاح تعطيلها من الخصوصية والذكاء المحلي. التطبيق يمنع صورة التطبيقات الأخيرة على Android 13+، لكن الصور الملتقطة عمداً قد تعرض بيانات شخصية ويجب الحذر عند مشاركتها.

## 0.7.3 — bank groups, accounts and cards
Banks are displayed as groups of independent account wallets, including a per-bank Add Account action. Accounts can share the same bank name when account suffixes differ. Each account has its own opening balance, account suffix, primary card suffix and individually added supplementary card suffixes. Transaction review for explicit own-account SMS shows both account suffixes and permits adding or binding missing accounts inline; only unique matching bank/account suffixes are accepted, and no unconfirmed transfer impacts the balance. Report card filter matches POS and online purchases by bank and card suffix only, not transfer account suffixes. Existing database schema preserved; old generic wallets must be linked to a real account by the user.

## 0.7.4 — account registration and scoped card filters
Renamed the main Wallets navigation to Accounts. The statement card selector uses registered cards only, constrained by the selected bank; changing bank resets the card filter. Account creation can stage and save multiple independent accounts within one bank, each with its own balance and card suffixes, in an atomic batch. Detects unregistered typed identifiers on bank transactions; new rows require review even when merchant classification is learned. Current and historical missing identifiers are listed in Accounts and review offers adding or linking the account/card. Third-party recipient accounts are not suggested; only explicitly own-account transfers reveal missing destination account. No new database schema or permissions.

## 0.8.0 — البطاقات الائتمانية ومسبقة الدفع
- بطاقة مستقلة بآخر أربعة أرقام، نوع الشبكة، بنك الإصدار والحساب المرتبط للسداد أو الشحن. حد ائتماني ومديونية افتتاحية ويوم الاستحقاق والكشف للائتمانية. الرصيد الافتتاحي للائتمانية يمثل المديونية بصيغة سالبة داخل الدفتر.
- السداد والشحن تحويل داخلي يخصم من الحساب المصدر ويضيف للبطاقة، وليس مصروفاً. المصروف عند الشراء فقط. إذا ظهر خصم بنكي آخر مطابق بمعرّفات واضحة يربط مع السداد؛ إن كانت المطابقة محتملة فقط تُعرض للمستخدم. لا يتم تنفيذ دفع حقيقي.
- دعم صيغ الراجحي التي أرسلها المستخدم، وشحن مسبقة الدفع بصيغة اختبارية صريحة؛ صيغ أخرى قد تحتاج مراجعة. الرصيد في رسالة البنك لا يستبدل الرصيد الدفتري تلقائياً، تجنباً للتكرار. تجنب تغيير حساب تم تسجيل حركاته سابقاً؛ الربط الجديد للحركات المستقبلية. انقل آخر أربعة أرقام من الحساب البنكي القديم إن كانت البطاقة مسجلة كملحق له قبل إضافتها كبطاقة مستقلة.
- ترقية Room 7→8 مع إبقاء البيانات؛ نسخ احتياطي يضم معلومات البطاقات. شعار محلي للبنوك المدعومة، وعلامة نصية للبقية. لا اتصال خارجي أثناء الاستخدام. أيام الاستحقاق والكشف معلومات داخل التطبيق فقط؛ لا جدولة تنبيه مستقل، ولا تقسيط أو رد مبالغ آلي في هذا الإصدار.

## 0.9.0 — بنوكي وبطاقاتي
- شريط سفلي بستة أقسام: الرئيسية، البنوك، البطاقات، الكشف، التخطيط، المساعد.
- البنوك والمحافظ مجمعة حسب جهة الربط المسجلة الموجودة في قاعدة البيانات. كل بنك صفحة مستقلة تحتوي الحسابات والبطاقات المرتبطة، رصيد السيولة والمديونية والصافي، ملخص حركة الشهر، التحويلات، العمليات الأخيرة وكشف مجمع. الحسابات غير المرتبطة بجهة تظهر في «محافظ أخرى» والنقد في «النقد». يمكن تعديل جهة الحساب من محرر الحساب.
- قسم البطاقات العام يجمع بطاقات الحسابات المرتبطة (بما فيها الأرقام الإضافية) والبطاقات الائتمانية ومسبقة الدفع، مع البحث والتصفية حسب البنك والنوع. بطاقة الدفع المرتبطة لا تملك دفتر رصيد مستقلاً؛ لا يتم افتراض شبكة مدى أو نوع فيزا لرقم بطاقة مجرد إذا لم يكن مسجلاً.
- صفحة البطاقة تعرض الحساب المرتبط وبيانات الرصيد/المديونية للبطاقات المستقلة، وتاريخ الاستحقاق والكشف للائتمانية، ومصروفات البطاقة وسجل السداد/الشحن، وإمكانية تعديل البيانات وفتح كشف البطاقة. زر تسجيل السداد/الشحن يفتح عملية تحويل داخلي محاسبي بالحساب والبطاقة المحددين مسبقاً، ولا ينفذ دفعاً حقيقياً.
- البنوك والبطاقات إسقاطات للدفتر الموجود فقط؛ لا تنشأ سجلات جديدة أو أرصدة مكررة لمجرد العرض. السيولة لا تتضمن الحد الائتماني أو الرصيد الزائد للائتمانية؛ يظهر صافي الرصيد بعد المديونية. كشف البنك يشمل طرفي الحوالة المملوكة ويمنع احتساب رسوم المصدر في كشف المستلم.
- قاعدة Room بقيت على الإصدار 8، مع نفس مسار قاعدة البيانات ومعرفة التطبيق والمفتاح. لا ترحيل جديد ولا تغيير لمحلل الرسائل أو دفتر التحويلات أو بنية النسخ الاحتياطي. خذ نسخة احتياطية قبل التحديث فوق 0.8.0. لا حاجة لإعادة تسجيل الحسابات المسجلة.
- بطاقات مدى والحسابات ذات الأرقام المضافة سابقاً تظهر كـ «بطاقة دفع مرتبطة» إن لم تكن شبكة البطاقة معروفة؛ يمكن إضافة أو تعديل رقمها من الحساب المرتبط. لا يجرى إعادة تصنيف العمليات التاريخية تلقائياً.
- تبقى قيود 0.8.0 (عدم اختبار الجهاز الفعلي، صيغ شحن حقيقية إضافية، تنبيه الاستحقاق المجدول والتقسيط والاسترداد التلقائي غير مكتملة، والترجمة تدريجية).

## 0.9.1 — ربط عوامل تصفية كشف الحساب
- ترتيب الاختيارات: البنك ← الحسابات ← البطاقات. عند تغيير البنك تُلغى الحسابات والبطاقات المحددة سابقاً، وتقتصر قائمة الحسابات على الجهة الجديدة. خيار «غير مرتبطة» يظهر عند اختيار جميع البنوك فقط.
- عند تطبيق اختيار الحسابات تُلغى البطاقة السابقة؛ تعرض قائمة البطاقات أرقام الحسابات المحددة (بما فيها الأرقام الإضافية) والبطاقات الائتمانية ومسبقة الدفع المرتبطة بها للسداد/الشحن داخل البنك المختار. إذا لم تُحدد حسابات تعرض بطاقات البنك كله.
- تعتمد هوية البطاقة على سجل الحساب ورقم البطاقة، وليس آخر أربعة أرقام وحدها. كشف البطاقة المستقلة يشمل مشترياتها وسدادها/شحنها ولا يضم مصروفات حساب السداد. كشف البنك/الحساب يشمل التحويل الداخلي الوارد من بنك آخر دون تكرار الرسوم.
- لا تغيير في قاعدة البيانات أو سجلات العمليات أو المحلل أو التوقيع. التصفية فقط.

## 0.10.0 — MyFinance 360 AI (2026-12-24)
- New visible brand and launcher artwork; new vector-based navigation, actions, transaction icons and dropdown indicators. Existing bank logos are retained.
- Coordinated navy/emerald/blue/purple palette; separate income/expense colors; distinct debit, prepaid and credit card gradients; updated dashboard, directory, statement and planning surfaces.
- Settings → Appearance: System (default), Light, Dark. Persisted locally. Existing partial localization retained, including English appearance labels.
- No changes to application ID, database schema (8), storage/encryption, parser or local AI engine. Existing data is intended to remain when installed as an in-place update using the retained signing key.
- Build is a debug APK for arm64. Verify device behavior and appearance on Nothing Phone 2a; no physical-device UI test was possible in the build environment.
- The name is a development/test brand, not a confirmation of trademark clearance.

## 0.10.1 — localization, automatic biometric unlock and performance
- Biometric prompt automatically opens on resumed launch when enabled, and after the existing 60-second background lock threshold. A single prompt is attempted per lock cycle; cancel/failure leaves the app locked, with explicit retry. Android 30+ supports device credentials as before. No authentication bypass.
- Expanded offline label dictionary: Arabic remains canonical; English is substantially expanded, including validation messages, transaction details, notifications and reports. Supported Hindi, Urdu, Filipino, Bengali, Malayalam, Indonesian, Nepali, Tamil, Telugu and Sinhala have new navigation, banking, category, export and biometric labels. Missing translations fall back to English where mapped, otherwise original text. Custom names, merchant names, original SMS, account data and stored classification IDs are retained. Not a complete native-language translation of every screen or dynamically generated message; numerical and persisted report dates keep stable SAR/ISO formats. System biometric error strings use the device OS locale. Local AI answer language is selected as before.
- PDF has language-aware text direction and statement table ordering. Excel localizes display labels and known categories, keeping numeric amounts and ISO dates. Localized exports include hidden canonical bank/type/category/transfer/review/method columns to preserve import compatibility. Existing Arabic workbook support retained.
- Room transaction/account flow now builds a shared snapshot on Dispatchers.Default. Effective rows, missing accounts and transfer reconciliation are calculated once per input change. Reconciliation uses indexed candidate groups rather than repeated scans. Statement filter, bank/card directory and dashboard totals/chart values are memoized. Android handset performance remains to be measured.
- Same application ID, encrypted Room schema 8, native engine, model path and permission list. Compatible in-place debug update uses the retained signing key. Take backup before installing; do not uninstall the old version.

## MyFinance 360 AI 0.10.2 — Smart financial planning
- Automatic per-product category budgets based on up to three preceding observed months (or current-month pace if no complete historical month). Pin/edit individual limits; manual and savings modes.
- Tap a budget category to open the current month's expense statement, change filters/period, and export PDF or Excel. Parent categories include subcategories and should not be added to child totals.
- Salary detection from explicit salary/payroll text in parsed incoming bank messages or income category; estimate next payday from consecutive months or enter an optional payday manually. No money is inferred into the bank ledger.
- Daily spending estimate, expected month-end funds, monthly comparison, savings rate and commitments. These are estimates from recorded data, not guaranteed balances or financial advice.
- Match reviewed, nonduplicated bank operations by exact merchant and amount near due date; ambiguous matches require review. Savings goals can track confirmed internal transfers net of withdrawals after linking a savings account. Recurring payment suggestions do not create bank transactions.
- Daily inexact local reminder for near-due/overdue obligations (notification permission required; device power management can delay reminders). Restores schedule after boot. No network usage.
- Generate planning insights on demand using the existing on-device GGUF model; it must already be imported. Budget calculations and matching work without that model.
- Arabic and English are the only selectable UI languages; unsupported earlier settings fall back to Arabic while preserving user data. Existing legacy translation dictionaries remain for backward compatibility. Arbitrary user data and bank message text are not translated.
- Additive Room schema migration 8 to 9; planning values and settings included in encrypted backups. Keep the original signing certificate for in-place updates.

## MyFinance 360 AI 0.10.3 — linked choices and account integrity
- Shared SelectionRules resolves bank → account → card by stored IDs. Credit/prepaid cards may link settlement or top-up only to a bank or digital account at the same institution. Changing a bank invalidates incompatible selected accounts; the database repeats validation when saving. If no eligible accounts exist, add one under the chosen bank first.
- A single bank selector controls the account/card form; custom account names remain editable independently. Creating from a bank or registering an SMS identifier keeps the relevant bank fixed. Batch adds keep the same bank. Existing confirmed transactions are not moved between accounts automatically.
- Cards directory now has connected bank/account/type filters. Statement filters use the same scope and do not surface historical cross-bank funding links as valid relationships. Attached debit cards retain their account's ledger.
- Manual movements have independent source and destination bank selectors. The same account cannot be both sides; cross-bank transfers remain supported. Known-bank SMS review limits source choices to that bank; an explicitly identified destination bank limits target choices. Unknown card/account registration is scoped to the relevant bank; separate-card aliases cannot be added as debit aliases.
- Savings-goal account selection and the link-card dialog also use bank/account cascades.
- Preexisting incompatible card funding associations require manual correction; historical confirmed transactions and balances are retained. New automated card funding with invalid associations remains pending until corrected.
- Arabic/English selectors only, existing database schema 9 unchanged, local operation without INTERNET. This update focuses on selection integrity; the full proposed planning visual redesign and new planning period analytics are not included in this build.

## MyFinance 360 AI 0.10.4 — account tile and account detail
- Bank accounts and digital/cash wallets in bank pages now use compact rounded gradient tiles, independently from debit/credit/prepaid card styling. Display bank mark, account name, account type, masked suffix, current balance and number of linked cards; taps open a dedicated account page.
- Detail page shows bank, name, type, last four account digits, current balance, balance adjustment time, monthly external income/outflow, internal incoming/outgoing movement and pending count. Account links, balances and reports continue to use persisted account IDs. All monetary fields respect the existing hide-balances setting; linked cards keep their separate account/card accounting behavior.
- Account-scoped actions: edit, balance reset, filtered statement, manual movement, transfer, linked cards, recent transactions and back navigation. Only a valid same-bank funding association is treated as a linked independent card, and attached debit cards share the account balance. Confirmed linked receipts do not appear twice. Incoming internal transfers do not carry the source's fee in destination account summaries. Historical data is unmodified.
- Arabic/English support for new fixed labels, same schema and permissions, same existing selection-rule enforcement. This version changes the account display, not the previously proposed planning screen redesign.

## 0.10.5 — financial obligations, personal loans, statements and customization
- The home screen and Financial Planning link to Loans & debts. A debt can be entered as an already-existing obligation (no new balance effect), linked to an existing bank transaction, or recorded explicitly as a new movement. A new BNPL purchase records the full cost once in the general statement without charging an actual bank account; later bank payments are linked to it and excluded from consumption. Existing BNPL debts should be entered with the principal and previously paid amount rather than duplicating historical purchases.
- Bank-account balance calculations use the underlying direction; debt receipts, principal repayments and refunds are excluded from ordinary spending/income. Explicitly link an existing SMS transaction instead of manual entry whenever possible. No automatic historical reclassification. Do not record a manual payment if the same transaction already exists; if a later bank SMS is received, check the ledger for a duplicate.
- Tabby/Tamara exact sender aliases collect financial notices separately for review; notices do not create bank debits. Provider SMS formats are not verified against actual messages, and precise order matching/automatic multi-installment schedules need more evidence. The next due date may be edited, with daily local due reminders (subject to Android delivery).
- Card and account detail pages have Customize design: per-card/per-account palette, HEX color, solid/gradient/wave/geometric, name and logo toggle.
- The bank selector is searchable and supports custom names; catalog based on SAMA listings as a local snapshot, with generic text marks when brand art was not previously bundled. Added exact sender aliases are heuristics, not authentication or guaranteed template coverage.
- PDF export defaults to landscape A4, allows portrait and column selection, uses explicit cells, clipping, measured row height, repeated headers and page numbers. XLSX has styles, wrapped cells, numeric amounts and a frozen header. For data recovery always use encrypted backup, not Excel, especially for debt/refund records.
- Planning has a separate selectable-period summary/donut and drill-down, upcoming obligations/calendar and recurring-payment suggestions. Existing budget and goal workflows continue to use monthly planning. Net worth includes loan receivables, outstanding debt and card debt, not credit limits. Refunds are tracked separately. The existing offline assistant receives planning calculations, with no new model/network requirements.
- Room schema 10 adds only two text fields each to existing transactions and wallets; old rows are not reclassified. The encrypted backup includes new link and appearance fields. Same application ID and signing certificate; install in place without uninstalling.
- Not included in this iteration: OCR, non-SAR accounting, universal automatic matching of BNPL/provider or loan SMS, automatic refund extraction for all bank formats, complete brand logo library, split transactions, deletion history/recycle bin, arbitrary dashboard rearrangement, installment-by-installment contractual schedule and automated price-rise alerts. Kept as future work; no new financial transactions are simulated as actual bank events.

Catalog reference (accessed 2026-12-25):
- https://www.sama.gov.sa/en-us/supervision/licenseentities/pages/licensedbanks.aspx
- https://sama.gov.sa/en-US/Supervision/LicenseEntities/Pages/Licensed_Payment_Service_Providers_companies.aspx

## 0.10.6 — review center, card notices and appearance
- Home review center counts unrecognized SMS, categorization, account/card links, transfer matching and possible installment payments without counting one transaction in multiple groups. Batch categorization is restricted to selected similar eligible purchases, and saves merchant memory.
- Completed STC-style "عملية انترنت" and "عكس عملية" notices now read the explicit date, masked card, merchant and currency amount. A reversal is a refund, not income. A unique matching purchase allows automatic registration; unmatched/ambiguous cases require confirmation. Previously resolved records are not overwritten or recreated. Pending messages are retried once after update and on demand.
- Tabby/Tamara repayment is available when reviewing a purchase, with only matching eligible debts offered; it tags the existing debit, instead of creating a second movement. Other loan/repayment classifications can be linked to an existing obligation in the debt page; own transfers and card funding still require reliable account identity.
- Explicit Material 3 light/dark surface colors, light mode navy/teal, distinct green income and red expenses; Arabic and English for new labels.
- No Room schema version change, no new permissions, unchanged package identifier and signing certificate, existing local model and preferences retained.

## تحديث 0.10.7 (25 ديسمبر 2026)

- محرك Smart Banking Engine 2.0 يضيف استخراج الحقول المالية باللغتين العربية والإنجليزية من قوالب مصرفية إضافية، بما فيها صياغات الأهلي والرياض والإنماء والأول والبلاد والجزيرة والسعودي الفرنسي وSTC Bank وبرق والمحافظ. تُحفظ القواعد المحلية وتُراجع الحالات غير المؤكدة، ولا تُستخدم خدمة سحابية. ليست هذه ضماناً لتغطية جميع نماذج المصارف.
- السحب من الصراف تحويل من الحساب إلى النقدية، والإيداع عكسه. المبلغ الأساسي لا يدخل في المصروفات أو الدخل، وتبقى الرسوم مصروفاً. عند عدم وضوح الحساب أو وجود احتمال التكرار، يُعلّق الأثر المالي إلى أن يحدد المستخدم المصدر والوجهة أو يطابق العملية القديمة.
- صفحة المزيد تجمع البنوك والبطاقات والنقدية والتخطيط والتقارير والسلف والمديونيات وصافي الثروة والمساعد ومركز المراجعة وتحليل الرسائل والإعدادات. صفحة تحليل الرسائل تعرض إحصاءات السجل وقواعد التعلم وإعادة التحليل للحالات المعلقة.
- جدول الأقساط في تفاصيل المديونية يدعم إدخال التواريخ والمبالغ الفعلية أو توليد اقتراح شهري قابل للتعديل. بعد ربط سداد مؤكد، يُخصم من أقدم قسط متبقٍ ثم التالي، ويتغير الموعد القادم تلقائياً؛ السداد الجزئي لا يغلق القسط، وحذف الربط يعيد الحساب. إذا كان الجدول غير مدخل فلا تُخترع مواعيد جديدة.
- قاعدة البيانات تبقى على الإصدار 10. جدول الأقساط يُرمَّز في حقل موجود وغير مستعمل للمديونية ويُحفظ مع النسخ الاحتياطية. لا يتم تعديل العمليات السابقة المعتمدة تلقائياً. احفظ نسخة احتياطية مشفرة قبل التثبيت، ثم حدّث فوق النسخة السابقة دون حذفها.
- الموديل Qwen3 1.7B المحلي اختياري ولا يُضمّن في APK. الاقتراحات لا تُعدّ إثباتاً مصرفياً. لا توجد أسعار صرف خارجية أو استيراد جداول Tabby/Tamara مباشرة؛ يلزم إدخال جدول العقد أو مراجعة الاقتراح.

## تحديث 0.10.8 (26 ديسمبر 2026)

- مطابقة تمويل الحساب بالبطاقة: إشعار الإضافة وإشعار الخصم من البنك المرسل يجب أن يتوافقا في المبلغ، آخر أربعة أرقام للبطاقة، البنك المستقبِل، الحساب المستقبِل المسجل والتوقيت خلال ثلاث دقائق. تحفظ رسالة واحدة كتحويل داخلي وتربط الثانية دون أثر مالي منفصل. دعم الصيغ الصريحة العربية والإنجليزية وأسماء مصرفية بديلة (مثل MYSR D360). لا يعتمد على Apple Pay وحده ولا يطابق تلقائياً الحالات غير الفريدة. عند عدم معرفة حساب أو وجود أكثر من احتمال، تبقى العملية للمراجعة. إعادة استيراد الرسائل القديمة تساعد على استكمال الحقول الناقصة؛ السجل المعتمد لا يعاد تصنيفه تلقائياً.
- الفلاتر في البطاقات والكشف والتخطيط عبر زر تصفية ونافذة سفلية؛ التعديلات فورية، زر عرض النتائج يغلق النافذة. اختيارات الحساب والتصنيف تفتح نوافذها الخاصة.
- البنوك والمحافظ والنقدية: مربعات بعمودين أو قائمة، ترتيب بالاسم أو الرصيد أو الترتيب الشخصي ضمن الأقسام؛ تنبيهات الربط مختصرة. تركيز الصفحة الرئيسية على الأرصدة مع مؤشر مراجعة صغير.
- السلف والمديونيات: أقسام مستقلة لتابي وتمارا والسلف والأقساط الأخرى والدفعات القادمة والمديونيات المسددة والإشعارات والمدفوعات المحتملة. القروض الشخصية ضمن السلف المستحقة أو الأقساط الأخرى.
- زر تخصيص الترتيب: نافذة لترتيب البنوك والحسابات داخل البنك والبطاقات العامة وبطاقات البنك والإجراءات السريعة والمزيد والتصنيفات والتخطيط والمراجعة والتنقل والأقسام المالية بالسحب المطول على المقبض أو الأسهم. الترتيب محفوظ في SharedPreferences على الجهاز، وليس ضمن النسخة الاحتياطية المشفرة الخارجية. لا يغير الترتيب الحساب أو الرصيد. ترتيب البنوك بالمربعات يبقى ضمن مجموعات البنوك والمحافظ والنقدية.
- يحتفظ التطبيق باسم الحزمة وبنية قاعدة البيانات 10 والتوقيع السابق. لا صلاحية إنترنت. لا تتضمن نسخة APK أوزان Qwen المحلية. لا يُعد الاختبار البرمجي اختباراً على هاتف فعلي.

## 0.10.9 — private SMS diagnostics (source update)

- Open More > Review center (or Bank SMS analysis) > Export SMS templates. Preview the pending queue, or explicitly approve the optional historical inbox scan. The latter uses the existing READ_SMS permission and filters by known/registered financial senders without importing transactions.
- Preview grouped structural patterns before saving `MyFinance360-SMS-Templates.json` through Android's file picker. Choose local Downloads and share manually only after inspecting the preview. No automatic upload, no raw SMS export. File contents consist of public bank name (or CUSTOM_REGISTERED_BANK), safe financial vocabulary, punctuation, numeric placeholders and counts. `<D4>` means four Western decimal digits; `<A4>` means four Arabic-Indic digits; `<P4>` means four Eastern Arabic-Indic digits; `<N4>` denotes other/mixed digits. `<TEXT>` denotes redacted unknown text. These are research templates, not original transaction records. All actual numbers and dates are removed; novel unknown text labels can be removed too.
- Security and marketing notices are excluded. Candidate financial messages require a numeric value and currency or explicit amount label. Historical candidates recognized by the current parser or learned rules, or already resolved/ignored/queued, are skipped. The report may not cover every message the user expects; register unknown bank senders first.
- Existing locally confirmed SMS format rules can now be applied on demand to messages that were already pending, with the review marker checked again in a database transaction. No bulk change of confirmed historical records.
- Arabic and English UI labels; no new permissions or database schema change. This is a SOURCE update, not an installable APK. See VALIDATION.md for the standalone tests and the full Android build/signing blockers. Do not uninstall the existing application to try a differently signed build.

Build in the original configured Android environment with the retained signing key:

```sh
./gradlew -PmasareefySigningFile=/secure/path/to/retained.keystore testDebugUnitTest assembleDebug
```

Verify the APK signing certificate matches the previous 0.10.8 APK before installing in place. For a standalone exporter check with Kotlin/JDK and Python, run `tools/run-sms-diagnostics-smoke.sh`.
