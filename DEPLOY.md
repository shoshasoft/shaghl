# النشر التجريبي (Render) — بدون أموال حقيقية

## الخلفية (Docker Web Service)
- Root Directory: `backend`
- Dockerfile Path: `./Dockerfile`  (نسبي إلى Root Directory، لا تكتب backend/ فيه)
- Health Check Path: `/up`
- المتغيرات (الأسماء فقط، القيم يضيفها المالك):
  - `APP_KEY` (يُولَّد محليًا: `php artisan key:generate --show` داخل backend)
  - `APP_ENV=production`, `APP_DEBUG=false`, `APP_URL` (رابط الخدمة)
  - `DB_CONNECTION` و`DB_URL` (رابط قاعدة البيانات)
  - `CACHE_STORE=database`, `SESSION_DRIVER=database`, `QUEUE_CONNECTION=sync`, `MAIL_MAILER=log`
  - `PAYMENT_GATEWAY=sandbox`, `PLATFORM_COMMISSION=0.10`
  - `WALLET_TEST_DEPOSITS=true`, `WALLET_TEST_WITHDRAWALS=true` (في الإنتاج تكون معطلة افتراضيًا، وهما للتجربة فقط)
  - عند استخدام TiDB فقط: `MYSQL_ATTR_SSL_CA=/etc/ssl/certs/ca-certificates.crt`

## الواجهة (Node Web Service)
- Root Directory: `frontend`، Build: `npm install && npm run build`، Start: `npm start`
- المتغيرات: `API_URL=https://<رابط-الخلفية>/api/v1`، و`NODE_VERSION=22` (أو أعلى)، اختياريًا `NEXT_PUBLIC_SITE_URL`.

## قيود الخطة المجانية
الخدمات تنام بعد 15 دقيقة بلا طلبات (أول طلب بطيء)، والملفات المرفوعة (مرفقات المحادثة والملفات) تُمحى عند كل إعادة نشر أو إعادة تشغيل لأن القرص مؤقت.
