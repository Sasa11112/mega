# تجهيز MEGA لـ Fly.io — ملاحظات مهمة

## ما الذي أُضيف؟
- Dockerfile لتشغيل `python telegram_bot/main.py`.
- fly.toml لمنطقة Frankfurt (`fra`) وذاكرة 512 MB.
- .dockerignore لمنع إدراج الأسرار والسجلات وملفات التطوير في صورة Docker.
- تعديل مصدر Webhook ليستخدم `PUBLIC_APP_URL`.
- منع حذف تحديثات Telegram المعلقة عند إعادة تعيين Webhook (`drop_pending_updates=False`).

## قبل النشر
1. غيّر `app = "mega-bot-change-me"` في fly.toml إلى اسم فريد.
2. خذ نسخة احتياطية قابلة للاستعادة من Neon. لا تتجاوز هذه الخطوة في نظام يتعامل مع أرصدة.
3. لا تشغّل نسخة Fly الإنتاجية بالتوازي مع Render على نفس Telegram Bot Token.
4. لا تنفذ cutover قبل تجهيز كل متغيرات البيئة والتحقق منها.

## المتغيرات السرية
أعد إدخال متغيرات الإنتاج الموجودة في Render إلى Fly secrets بشكل آمن، خصوصاً:
- TELEGRAM_BOT_TOKEN
- ADMIN_TELEGRAM_ID / ADMIN_IDS
- DATABASE_URL
- AGENT_USERNAME / AGENT_PASSWORD
- PARENT_ID / AGENT_ID
- BUTTON_EDITOR_PASSWORD / BUTTON_EDITOR_SESSION_SECRET
- مفاتيح الدفع وواجهات التكامل وأي أسرار أخرى مستخدمة في Render

اضبط `PUBLIC_APP_URL=https://<app-name>.fly.dev`.
لا ترفع `.env` أو الأسرار إلى GitHub، ولا تضعها داخل Dockerfile أو fly.toml.

## أوامر التجهيز المحلية
- `fly auth login`
- `fly launch --no-deploy` (بعد مراجعة اسم التطبيق والمنطقة)
- أضف الأسرار باستخدام `fly secrets set KEY=value` أو أداة آمنة لإدارتها.
- افحص الإعدادات ثم نفذ نشر الاختبار فقط بعد أخذ نسخة Neon الاحتياطية.

## ملاحظة قطع الخدمة
لا تستخدم نسخة الإنتاج من Telegram Bot Token على Fly بينما Render يعمل.
عند التحويل: أوقف Render أولاً، ثم شغّل Fly، وتحقق من Webhook والسجلات.
احتفظ بإعداد Render ولا تحذفه حتى نجاح اختبارات الإنتاج.

## حدود هذا التجهيز
هذا تجهيز ملفات نشر وليس إثباتاً بأن التطبيق اختُبر على Fly.io.
لا يتضمن نقل قاعدة البيانات، ولا يغير منطق الأرصدة أو عمليات الإيداع والسحب.
لا يمكن ضمان التوافق الكامل قبل اختبار البناء والتشغيل بمتغيرات البيئة الفعلية.
