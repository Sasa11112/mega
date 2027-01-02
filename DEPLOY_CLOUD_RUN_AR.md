# نشر Caesar_Bot على Google Cloud Run

## ما الذي جُهّز؟
- إضافة `Dockerfile` و`.dockerignore`.
- اعتماد `PUBLIC_APP_URL` كرابط الخدمة العام، مع دعم أسماء المتغيرات القديمة كحل احتياطي.
- إضافة مسار فحص `/health`.
- دعم حماية Telegram webhook عبر `WEBHOOK_SECRET_TOKEN` (اختياري لكنه موصى به).
- يبقى التطبيق على نمط Webhook/Aiohttp؛ لا تشغّله كـ polling worker.

## 1) إعداد Google Cloud
فعّل Cloud Run وCloud Build وArtifact Registry في مشروع Google Cloud، ثم اربط مستودع GitHub من Cloud Run > Create service > Continuously deploy from a repository.

إعدادات البناء:
- Build type: Dockerfile
- Dockerfile path: `/Dockerfile`
- Context directory: `/`

إعدادات الخدمة كبداية:
- Region: `europe-west2` (أو أقرب منطقة لقاعدة Neon ومستخدميك)
- CPU: 1
- Memory: 1 GiB (يمكن خفضها إلى 512 MiB بعد اختبار الاستهلاك)
- Minimum instances: 0
- Maximum instances: 3 كبداية
- Concurrency: 10 كبداية
- Ingress: All
- Authentication: Allow unauthenticated (ضروري لاستقبال Telegram وOxaPay؛ حماية webhook تتم بالتوكن السري)

## 2) متغيرات البيئة والأسرار
في أول نشر، يمكنك ترك `PUBLIC_APP_URL` فارغاً؛ سيبدأ خادم HTTP دون تسجيل Telegram webhook. بعد أن ينشئ Cloud Run الخدمة ويعرض رابطها، أضف الرابط إلى `PUBLIC_APP_URL` ثم أنشئ Revision جديداً (بتحديث متغير البيئة أو إعادة النشر). عندها يسجل التطبيق webhook تلقائياً.

أضف بقية المتغيرات المطلوبة من `env.example` إلى إعدادات الخدمة. لا ترفع ملف `.env` ولا تضع الأسرار داخل GitHub.

المتغيرات الأساسية:
- `TELEGRAM_BOT_TOKEN`
- `DATABASE_URL` (رابط Neon مع `sslmode=require`)
- `ADMIN_TELEGRAM_ID`
- `ADMIN_IDS`
- `AGENT_USERNAME`
- `AGENT_PASSWORD`
- `PARENT_ID`
- `AGENT_ID` إذا كان مستخدماً في حسابك
- `PUBLIC_APP_URL`
- `WEBHOOK_SECRET_TOKEN` قيمة عشوائية طويلة من 32-64 حرفاً/رقماً
- مفاتيح بوابات الدفع والتكاملات التي تستخدمها فعلياً (مثل OxaPay وGroq وAPI Syria)

ضع القيم السرية في Secret Manager واربطها بالخدمة كـ Secret environment variables. القيم غير السرية يمكن وضعها كمتغيرات عادية.

## 3) عنوان Webhook وبوابة OxaPay
التطبيق يضبط Telegram webhook تلقائياً عند بدء التشغيل إلى:
`PUBLIC_APP_URL/webhook`

بعد النشر، حدّث `OXAPAY_WEBHOOK_URL` في إعدادات OxaPay إلى:
`PUBLIC_APP_URL/oxapay/webhook`

إذا كانت لوحة OxaPay أو أي خدمة خارجية تحتفظ بعنوان قديم، حدّثه إلى عنوان Cloud Run.

## 4) تنبيه مهم حول المهام الخلفية
المشروع يحتوي على مهام دورية/خلفية (مثل watchdog والتقارير والنسخ الاحتياطي). Cloud Run مع Minimum instances = 0 قد يوقف الحاوية عند عدم وجود طلبات؛ لذلك لا تعتمد على هذه المهام لتعمل في أوقات محددة أو أثناء انعدام الزيارات. وظائف التقارير اليومية والنسخ الاحتياطي المجدولة تحتاج لاحقاً إلى Cloud Scheduler + Cloud Run Jobs/خدمة مخصصة، أو إبقاء instance دائمة بتكلفة إضافية. لا تضف Cloud Scheduler الآن قبل تحديد المهام التي يجب أن تستمر.

## 5) التحقق بعد النشر
- افتح `https://SERVICE-xxxxx-ew.a.run.app/health` وتأكد من ظهور `Mega Alive`.
- افحص Logs وتأكد من نجاح اتصال PostgreSQL وإنشاء/فحص الجداول.
- افحص Telegram webhook من خلال سجل بدء التطبيق، ثم أرسل `/start` للبوت.
- جرّب Mini App والعمليات التي تعتمد على callbacks الخارجية.
- اختبر OxaPay webhook بعد تحديث عنوانه.

## 6) التحديثات
بعد ربط GitHub، كل push إلى الفرع الذي اخترته سيبني صورة جديدة وينشر Revision جديداً تلقائياً. محلياً:
```bash
git add .
git commit -m "Prepare deployment on Google Cloud Run"
git push origin main
```

## ملاحظات
- لا تشغّل نسختين من البوت (مثلاً Render وCloud Run) باستخدام نفس Telegram token في الوقت نفسه؛ قد تتنافس على webhook وتؤثر على استقبال التحديثات.
- ابدأ بحد أقصى 3 instances فقط، ثم راقب معدل الطلبات وذاكرة الخدمة واتصالات Neon قبل رفع الحد.
- وجود 10,000 مستخدم مسجل لا يعني 10,000 طلب متزامن؛ اضبط التوسع حسب الحمل الفعلي.
