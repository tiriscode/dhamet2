# نشر Dhamet2 بعد الانتقال إلى TirisCode

1. احتفظ بمستودع Dhamet2 المستقل ومشروع Cloudflare Pages الحالي الذي يستضيف اللعبة الاحتياطية. لا تنشئ مشروع Firebase أو Pages آخر.
2. احتفظ بمشروع Firebase `dhamet2` وبـ Anonymous Authentication وRealtime Database وقواعدها الحالية. `firebase.json` مخصص لقواعد قاعدة البيانات، وليس Firebase Hosting.
3. أضف `dhamet2.tiriscode.com` إلى Custom domains في مشروع Pages الحالي وإلى Authorized domains في Firebase Authentication. احتفظ بالنطاق القديم خلال الانتقال.
4. في مستودع Dhamet2 المستقل، حدّث قيمة `CLOUDFLARE_API_TOKEN` بالمفتاح الجديد المناسب، واحتفظ بـ `CLOUDFLARE_ACCOUNT_ID` و`FIREBASE_SERVICE_ACCOUNT_JSON`. احتفظ بقيمة `CLOUDFLARE_PAGES_PROJECT_NAME` المطابقة لاسم مشروع Pages الاحتياطي الفعلي، وليس `tiriscode` (مشروع الموقع الرئيسي). لا تضف أسرارًا اختيارية لا تستخدمها.
5. نفذ محليًا `npm run test:routing` و`npm run build` قبل النشر. يظل Workflow الحالي مسؤولًا عن نشر قواعد Firebase وصفحات Cloudflare كما كان سابقًا؛ لا تُشغّل نشر القواعد لمجرد اختبار المفاتيح.
6. عند التحويل النهائي، اختبر أن الدخول المباشر إلى اللوبي يعيد المستخدم إلى `https://tiriscode.com/dhamet` وأن التحويل من التطبيق الرئيسي يسمح بالدخول وفق الآلية الأصلية. لا تفرض حالة طوارئ في الإنتاج للاختبار. احتفظ بالنطاق القديم حتى تنتهي المباريات والجلسات المرتبطة به.
