# شغّلني (Shaghalny)

منصة عربية للعمل الحر: العملاء بينشروا مشاريع، والفريلانسرز بيقدّموا عليها.

- `frontend/` : موقع Next.js (الواجهة)
- `backend/` : Laravel API (السيرفر + قاعدة البيانات MySQL)

## اللغات (العربية والإنجليزية)
- العربية هي الافتراضية (فصحى)، والإنجليزية تحت المسار `/en` (مثال: `/en/login`). الاتجاه يتبدل تلقائيًا (RTL / LTR).
- الواجهة الخلفية تعرف اللغة من الترويسة `X-Lang: ar|en` (الافتراضي ar)، وكل رسائل الـ API تتبعها.
- النصوص في `frontend/lib/i18n/ar.js` و `en.js` (اختبار يتأكد أن المفاتيح متطابقة).
- للإنتاج: ضع `NEXT_PUBLIC_SITE_URL` في `frontend/.env.local` (رابط موقعك) لتصح روابط الـ SEO، و`ENABLE_HSTS=1` خلف HTTPS.
- بعد التحديث نفّذ `php artisan migrate` (جدول رموز الاستعادة جديد).

## المرحلة 4: الرسائل والإشعارات (الحالية)
- عند تقديم عرض تُفتح **محادثة خاصة** بين صاحب المشروع والمستقل (محادثة لكل عرض). الوصول من زر "مراسلة" في العرض أو من القائمة: **الإعدادات > الرسائل**. الرسائل الجديدة تظهر تلقائيًا كل 8 ثوانٍ.
- **الإشعارات** (جرس في الهيدر وصفحة الإشعارات): وصول عرض جديد، قبول عرضك، رفض عرضك، رسالة جديدة (إشعار واحد لكل محادثة حتى تقرأه). نصوصها تتبع لغة القارئ. أيقونة الرسائل في الهيدر تعرض عدد غير المقروء.
- فقط طرفا المحادثة يقرآنها. الحد: 30 رسالة في الدقيقة، 2000 حرف للرسالة.
- بعد التحديث نفّذ `php artisan migrate` (3 جداول جديدة).
- لا يوجد بريد للإشعارات بعد (داخل الموقع فقط).

## المرحلة 3: المشاريع والعروض
- **أصحاب المشاريع** ينشرون مشروعًا (عنوان، وصف، تصنيف، ميزانية من/إلى بالدولار، مدة بالأيام، مهارات) من `/projects/new` أو زر "انشر مشروعًا".
- **الجميع** يتصفحون `/projects` ويبحثون ويصفّون بالتصنيف والمهارة والميزانية ويرتبون بالأحدث أو الأعلى ميزانية.
- **المستقلون** يقدّمون عرضًا واحدًا لكل مشروع (نص، سعر، مدة، ومراحل دفع اختيارية مجموعها يساوي السعر).
- **صاحب المشروع** يرى العروض في صفحة مشروعه، يقبل عرضًا (المشروع يصير "قيد التنفيذ" وبقية العروض ترفض تلقائيًا) أو يرفض، أو يغلق المشروع. المستقل يسحب عرضه ما دام معلّقًا.
- لوحة التحكم: "مشاريعي" لصاحب المشروع، "عروضي" للمستقل.
- نشر المشروع وتقديم العرض يتطلبان **بريدًا مؤكدًا**. مراحل الدفع تسجيل اتفاق فقط، ولا يتحرك أي مال قبل المرحلة 5.
- ملاحظة: بعد قبول عرض لا يظهر المشروع في القائمة العامة ولا يراه إلا صاحبه ومن قدّم عليه.

## المرحلة 2: الحسابات

- **الملف العام**: `/u/رقم_المستخدم` (صورة مع علامة التوثيق، الاسم، المسمى، الدولة، تبويب الملف وتبويب معرض الأعمال، إحصائيات ونبذة ومهارات وخبرات)
- **الإعدادات** (قائمة على اليمين): الملف الشخصي مع رفع الصورة الشخصية، الخبرات، معرض الأعمال، الأمان
- الصور تُحفظ في `backend\storage\app\private` وتُعرض عبر الـ API (لا حاجة لأمر `storage:link`)


- الملف الشخصي: بيانات أساسية، مسمى وظيفي، نبذة، سعر الساعة (بالدولار)، الدولة والمدينة، التوفر، حتى 15 مهارة (`/dashboard/profile`)
- الأمان (`/dashboard/security`): تغيير كلمة المرور، التحقق بخطوتين (QR + رموز استرداد)، الأجهزة المسجّلة وإنهاء أي جلسة
- نسيت كلمة المرور، وتأكيد البريد الإلكتروني
- **البريد في وضع التطوير بيتكتب في ملف** مش بيتبعت: رابط تأكيد البريد ورمز استعادة كلمة المرور (6 أرقام) تلاقيهم في `backend\storage\logs\laravel.log` ما لم تفعّل Gmail (انظر قسم البريد الحقيقي).

## المرحلة 1: الأساس

- مشروع Next.js ومشروع Laravel مربوطين ببعض وبقاعدة MySQL
- ألوان وخطوط التصميم في ملف واحد: `frontend/app/styles/tokens.css`
- الأيقونة والاسم، الهيدر والفوتر، الصفحة الرئيسية
- تسجيل حساب وتسجيل دخول بنوعين: عميل وفريلانسر
- الـ API بنسخة `v1`: `/api/v1/...`

## اللي لازم يكون متسطّب على جهازك (مرة واحدة)

| البرنامج | النسخة | ملاحظة |
|---|---|---|
| XAMPP | فيه **PHP 8.2 أو أحدث** | لو عندك XAMPP قديم (PHP 8.0 أو 8.1) نزّل نسخة أحدث |
| Composer | أي نسخة حديثة | https://getcomposer.org |
| Node.js | **20.9 أو أحدث** (يفضل 22 LTS) | https://nodejs.org |
| Git | أي نسخة | |

اتأكد إن PHP شغال من الـ CMD:

```
php -v
```

لو طلع "not recognized" ضيف `C:\xampp\php` لـ PATH في ويندوز، وافتح CMD جديد.

## التشغيل خطوة بخطوة (Windows + XAMPP)

### 1. جيب الكود

أول مرة:

```
git clone https://github.com/Omdfhfgh/shaghalny.git
cd shaghalny
```

المرات الجاية (لما أقولك في تحديث):

```
cd shaghalny
git pull
```

### 2. قاعدة البيانات

1. افتح XAMPP Control Panel واضغط **Start** على **MySQL** (Apache مش لازم).
2. افتح http://localhost/phpmyadmin
3. اضغط **New** (جديد)، اكتب اسم القاعدة `shaghalny`، والـ collation اختار `utf8mb4_unicode_ci`، واضغط **Create**.

### 3. السيرفر (Laravel)

افتح CMD جديد:

```
cd shaghalny\backend
composer install
copy .env.example .env
php artisan key:generate
php artisan migrate
php artisan serve
```

سيب الشاشة دي مفتوحة. السيرفر شغال على http://localhost:8000

لو XAMPP عندك لها باسورد لـ root، اكتبه في `backend\.env` قدام `DB_PASSWORD=`.

### 4. الموقع (Next.js)

افتح CMD تاني (من غير ما تقفل الأول):

```
cd shaghalny\frontend
npm install
copy .env.example .env.local
npm run dev
```

الموقع شغال على http://localhost:3000

### بعد أي `git pull`

```
cd backend
composer install
php artisan migrate
cd ..\frontend
npm install
```

ورجّع شغّل السيرفرين.

## البريد الحقيقي (Gmail)

1. فعّل "التحقق بخطوتين" على حساب Gmail
2. افتح https://myaccount.google.com/apppasswords وأنشئ App password باسم shaghalny
3. في `backend\.env` غيّر هذه الأسطر (الباسورد: الـ 16 حرف بدون مسافات. **لا ترسله لأحد**):
```
MAIL_MAILER=smtp
MAIL_HOST=smtp.gmail.com
MAIL_PORT=587
MAIL_SCHEME=null
MAIL_USERNAME=your@gmail.com
MAIL_PASSWORD=xxxxxxxxxxxxxxxx
MAIL_FROM_ADDRESS=your@gmail.com
MAIL_FROM_NAME="شغّلني"
```
4. أوقف سيرفر Laravel وشغّله من جديد، ثم جرّب: `php artisan mail:test your@gmail.com`
5. بعدها "نسيت كلمة المرور" يوصل الرسالة فعلاً. (حد Gmail حوالي 500 رسالة يوميًا؛ للإطلاق نستخدم مزوّد بريد على دومين الموقع.)

## Smoke test: الهوامش وصفحة المراسلة والقائمة الجانبية

1. الهوامش الجانبية صغيرة في كل الصفحات والمحتوى يمتد تقريبًا بعرض الشاشة.
2. في «الرسائل»: النقر على رأس المحادثة يفتح تفاصيل المشروع، وسهم الإغلاق يطويها.
3. اسحب الفاصل بين قائمة المحادثات والدردشة لتكبير القائمة وتصغيرها (يُحفظ العرض).
4. قائمة الإعدادات أعرض وبلا الخبرات والرسائل والإشعارات.

## Smoke test: صفحة إضافة عمل جديد

1. سجّل الدخول كمستقلّ ثم افتح «معرض الأعمال» واضغط «إضافة عمل».
2. تحقّق من ظهور عمود الإرشادات والنموذج، وأن الإرسال الفارغ يعرض الأخطاء.
3. املأ العنوان والصورة المصغّرة والوصف وملفًا (jpg/png/webp/pdf حتى 5 ميغابايت) ورابطًا وتاريخًا ومهارات وأكّد الشروط ثم أضف العمل.
4. تحقّق من ظهور العمل في المعرض بمهاراته. يلزم تنفيذ php artisan migrate.

## Smoke test: الدفعة الأخيرة (الفواتير، التقييم، الجوال، تصفّح المشاريع، تجربة التحميل)

1. مستقل: لا يرى زر «انشر مشروعًا» في أي مكان. العميل فقط يراه.
2. عميل لم يؤكد بريده: يظهر شريط أعلى كل الصفحات مع زر «إعادة إرسال الرسالة». اضغط رابط البريد: تظهر صفحة نجاح ويختفي الشريط.
3. تنقّل بين الصفحات: شريط تقدّم أعلى الصفحة، وعلامة ⧗ في عنوان التبويب أثناء التحميل، وهياكل تحميل، والأزرار تعرض دائرة وتتعطّل أثناء الإرسال.
4. التسجيل والملف الشخصي: اختر الدولة (مصر +20 افتراضيًا) ثم الرقم. يُحفظ بصيغة E.164 (مثل +201012345678).
5. `/projects`: شريط البحث، تبويبا المستقلين والمشاريع، تصفية الميزانية والمهارات والتصنيف (زر «مسح» لكل مجموعة)، والترتيب. `/freelancers`: قائمة المستقلين.
6. صفحة المشروع: مسار التنقل، الحالة، ملخص الميزانية والعروض، تبويبات (نظرة عامة، العروض، الملفات)، حفظ ومشاركة، وبطاقة «عن العميل».
7. الفواتير: بعد تحرير مرحلة تظهر فاتورة داخلية في الإعدادات ثم الفواتير (للعميل والمستقل)، ولها زر طباعة. ليست فاتورة ضريبية.
8. التقييم: بعد تحرير مرحلة واحدة على الأقل يقيّم كل طرف الآخر مرة واحدة (نجوم وتعليق). تقييم الطرف الآخر لا يظهر إلا بعد أن تكتب تقييمك. المتوسط يظهر في الملف العام.
9. زر «حفظ المشروع» يحفظ في هذا المتصفح فقط (لا يوجد حساب خادم له بعد).

أوامر جديدة في الواجهة الخلفية: `composer install` (حزمة libphonenumber) ثم `php artisan migrate`.

## Smoke test: المرحلة 5 (المحفظة والمراحل، دفتر داخلي)

> تحذير: هذا دفتر حسابات داخلي فقط. لا تتحرك أي أموال حقيقية ولا توجد بوابة دفع. يحتاج مراجعة مختص قبل التعامل بأموال حقيقية.

- العمولة: `PLATFORM_COMMISSION` في `backend/.env` (القيمة الافتراضية 0.10 مؤقتة).
- الإيداع التجريبي مفعّل خارج الإنتاج فقط (`allow_test_deposits`).
- كل العمليات بالسنت (أعداد صحيحة)، قيد مزدوج، ومفتاح `Idempotency-Key` لمنع التكرار.

1. عميل: الإعدادات ثم المحفظة، أودع 1000، يظهر الرصيد مرة واحدة.
2. على مشروع له عرض مقبول: موّل مرحلة، ثم حرّرها. يصل للمستقل 90% ويظهر إشعار.
3. أعد المرحلة الممولة للعميل (استرداد) وتأكد من عودة الرصيد.
4. المستقل: المحفظة تعرض الرصيد وسجل الحركات.

| الطريقة | المسار |
|---|---|
| GET | /api/v1/wallet |
| POST | /api/v1/wallet/deposit |
| POST | /api/v1/milestones/{id}/fund, release, refund |

الفواتير مؤجلة.

## Smoke test: المرحلة 4
1. [ ] بعد تقديم المستقل لعرض: صاحب المشروع يرى رقم 1 على الجرس، ويفتح الإشعار فيصل لمشروعه
2. [ ] من العرض اضغط "مراسلة" وأرسل رسالة: عند المستقل يظهر رقم على أيقونة الرسائل
3. [ ] المستقل يفتح المحادثة ويرد: يظهر الرد عند صاحب المشروع (خلال 8 ثوانٍ أو بتحديث الصفحة)
4. [ ] اقبل العرض: المستقل يصله إشعار "تم قبول عرضك"
5. [ ] حساب ثالث لا يستطيع فتح رابط المحادثة (يعطي صفحة غير موجودة)

## Smoke test: المرحلة 3
1. [ ] أنشئ حساب **صاحب مشروع** وأكّد بريده (الرابط في ملف اللوج)، وادخل `/projects/new` وانشر مشروعًا. جرّب إرسال الفورم فارغًا: تظهر أخطاء بالعربية
2. [ ] أنشئ حساب **مستقل** في متصفح آخر (أو نافذة خاصة) وأكّد بريده، وافتح `/projects`: يظهر المشروع. جرّب البحث والتصفية
3. [ ] افتح المشروع وقدّم عرضًا مع مرحلتين. جرّب أن يكون مجموع المراحل مختلفًا عن السعر: يُرفض
4. [ ] حاول تقديم عرض ثانٍ على نفس المشروع: يُرفض
5. [ ] من حساب صاحب المشروع افتح المشروع: يظهر العرض. اضغط "قبول العرض": المشروع يصير "قيد التنفيذ"
6. [ ] بدّل اللغة إلى English وكرر 1 و 2: كل النصوص إنجليزية والاتجاه من اليسار

## Smoke test: المرحلة 2

0. [ ] ادخل `/dashboard/profile`: ارفع صورة شخصية، تظهر فوق وفي الهيدر
0. [ ] من "الخبرات" أضف خبرتين، ومن "معرض الأعمال" أضف عملاً بصورة
0. [ ] افتح "عرض ملفي العام": الاسم والصورة والتبويبان والإحصائيات تظهر، ولا يظهر بريدك ولا جوالك

بعد `php artisan migrate` وتشغيل السيرفرين:

1. [ ] سجّل حساب فريلانسر جديد. فوق لوحتي يظهر شريط "لم يتم تأكيد بريدك"
2. [ ] افتح `backend\storage\logs\laravel.log`، انسخ رابط `verify-email` وافتحه. تظهر "تم تأكيد بريدك"، والشريط يختفي
3. [ ] من "الملف الشخصي": املا البيانات واختار مهارات واحفظ. اعمل Refresh: البيانات لازم تفضل
4. [ ] من "الأمان": غيّر كلمة المرور (جرّب الحالية غلط الأول: لازم تطلع رسالة)
5. [ ] فعّل التحقق بخطوتين: امسح الـ QR بتطبيق Google Authenticator، ادخل الرمز، احفظ رموز الاسترداد
6. [ ] سجّل خروج ثم دخول: لازم يطلب رمز التحقق (والـ Authenticator الحقيقي هو اللي بيتجرّب عندك بس)
7. [ ] "نسيت كلمة المرور": ادخل بريدك، ستصلك رسالة برمز من 6 أرقام (أو من ملف اللوج في وضع التطوير)، أدخل الرمز وكلمة مرور جديدة، ثم سجّل دخولًا بها. الرمز صالح 10 دقائق ويُستخدم مرة واحدة وله 5 محاولات.
8. [ ] تسجيل الخروج صار داخل **الإعدادات** (آخر القائمة الجانبية) وليس في الهيدر
9. [ ] زر **English** في الهيدر: الصفحة تتحول إلى `/en` والاتجاه من اليسار لليمين، وزر **العربية** يرجعك لنفس الصفحة
8. [ ] افتح الموقع من متصفحين: في "الأجهزة المسجّلة" يظهر الجهازين، وإنهاء الجلسة بيطلّع المتصفح التاني
9. [ ] كل النصوص بالفصحى

## Smoke test: المرحلة 1

شغّل الاتنين (السيرفر والموقع) وجرّب بالترتيب:

1. [ ] http://localhost:8000/api/v1/health يطلع JSON فيه `"status":"ok"` و `"database":"up"`
2. [ ] http://localhost:3000 تفتح الصفحة الرئيسية بالعربي (من اليمين للشمال) وتظهر الأيقونة والاسم "شغّلني"
3. [ ] اضغط على روابط الهيدر (التصنيفات، إزاي بتشتغل) ينزل للجزء الصح
4. [ ] دوس "إنشاء حساب"، اختار **فريلانسر**، املا البيانات (كلمة المرور فيها حروف وأرقام، 8 على الأقل)، دوس "إنشاء الحساب". المفروض يفتح صفحة "أهلًا ..." ويظهر "فريلانسر"
5. [ ] دوس "تسجيل الخروج". ترجع للرئيسية والهيدر يرجع يعرض "تسجيل الدخول / إنشاء حساب"
6. [ ] دوس "تسجيل الدخول" بنفس الإيميل وكلمة المرور. تفتح لوحتي
7. [ ] جرّب كلمة مرور غلط. المفروض تظهر رسالة حمرا بالعربي
8. [ ] اعمل حساب تاني بنوع **عميل** بإيميل مختلف. في لوحتي يظهر "عميل"
9. [ ] حاول تسجل بنفس الإيميل مرة تانية. المفروض تظهر "مستخدم قبل كده"
10. [ ] افتح http://localhost/phpmyadmin وشوف جدول `users`: لازم تلاقي الحسابين، وكلمة المرور متشفرة (مش مقروءة)
11. [ ] قفل سيرفر Laravel (Ctrl+C) وجرّب تسجل دخول. المفروض رسالة "مش قادر أوصل للسيرفر" مش صفحة بيضا

لو أي خطوة فشلت: صوّر الشاشة وابعتلي، ولو فيه رسالة خطأ في الـ CMD ابعتها كمان.

## للمطوّرين

الاختبارات:

```
cd backend && php artisan test
cd frontend && npm test && npm run lint && npm run build
```

### هيكل الـ API (نسخة v1)

| الطريقة | المسار | الوصف |
|---|---|---|
| GET | `/api/v1/health` | حالة السيرفر وقاعدة البيانات |
| POST | `/api/v1/auth/register` | حساب جديد (`role`: client أو freelancer) |
| POST | `/api/v1/auth/login` | تسجيل دخول، يرجّع token |
| GET | `/api/v1/auth/me` | بيانات المستخدم (محتاج token) |
| POST | `/api/v1/auth/logout` | يلغي الـ token |
| GET | `/api/v1/conversations`, `/conversations/{id}?after=` | محادثاتي / رسائل محادثة (تعلّم المقروء) |
| POST | `/api/v1/conversations/{id}/messages` | إرسال رسالة |
| GET | `/api/v1/notifications`, `/notifications/summary` | الإشعارات / عدادات الهيدر |
| POST | `/api/v1/notifications/read-all`, `/notifications/{id}/read` | تحديد كمقروء |
| GET | `/api/v1/projects` | بحث وتصفح المشاريع (q, category, skill, budget_min, budget_max, sort, page) |
| GET | `/api/v1/projects/{id}` | تفاصيل مشروع |
| POST/PUT | `/api/v1/projects`, `/projects/{id}` | نشر/تعديل مشروع (أصحاب المشاريع) |
| POST | `/api/v1/projects/{id}/close` | إغلاق مشروع |
| GET/POST | `/api/v1/projects/{id}/proposals` | عروض المشروع (للمالك) / تقديم عرض (مستقل) |
| POST | `/api/v1/proposals/{id}/accept\|reject\|withdraw` | قبول/رفض/سحب عرض |
| GET | `/api/v1/account/projects`, `/account/proposals` | مشاريعي / عروضي |
| POST | `/api/v1/auth/forgot-password` | إرسال رمز الاستعادة (6 أرقام) إلى البريد |
| POST | `/api/v1/auth/reset-password` | تعيين كلمة مرور جديدة (البريد + الرمز + كلمة المرور) |
| POST | `/api/v1/auth/email/verify` | تأكيد البريد (رابط موقّع) |
| POST | `/api/v1/auth/email/resend` | إعادة إرسال رابط التأكيد |
| GET/PUT | `/api/v1/account/profile` | الملف الشخصي والمهارات |
| PUT | `/api/v1/account/password` | تغيير كلمة المرور |
| GET/DELETE | `/api/v1/account/sessions[/{id}]` | الأجهزة المسجّلة |
| POST/DELETE | `/api/v1/account/two-factor` | بدء/إيقاف التحقق بخطوتين |
| POST | `/api/v1/account/two-factor/confirm` | تأكيد التفعيل بالرمز |
| POST | `/api/v1/account/two-factor/recovery-codes` | رموز استرداد جديدة |
| GET | `/api/v1/skills` | قائمة المهارات |
| GET | `/api/v1/users/{id}` | الملف العام (بدون بريد أو جوال) |
| GET | `/api/v1/users/{id}/avatar` | الصورة الشخصية |
| GET | `/api/v1/portfolio/{id}/image` | صورة عمل من المعرض |
| POST/DELETE | `/api/v1/account/avatar` | رفع/حذف الصورة الشخصية |
| GET/POST/PUT/DELETE | `/api/v1/account/experiences[/{id}]` | الخبرات (للمستقل) |
| GET/POST/DELETE | `/api/v1/account/portfolio[/{id}]` | معرض الأعمال (للمستقل) |

### قرارات التصميم

- الـ token بيتخزن في cookie من نوع `httpOnly` عن طريق Next.js، فمفيش JavaScript في المتصفح يقدر يقراه.
- الدور (`role`) والحالة (`status`) مش بيتاخدوا من الطلب أبدًا، ومفيش تسجيل كـ admin من الـ API.
- محاولات الدخول والتسجيل محدودة (10 في الدقيقة).
- كل النصوص في `frontend/lib/i18n/ar.js` عشان نضيف الإنجليزي بعدين من غير ما نعدل الصفحات.

## Phase 9a additions: menu, freelancers, proposals, info pages, footer, home

New optional variables (`frontend/.env.local`, rebuild after changing):
- `NEXT_PUBLIC_CURRENCY` (default `USD`) and backend `WALLET_CURRENCY` (default `USD`). Project budget wording still says USD in some forms.
- `NEXT_PUBLIC_CONTACT_EMAIL`, `NEXT_PUBLIC_CONTACT_PHONE`, `NEXT_PUBLIC_CONTACT_ADDRESS`, `NEXT_PUBLIC_SOCIAL_*`: empty values show "to be added before launch". Nothing is invented.

New migration: `2026_12_03_210000_add_username_to_users` (run `php artisan migrate`).

Smoke checklist additions:
- Header avatar menu opens on hover (desktop) and tap (mobile); eye hides the balance; theme switch works; logout is inside the menu.
- `/freelancers`: filters (rate, skills), Clear buttons, sort, cards.
- `/dashboard/proposals` (freelancer): search, client, status filters, sort.
- Hamburger drawer: role-aware items, search, groups, closes with Esc or outside click, in Arabic and English.
- `/about /faq /guarantee /terms /privacy /help /business /contact`: terms, privacy and guarantee are drafts that need legal review. Unknown paths return 404.
- Home: stats, latest projects, scroll animation (off with reduced motion). Footer links and language switch.

## Phase 9b additions: real account pages, FAQ, flags

New migration: `2026_12_04_100000_add_invites_to_users` (invite code and referred-by). Run `php artisan migrate`.

New backend endpoints (all need login): `GET /api/v1/account/analytics`, `GET /api/v1/account/invites`, `POST /api/v1/wallet/withdraw` (test withdrawal from the internal balance, idempotent, disabled in production unless `WALLET_TEST_WITHDRAWALS=true`). `POST /auth/register` accepts an optional `ref` invite code.

New pages: `/dashboard/withdraw`, `/dashboard/analytics`, `/dashboard/invite`, `/dashboard/support`. FAQ has tabs and an accordion. Wallet, invoices, messages, notifications and the overview have summary cards, side panels and empty states.

Header: clicking the name/avatar opens the profile with a mouse. On touch the first tap opens the menu, which starts with "View profile".

Flags: images in `frontend/public/flags` (country-flag-icons 1.6.20, MIT, license in `public/flags/LICENSE.txt`). They are local files loaded lazily, with no CDN. Used on freelancer cards, public profiles, project pages, the profile form and the phone country picker.

Smoke checklist additions:
- Wallet: add test funds, then withdraw less than the balance; the balance and history update. Withdrawing more is refused.
- Invite: copy the link, open it in a private window, register; the new name appears in your invite list.
- Analytics shows only real numbers (zeros for a new account).
- Phone country picker: search by name or dial code, flags show on Windows.

## الملفات والمحادثات (المرحلة 9)

- **مرفقات المشروع:** تُرفع بعد إنشاء المشروع إلى `POST /api/v1/projects/{id}/files` (حتى 8 ملفات، 10 ميغابايت للملف: صور، PDF، أوفيس، نصوص، ZIP). تُخزَّن في القرص الخاص `storage/app/private` بأسماء عشوائية، وتُنزَّل عبر `GET /projects/{id}/files/{fileId}` للمستخدم المسجّل فقط.
- **مرفقات المحادثة:** صور وملفات ورسائل صوتية (حتى 5 ميغابايت للصوت) عبر `POST /conversations/{id}/messages` (multipart)، وتنزيلها عبر `GET /messages/{id}/attachment` لطرفي المحادثة فقط.
- **الرسائل الصوتية** تحتاج إذن الميكروفون من المتصفح (يعمل على `localhost` وعلى HTTPS).
- **من يراسل من:** صاحب المشروع يراسل المتقدّم دائمًا. المستقل لا يرى المحادثة ولا يكتب فيها إلا بعد أن يراسله صاحب المشروع أو يقبل عرضه.
- نسبة العمولة المعروضة في نموذج العرض تأتي من `PLATFORM_COMMISSION` وهي قيمة مؤقتة تحتاج مراجعة مختصين قبل أي أموال حقيقية.

### قائمة فحص إضافية
- [ ] انشر مشروعًا مع صورة وملف PDF وتأكد من ظهورهما في تبويب الملفات وتنزيلهما.
- [ ] من حساب مستقل: قدّم عرضًا من النموذج داخل الصفحة وتأكد أنّ زر المراسلة لا يظهر لك.
- [ ] من حساب صاحب المشروع: راسل المتقدّم، أرسل صورة وملفًا وتسجيلًا صوتيًا، ثم افتح المحادثة من حساب المستقل.

### المحادثة بنمط واتساب
رد على رسالة، نسخ، تعديل (15 دقيقة)، حذف عندي، حذف للجميع (ساعة)، تفاعل برمز تعبيري، علامات الإرسال والتسليم والقراءة، فواصل الأيام، مؤشر "يكتب الآن"، رسائل صوتية (اضغط مطولًا للتسجيل واسحب للإلغاء، أو انقر نقرة سريعة لتثبيت التسجيل)، وسحب وإفلات الملفات. يتم تحديث المحادثة كل 3 ثوانٍ (استطلاع دوري وليس اتصالًا لحظيًا).

### دورة الدفع والتسليم (داخلية وتجريبية)
تمويل المرحلة من المحفظة إلى الضمان، ثم تسليم المستقل مع ملاحظات، ثم يعتمد العميل ويُفرج عن المبلغ (مع خصم عمولة المنصة وإظهارها) أو يطلب تعديلًا فتعود المرحلة إلى "ممولة" ليسلّم المستقل مجددًا. الاسترداد الفوري متاح قبل التسليم فقط. لكل مرحلة سجل زمني يراه الطرفان. المسارات: `POST /api/v1/milestones/{id}/submit` و`/revision` (حقل `note`). كل شيء يحتاج مراجعة متخصصين قبل أي أموال حقيقية.

### طرق الدفع والأمان
صفحة `/dashboard/payment-methods`. لا تُحفظ أرقام البطاقات أبدًا: يُحفظ رمز البوابة ونوع البطاقة وآخر 4 أرقام والانتهاء. البوابة الحالية `sandbox` (تجريبية)، وهيكل Paymob غير موصول (`PAYMENT_GATEWAY`, `PAYMENT_WEBHOOK_SECRET` في `.env`). السحب وتغيير طرق الدفع يتطلبان كلمة المرور (+ رمز 2FA إن كان مفعّلًا).

### النزاعات وصفحات المدير
يمكن لأي طرف في الصفقة فتح نزاع على مرحلة ممولة أو مسلَّمة، فتُجمَّد الأموال في الضمان ويضيف الطرفان أدلة نصية. يقرر المدير: صرف للمستقل (بعد العمولة) أو إعادة للعميل، من `/dashboard/admin/disputes`. أرباح المنصة (سجل العمولات والأموال المحتجزة) في `/dashboard/admin/earnings`. لا يمكن التسجيل كمدير. لإنشاء مدير محليًا نفّذ في مجلد backend:
`php artisan tinker --execute="$u=App\Models\User::where('email','you@example.com')->first(); $u->role=App\Enums\UserRole::Admin; $u->save();"`
(في CMD استبدل علامات الاقتباس حسب الحاجة.) الأدلة نصية فقط حاليًا، وقرار النزاع يحتاج سياسة وقواعد قانونية قبل أي أموال حقيقية.

### الأمان
راجع `SECURITY.md` لما هو منفَّذ وما يحتاج مراجعة خارجية. في الإنتاج اضبط `APP_DEBUG=false`.

## Unified accounts, admin and saved items (phase 9)

- One account type: every member can post projects and bid on others' projects. Roles are per project (owner = client, accepted bidder = freelancer). A member cannot bid on their own project.
- Run `php artisan migrate` after updating (adds saved items and converts old client/freelancer accounts to members; not reversible).
- Admin accounts are created only locally, never from signup: `php artisan shaghalny:admin you@example.com` (the user must exist and have a verified email; at most 2 admins; `--revoke` removes the role, the last admin cannot be removed). Only admins see platform earnings (commission ledger, held funds).
- Search and filters ignore Arabic variants (أ إ آ ا, ي ى, ة ه, ؤ و, ئ, tashkeel, tatweel) on backend and frontend.
- Freelancer browse has country and minimum-rating filters. Saved page: `/dashboard/saved`.
- Payments remain a sandbox: only published test cards, only a token is sent. Needs specialist and security review before real money.
- Accepting an offer without payment stages creates one stage "الدفعة الكاملة" for the full price (old accepted offers are backfilled by the migration). The project owner can add, rename, change or delete unfunded stages (total never above the offer price); funded stages are locked.

- **الرسائل والإشعارات (نمط واتساب):** قائمة محادثات مجمّعة لكل شخص/مشروع مع شارة خضراء بعدد غير المقروء؛ فتح المحادثة يصفّر الشارة وشارة الجرس. الإشعارات مجمّعة حسب اليوم، والنقر على إشعار يعلّمه مقروءًا. رسائل الدردشة لا تُحتسب في الجرس بل في أيقونة الرسائل.

- **المستقلون والمحفوظات والدردشة:** بطاقة المستقل كبيرة بعرض الصف (صورة، توثيق، تقييم، أعمال منجزة، نسبة الإنجاز، الدولة، سعر الساعة، نبذة، مهارات) وتُستخدم نفسها في المحفوظات؛ المشاريع المحفوظة تستخدم بطاقة المشروع. قائمة الإعدادات تُخفى في صفحات مشاريعي وعروضي والمحفوظات والرسائل. الدردشة بلوحتين: قائمة المحادثات وبجانبها المحادثة (على الجوال لوحة واحدة في كل مرة).

- **الدردشة والأعمال والعروض:** الدردشة تُفتح فورًا (جلب من المتصفح مع ذاكرة مؤقتة وتهيئة مسبقة عند تمرير المؤشر)، وشريط الكتابة ثابت دائمًا، ولوحة جانبية بمعلومات الطرف الآخر والمشروع. صفحتا أعمالي وعروضي في الشريط العلوي وليستا في قائمة الإعدادات.
