# المعمارية التفصيلية للنظام (Architecture)

## 1. فلسفة التصميم: Single-Tenant Modular Monolith

اختير أسلوب **Modular Monolith** لكل متجر مستقل للأسباب التالية:
- **عزل كامل للبيانات:** لكل عميل/براند قاعدة بيانات ومفاتيح تشفير وإعدادات مستقلة.
- **سرعة التطوير والنشر:** نشر خدمة واحدة متماسكة بدل تعقيد إدارة عشرات الـ Microservices.
- **مرونة التحول التجاري:** نفس الكود يشغّل متجراً أونلاين فقط، أو كاشير فقط، أو نظاماً هجيناً (`Hybrid`) عبر Feature Flags من قاعدة البيانات.

---

## 2. طبقات الباك اند (`ASP.NET Core 8`)

<p align="center">
  <img src="../assets/architecture-diagram.jpg" alt="OrderShop System Architecture" width="100%" />
</p>

```mermaid
flowchart TB
    API["API Layer<br/>Controllers, Guards, Rate Limiting, SEO, Webhooks"]
    CORE["Core Layer<br/>Entities, Enums, Module Keys, Permissions, Interfaces"]
    INFRA["Infrastructure Layer<br/>EF Core, Migrations, Vault, Outbox, Backup, Services"]
    DB[("PostgreSQL 17")]

    API --> CORE
    API --> INFRA
    INFRA --> CORE
    INFRA --> DB
```

- **Core:** الكيانات الأساسية (المنتجات، الفروع، المخزون، الطلبات، المحفظة، الولاء، التوليفات، القنوات)، ثوابت الموديولز (`AppModuleKeys`)، الصلاحيات الدقيقة (`PermissionKeys`)، وقواعد العمل.
- **Infrastructure:**
  - `AppDbContext` وEF Core Migrations على PostgreSQL 17.
  - `FeatureGateService`: التحقق اللحظي من تفعيل الموديول ومن توافقه مع وضع التشغيل الحالي.
  - `QuotaService`: فرض حدود الموارد التي يضبطها السوبر أدمن (فروع، منتجات، تصنيفات، موظفين، أجهزة كاشير، رسائل يومية/شهرية...).
  - `InventoryService`: خصم وإرجاع وحجز وتحويل المخزون مع حماية التزامن (`RowVersion`).
  - `DatabaseBackupService`: نسخ احتياطي يومي مضغوط مع تنزيل واسترجاع.
  - `OutboxProcessorHostedService` و`AutomationHostedService`: تنفيذ الإشعارات والمهام الخلفية بآلية إعادة محاولة (Retry/Backoff).
- **API:** Controllers مقسّمة حسب المجال، فلاتر `[RequireModule]` و`[RequirePermission]`، `PlatformControl API` للربط المركزي الخارجي، وطبقة SEO ديناميكية (`sitemap.xml`, `robots.txt`, JSON-LD Schema.org).

---

## 3. معمارية الواجهة الأمامية (`Flutter`)

تعمل الواجهة من قاعدة كود واحدة لـ **Web SPA** و**Android** و**iOS** مع تصميم **Arabic-First RTL** ودعم **English LTR** والوضع الداكن كوضع افتراضي.

- **`core/`:** طبقة الإقلاع (`Bootstrap`)، إدارة الجلسات والتجديد الصامت (`Refresh Rotation`)، التخزين المحلي السريع (`Cache-First`)، الترجمة، والإشعارات الحية.
- **`brand/` (محرك White-Label):**
  - `BrandTokens`: الألوان، الخطوط، الزوايا، وظلال الواجهة.
  - `Profiles`: ملف هوية مستقل لكل براند (أول ملف: `SkettoCoffeeProfile`).
  - `Templates`: قوالب بطاقات المنتجات والعناصر القابلة للتبديل دون المساس بمنطق العمل.
- **`features/`:** وحدات واجهة مفصولة لكل دور:
  - **Storefront:** المتجر، البحث الذكي، المنتجات المقترحة تلقائياً، السلة وتعديل المنتج داخلها، Checkout، وإعادة آخر طلب.
  - **Customer Hub:** الطلبات، العناوين، المحفظة وكروت الهدايا، نقاط الولاء، والمفضلة.
  - **Custom Blends:** مصمم توليفات القهوة بالجرام.
  - **POS & Online Desk:** شاشة الكاشير السريعة، المطبخ/الباريستا (KDS)، طابور الأوفلاين المحلي، ماسح الباركود بالكاميرا، وشاشة طلبات الأونلاين المخصصة.
  - **Store Admin:** إدارة الطلبات والإيصالات، الكتالوج والمنتجات والمخزون، العروض والكوبونات، التقارير، وسجل التدقيق.
  - **Super Admin:** لوحة قيادة تنفيذية من 5 تبويبات سفلية (الإعدادات، الرسائل، الحسابات، الحدود، المؤسسية).

---

## 4. بوابة واتساب والرسائل

تعمل بوابة واتساب كحاوية Node.js مستقلة مع تخزين دائم لجلسة الربط خارج صورة الحاوية (`Volume`)، وتتواصل مع الـ API عبر شبكة داخلية معزولة ومصادقة بمفتاح سري مشترك. كما تدعم المنصة مزود SMS خارجي مع تتبع الاستهلاك اليومي والشهري ورصيد الرسائل والتنبيه التلقائي عند الانخفاض.

---

## 5. تدفق الإقلاع والأداء (SPA Speed)

1. يعرض التطبيق الواجهة فوراً بالاعتماد على كاش محلي للكتالوج وحالة `Bootstrap`.
2. يزامن البيانات الحديثة في الخلفية بدون حجب الشاشة (`refreshInPlace`).
3. يستخدم تحميل كسول (Deferred/Lazy loading) للشاشات الثقيلة مثل الإدارة والكاشير لتقليل وقت الفتح الأول.
4. تُقدَّم أصول الويب والخطوط محلياً بدون اعتماد على CDNs خارجية لمنع أخطاء CSP وتحسين سرعة الفتح.
