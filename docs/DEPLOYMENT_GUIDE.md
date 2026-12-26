# دليل التشغيل والنشر العام (Deployment Guide)

> هذا دليل معماري عام يوضح خطوات تشغيل منصة **OrderShop** في بيئة استضافة ذاتية (**Self-Hosted**) باستخدام Docker Compose وNginx بدون أي بيانات إنتاج حقيقية.

---

## 1. المتطلبات الأساسية

- **Docker Engine** و**Docker Compose v2**.
- قاعدة بيانات **PostgreSQL 17** (ضمن شبكة Docker داخلية أو خادم مدار).
- **Nginx Reverse Proxy** مع شهادة **HTTPS/TLS** (مثل Let's Encrypt).
- دومين يشير إلى الخادم.

---

## 2. البنية التشغيلية للحاويات

```mermaid
flowchart TB
    Internet["Internet (HTTPS :443)"] --> Nginx["Nginx Reverse Proxy"]
    Nginx -->|"/"| Web["ordershop-web<br/>Flutter Web SPA"]
    Nginx -->|"/api/* & /uploads/* & /sitemap.xml"| Api["ordershop-api<br/>ASP.NET Core 8"]
    Api --> DB[("PostgreSQL 17")]
    Api --> WA["ordershop-whatsapp<br/>WhatsApp Gateway"]
    Api --> DP[("Volume: DataProtection Keys")]
    Api --> BK[("Volume: DB Backups")]
    Api --> UP[("Volume: Media Uploads")]
    WA --> WAA[("Volume: WhatsApp Auth Session")]
```

---

## 3. متغيرات البيئة المطلوبة (`.env`)

يُنشأ ملف `.env` انطلاقاً من `.env.example` على الخادم **فقط** ولا يُرفع أبداً إلى Git:

| المتغير | الوصف |
| :--- | :--- |
| `PUBLIC_DOMAIN` | الدومين العام للمتجر (مثال: `example.com`) |
| `PUBLIC_ORIGIN` | الرابط الكامل مع البروتوكول (مثال: `https://example.com`) |
| `DB_HOST` / `DB_PORT` | عنوان ومنفذ PostgreSQL |
| `DB_NAME` / `DB_USER` / `DB_PASSWORD` | اسم قاعدة البيانات وبيانات الاتصال بها |
| `JWT_SIGNING_KEY` | مفتاح عشوائي قوي لتوقيع JWT (32–64+ حرفاً) |
| `PAYMENT_WEBHOOK_SECRET` | سر التحقق من Webhooks بوابات الدفع |
| `SHIPPING_WEBHOOK_SECRET` | سر التحقق من Webhooks شركات الشحن |
| `WA_BRIDGE_SECRET` | سر المصادقة بين الـ API وبوابة واتساب |
| `GOOGLE_OAUTH_CLIENT_ID` | معرّف Google OAuth Web Client (اختياري) |

---

## 4. تشغيل المنصة

```bash
# 1) تجهيز ملف البيئة
cp .env.example .env
# ثم تعديل القيم السرية داخله

# 2) بناء وتشغيل الخدمات
docker compose up -d --build

# 3) التحقق من صحة الخدمة
docker compose ps
```

---

## 5. قائمة تحقق سريعة بعد التشغيل

- [ ] تفعيل **HTTPS** وتوجيه جميع طلبات HTTP إليه.
- [ ] التحقق من أن `OAuth Consent Screen` في Google Cloud بحالة **In Production** (وليس `Testing`) حتى يتمكن أي عميل من تسجيل الدخول.
- [ ] إضافة الدومين في `Authorized JavaScript Origins` و`CORS Allowed Origins`.
- [ ] حفظ **DataProtection Keys** و**Backups** و**Uploads** و**WhatsApp Auth Session** داخل Volumes دائمة.
- [ ] تغيير كلمات مرور جميع الحسابات الافتراضية فور التشغيل الأول.
- [ ] اختبار مسار `/health`، ومراجعة شاشة **مراقبة صحة النظام** في لوحة السوبر أدمن.
- [ ] اختبار أخذ نسخة احتياطية يدوية والتأكد من إمكانية تنزيلها.
