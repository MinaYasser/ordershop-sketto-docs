# OrderShop — منصة تجارة إلكترونية ونقاط بيع (POS) White-Label

> توثيق عام شامل يشرح فكرة ومعمارية وموديولز منصة **OrderShop** (النسخة المطبَّقة حالياً: **Sketto Coffee**) بدون كشف أي كود مصدري أو أسرار أو إعدادات داخلية.

[![Backend](https://img.shields.io/badge/Backend-ASP.NET%20Core%208-512BD4)](#التقنيات-المستخدمة)
[![Frontend](https://img.shields.io/badge/Frontend-Flutter%20(Web%20SPA%20%7C%20Android%20%7C%20iOS)-02569B)](#التقنيات-المستخدمة)
[![Database](https://img.shields.io/badge/Database-PostgreSQL%2017-336791)](#التقنيات-المستخدمة)
[![Deployment](https://img.shields.io/badge/Deploy-Docker%20%2B%20Nginx-2496ED)](#دليل-التشغيل-والنشر)

---

## فكرة المشروع

**OrderShop** هي نواة **Single-Tenant Modular Monolith** قابلة لإعادة الاستخدام (**White-Label**) لبناء متجر إلكتروني + نظام نقاط بيع (**POS**) + لوحة إدارة + لوحة تحكم مالك المنصة (**Super Admin**) من قاعدة كود واحدة.

صُممت المنصة لتعمل بثلاثة أوضاع تشغيل قابلة للتبديل لحظياً من لوحة الـ Super Admin:
- **OnlineOnly:** متجر إلكتروني وتطبيق عملاء فقط.
- **PosOnly:** نظام كاشير وفروع وورديات ومطبخ/باريستا فقط.
- **Hybrid:** تشغيل المتجر الأونلاين والكاشير معاً بمخزون وتقارير مترابطة أو معزولة حسب الصلاحية.

---

## النظرة المعمارية السريعة

```mermaid
flowchart LR
    U["العملاء (Web / Mobile)"] --> N["Nginx Reverse Proxy + HTTPS"]
    S["الكاشير / الموظفون / الإدارة"] --> N
    SA["السوبر أدمن"] --> N

    N --> WEB["Flutter Web SPA"]
    N --> API["ASP.NET Core 8 Web API"]

    API --> DB[("PostgreSQL 17")]
    API --> WA["WhatsApp Gateway"]
    API --> SMS["SMS Provider"]
    API --> PAY["Payment Gateways / Receipts"]
    API --> DP["DataProtection Vault"]
    API --> BK["Automated DB Backups"]
```

---

## التقنيات المستخدمة

| الطبقة | التقنية | الدور |
| :--- | :--- | :--- |
| **Backend API** | ASP.NET Core 8 + EF Core 8 | نواة الأعمال، الحماية، RBAC، الموديولز، Webhooks، والتقارير |
| **Database** | PostgreSQL 17 | تخزين البيانات، Migrations، فهارس الأداء، والتحكم في التزامن |
| **Frontend** | Flutter (Web SPA + Android + iOS) | واجهة موحّدة بهوية White-Label قابلة للتبديل وسرعة SPA |
| **Messaging** | WhatsApp Gateway + SMS + Push | إرسال الإشعارات وOTP واسترجاع السلات مع Outbox Retry |
| **Security** | JWT + Refresh Rotation + 2FA + DataProtection | مصادقة مؤسسية وتشفير أسرار البوابات |
| **Infrastructure** | Docker Compose + Nginx + HTTPS | عزل الخدمات وتشغيل مستقر مع نسخ احتياطي دائم |

---

## أبرز المزايا التي تميز المنصة

- **نظام 26+ موديول قابل للتشغيل/الإيقاف** لكل متجر من لوحة **Super Admin** مع حماية فعلية على مستوى الـ API (`403 MODULE_DISABLED`).
- **توليفات قهوة مخصصة بالجرام (Custom Blends):** اختيار أصناف البن، تحديد الجرامات لكل صنف، درجة التحميص، حساب السعر تلقائياً، وخصم المخزون الفعلي.
- **بيع بالقطعة / الكيلو / الجرام:** مع حدود دنيا وخطوات وزن مرنة وحساب دقيق في السلة والـ Checkout والكاشير.
- **قناة عرض لكل منتج (`All` / `OnlineOnly` / `PosOnly`)** مع مخزون مستقل لكل فرع وتنبيهات انخفاض المخزون.
- **ترقيم طلبات متسلسل يبدأ من `#1`** وفواتير احترافية وبوليصة شحن وطباعة إيصال حراري (POS).
- **مراجعة إيصالات التحويل (فودافون كاش / إنستا باي / تحويل بنكي)** مع تأكيد فوري ينقل الطلب مباشرة إلى **قيد التجهيز (`Preparing`)**.
- **أتمتة مؤسسية:** استرجاع السلات المتروكة تلقائياً (WhatsApp ثم SMS عند التعذر)، إعادة آخر طلب بضغطة واحدة، تنبيه انتهاء صلاحية الدفعات، شاشة مراقبة صحة النظام، ونسخ احتياطي يومي مضغوط لقاعدة البيانات.

---

## خريطة التوثيق

| الملف | المحتوى |
| :--- | :--- |
| [ARCHITECTURE.md](docs/ARCHITECTURE.md) | المعمارية التفصيلية، طبقات الباك اند والفرونت اند، محرك White-Label، وتدفق البيانات |
| [MODULES.md](docs/MODULES.md) | الدليل الكامل لجميع الموديولز الـ 26+ عبر المراحل الثلاث وأوضاع التشغيل |
| [ROLES_AND_WORKFLOWS.md](docs/ROLES_AND_WORKFLOWS.md) | مصفوفة الأدوار والصلاحيات، دورة حياة الطلب، الدفع، الكاشير، الـ QR، والتوليفات |
| [ENTERPRISE_AND_SECURITY.md](docs/ENTERPRISE_AND_SECURITY.md) | الأمان، التشفير، طابور المهام (Outbox)، النسخ الاحتياطي، المراقبة، وسجل التدقيق |
| [DEPLOYMENT_GUIDE.md](docs/DEPLOYMENT_GUIDE.md) | دليل استضافة عام عبر Docker Compose وNginx وHTTPS ومتغيرات البيئة |

---

## ملاحظة حول الخصوصية والأمان

هذا المستودع مخصص **للتوثيق فقط (Documentation-Only)**.
لا يحتوي على الكود المصدري أو بيانات اعتماد أو مفاتيح تشغيل أو روابط/عناوين داخلية خاصة بالإنتاج.
