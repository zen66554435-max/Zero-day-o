# ZERO DAY CYBER OPS

منصة خاصة بفريق الأمن السيبراني للاستخدام الدفاعي المصرح به. تم استبدال واجهة ZERO DAY TRACE القديمة بمركز عمليات متعدد الأقسام مع الإبقاء على خدمات البحث العام وربط TikTok الرسمي الموجودة في Worker.

## الأقسام الحالية
- Command Center — لوحة قيادة ووصول إلى الوحدات.
- OSINT — بحث عام عبر GitHub وBluesky وReddit، وروابط تحقق لبقية المنصات.
- CVE Explorer — بحث مباشر في NVD API.
- Network / DNS — استعلام سجلات DNS عامة عبر Cloudflare DoH.
- Web Security Review — قائمة تحقق يدوية ومراجع OWASP.
- Digital Forensics — دفتر قضايا مؤقت داخل الجلسة.
- Threat Intelligence — روابط لمصادر CISA وNIST وMITRE وغيرها.
- Academy / CTF — موارد تدريب تعليمية.
- Bug Bounty Workspace — سجل ملاحظات مؤقت.
- Team Operations — مهام مؤقتة داخل الجلسة.
- TikTok OAuth — ربط حساب يملكه العضو، وفق الصلاحيات التي يوافق عليها في TikTok.

## الحماية والخصوصية
- لا يوجد تسجيل عام.
- جلسة دخول عبر Cookie من نوع HttpOnly / Secure / SameSite=Strict.
- لا تخزن كلمة المرور أو مفاتيح API في ملفات الواجهة أو المستودع.
- البحث يقتصر على المصادر العامة والواجهات الرسمية.
- لا توجد وظائف لاستهداف حسابات خاصة أو تجاوز المصادقة أو استخراج بيانات مسربة.
- استخدم أدوات الاختبار فقط على أصول تملكها أو لديك تصريح مكتوب لاختبارها.

## إعداد أسرار الدخول على Cloudflare
أنشئ كلمة مرور فريق قوية واحسب قيمة PASSWORD_HASH محلياً:

```bash
node -e "const c=require('crypto');process.stdout.write(c.createHash('sha256').update(process.argv[1]+':ZDTRACE:v1').digest('hex'))" 'YOUR-TEAM-PASSWORD'
```

في Cloudflare Worker > Settings > Variables and Secrets أضف:
- `PASSWORD_HASH` كـ Secret: ناتج الأمر أعلاه.
- `SESSION_SECRET` كـ Secret: قيمة عشوائية طويلة لا تقل عن 32 بايت، مثل `openssl rand -hex 32`.
- `TIKTOK_CLIENT_KEY` و`TIKTOK_CLIENT_SECRET` اختياريان إذا أردت تفعيل TikTok OAuth.
- `TIKTOK_REDIRECT_URI` اختياري، ويجب أن يطابق Callback المسجل في تطبيق TikTok، مثل `https://YOUR-WORKER-DOMAIN/api/tiktok/callback`.

لا تضع كلمات المرور أو المفاتيح في GitHub أو داخل ملفات HTML. دوّر أي سر سبق نشره أو مشاركته.

## النشر على Cloudflare
1. اربط المستودع بمشروع Cloudflare Workers.
2. Root directory: جذر المستودع.
3. Build command: اتركه فارغاً.
4. Deploy command: `npx wrangler deploy`.
5. أضف الأسرار المطلوبة في إعدادات Worker.
6. فعّل workers.dev أو اربط نطاقاً تملكه.
7. اختبر تسجيل الدخول وواجهات OSINT وCVE وDNS بعد النشر.

من الطرفية:

```bash
npm install -g wrangler
wrangler login
wrangler deploy
```

## البنية
- `worker.js` — API والجلسات والبحث العام وربط TikTok.
- `public/index.html` — واجهة ZERO DAY CYBER OPS.
- `public/assets/*.svg` — خلفيات مرئية مخصصة لتسجيل الدخول والأقسام.
- `wrangler.toml` — إعداد Cloudflare Workers Static Assets.

## حدود إصدار MVP
هذا الإصدار يحتفظ بمصادقة كلمة مرور فريق مشتركة كما في Worker الحالي. وحدات القضايا والمهام وملاحظات Bug Bounty تحفظ مؤقتاً في ذاكرة الصفحة فقط. لم يتم بعد ربط Supabase أو إنشاء حسابات فردية وأدوار RBAC أو سجل تدقيق دائم. لا تعتبر هذه المزايا مفعلة حتى يتم تنفيذها واختبارها بصورة مستقلة.
