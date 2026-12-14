# ZERO DAY TRACE

منصة فريق عربية للبحث في المصادر المفتوحة (OSINT)، مستقلة عن منتدى ZERO DAY.

## المزايا
- واجهة عربية RTL متجاوبة بطابع ZERO DAY الداكن.
- دخول خاص بكلمة مرور فريق، مع Cookie من نوع HttpOnly / Secure / SameSite=Strict.
- بحث عام آلي عبر GitHub وBluesky وReddit.
- روابط تحقق مباشرة لبقية المنصات؛ لا يتم الادعاء بأن الحساب موجود إذا لم يتوفر API عام.
- تقارير قابلة للطباعة أو الحفظ PDF وتصدير JSON.
- لا توجد قاعدة بيانات أو تخزين دائم لسجل البحث؛ السجل محلي في جلسة المتصفح.

## الخصوصية والاستخدام
الأداة مخصصة للتحقيق الدفاعي المصرح به في المعلومات المنشورة علناً. لا تكشف هوية صاحب رقم هاتف، ولا تستخرج بيانات خاصة أو مسرّبة، ولا تتجاوز تسجيل الدخول أو إعدادات الخصوصية. فحص البريد عبر Have I Been Pwned أو تحليل الروابط عبر VirusTotal/urlscan يحتاج مفاتيح API رسمية وتفعيلها وفق شروط المزود.

## إعداد الدخول
أنشئ كلمة مرور قوية خاصة بالفريق واحسب PASSWORD_HASH محلياً دون إرسال كلمة المرور إلى GitHub:

    node -e "const c=require('crypto');process.stdout.write(c.createHash('sha256').update(process.argv[1]+':ZDTRACE:v1').digest('hex'))" 'YOUR-TEAM-PASSWORD'

في Cloudflare Worker > Settings > Variables and Secrets أضف:
- PASSWORD_HASH كـ Secret: ناتج الأمر السابق.
- SESSION_SECRET كـ Secret: قيمة عشوائية طويلة لا تقل عن 32 بايت، مثل ناتج openssl rand -hex 32.

لا تضع كلمات المرور أو المفاتيح داخل الملفات أو GitHub. إذا سبق مشاركة كلمة مرور أو مفتاح في محادثة أو مستودع، قم بتدويره قبل الاستخدام.

## النشر على Cloudflare
1. اربط هذا المستودع بمشروع Cloudflare Workers.
2. اختر Build command فارغاً، وDeploy command: npx wrangler deploy.
3. اجعل Root directory جذر المستودع.
4. أضف الأسرار المذكورة أعلاه في إعدادات Worker.
5. فعّل workers.dev أو اربط نطاقاً تملكه.
6. اختبر تسجيل الدخول ثم البحث عبر GitHub وBluesky وReddit.

يمكن النشر من الطرفية:

    npm install -g wrangler
    wrangler login
    wrangler deploy

لا تعتبر عملية النشر أو إعداد الأسرار مكتملة حتى ينجح اختبار الدخول والبحث على رابط Worker الفعلي.

## البنية
- worker.js — API والجلسات والتحقق من الدخول ومصادر البحث العامة.
- public/index.html — لوحة الفريق.
- wrangler.toml — إعدادات النشر.
