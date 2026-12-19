<div align="center" dir="rtl">
  <img src="./docs/assets/insight-sync-github-banner.png" alt="INSIGHT Sync Banner" width="100%" />
  <h1>INSIGHT SYNC (v2.2.0)</h1>
  <p><strong>منصة مزامنة الملفات الذكية، والنقل الفائق Super Copy، والنسخ الاحتياطي المشفر محلياً وسحابياً (.NET 10)</strong></p>
  <p>
    <a href="./README.md">English</a> ·
    <a href="https://software.insight-ye.com/software/insight-sync">صفحة المنتج الرسمية</a> ·
    <a href="https://github.com/alarifi/insight-sync/releases">إصدارات GitHub</a>
  </p>
</div>

---

<div dir="rtl">

## نظرة عامة
**INSIGHT SYNC** هو برنامج سطح مكتب لويندوز مبني على **NET 10 (WPF).** يجمع بين **المزامنة الآمنة للمجلدات**، ووحدة **Super Copy** للنقل السريع متعدد الوجهات وأجهزة الهاتف (`MTP`)، ومحرك **Backup & Restore** المتكامل للنسخ الاحتياطي المحلي والسحابي المشفر في واجهة موحدة.

- **الإصدار والحالة:** `v2.2.0` — **إصدار مستقر** (محدّث إلى **.NET 10 LTS**)

---

## ما الجديد في الإصدار v2.2.0
- **الترقية إلى .NET 10 LTS (`net10.0-windows`):** أداء أسرع ودعم طويل الأمد متوافق مع ويندوز 10 و11.
- **إطلاق محرك النسخ الاحتياطي الكامل (`Backup`):**
  - **ثلاثة أوضاع للنسخ:** نسخ الملفات والمجلدات (تزايدي)، لقطات الأقراص والملفات المفتوحة عبر **Windows VSS**، والنسخ السحابي (**Cloud Backup**).
  - **التكامل السحابي عبر `rclone.exe` المدمج:** دعم **Google Drive وOneDrive وDropbox وAmazon S3 وBackblaze B2 وWebDAV** من نافذة **Connect Cloud**، مع دعم إدخال **`OAuth Client ID / Client Secret`** لتجنب خطأ جوجل `403: rate_limit_exceeded`.
  - **تشفير `AES-256` وضغط البيانات:** تشفير النسخ محلياً (`AES-256-CBC` + `PBKDF2 SHA-256`) قبل حفظها محلياً أو رفعها للسحابة.
  - **هيكلة مجلدات منظمة ومقروءة:** حفظ اللقطات داخل `INSIGHT_SYNC_BACKUP\[اسم المهمة]\Snapshot_YYYY-MM-DD_HH-mm-ss\`.
  - **الجدولة وسياسة الاحتفاظ:** نسخ تلقائي مجدول (*كل ساعة / يومياً / أسبوعياً*) مع حذف اللقطات الأقدم تلقائياً (`Keep Last N Snapshots`).
  - **استعادة ذكية (`Restore & Logs`):** عرض اللقطات المحلية والسحابية مع تفاصيل المصادر والحجم، والاستعادة إلى **المسار الأصلي** (مع إعادة إنشاء المجلدات المحذوفة تلقائياً) أو إلى **مجلد مخصص**.
- **وحدة Super Copy:** نقل سريع متعدد المصادر والوجهات (`1→1`، `1→N`، `N→1`) ودعم أجهزة الأندرويد عبر USB (`MTP`).
- **عرض مهام الباك اب في الشاشة الرئيسية:** ظهور ملفات الباك اب المحفوظة (`[Backup]`) في جدول المهام الرئيسي مع الحالة وآخر تشغيل.
- **فاحص التحديثات التلقائي:** يتحقق من إصدارات GitHub عند التشغيل وينبّه المستخدم بوجود نسخة جديدة مع رابط التحميل المباشر.
- **تحديث دليل المستخدم (`INSIGHT_SYNC_User_Guide.pdf`):** 31 صفحة تشمل Sync وSuper Copy وBackup وGoogle Drive OAuth وكلمات مرور التشفير والاستعادة.

---

## لقطات من الواجهة

### الواجهة الرئيسية (`v2.2.0`)
<img src="./dashboard.png" alt="INSIGHT SYNC Dashboard" width="100%" />

### مساحة عمل Super Copy
<img src="./super_copy.png" alt="INSIGHT SYNC Super Copy" width="100%" />

### مساحة عمل Backup
<img src="./backup_workspace.png" alt="INSIGHT SYNC Backup Workspace" width="100%" />

### الاستعادة وسجل العمليات (`Restore & Logs`)
<img src="./backup_restore.png" alt="INSIGHT SYNC Restore and Logs" width="100%" />

### إعداد المهام (`Task Setup`)
<img src="./task_setup.png" alt="INSIGHT SYNC Task Setup" width="100%" />

---

## التحميل المباشر والتحقق من السلامة (SHA-256)
| النسخة | رابط التحميل | الحجم | بصمة SHA-256 |
|---|---|---|---|
| **ملف التثبيت (Setup)** | [INSIGHT_SYNC_Setup_v2.2.0.exe](https://github.com/alarifi/insight-sync/releases/download/v2.2.0/INSIGHT_SYNC_Setup_v2.2.0.exe) | 28.62 MB (30,006,365 بايت) | `1b090ae90b81f559c6722d2c1fb2ce59cda2e8167c0499d664fd8204db4919fc` |
| **النسخة المحمولة (Portable)** | [INSIGHT_SYNC_Portable_v2.2.0.zip](https://github.com/alarifi/insight-sync/releases/download/v2.2.0/INSIGHT_SYNC_Portable_v2.2.0.zip) | 35.46 MB (37,185,927 بايت) | `708f5a5f75d5a5fa5dbfc9f86a1a81a06d2e2a3498f58434ff62c2fceca62ea4` |

> **ملاحظة:** الحزمتان تتضمنان `embedded\rclone.exe` للنسخ السحابي ودليل المستخدم المحدّث `INSIGHT_SYNC_User_Guide.pdf`.

---

## متطلبات التشغيل
- **نظام التشغيل:** Windows 10 / Windows 11 (64-bit)
- **بيئة التشغيل:** [.NET 10 Desktop Runtime (x64)](https://dotnet.microsoft.com/en-us/download/dotnet/10.0)

## تنبيهات مهمة
- **وضع Mirror Exact:** يحذف الملفات الزائدة في الوجهة لمطابقة المصدر — راجع شاشة **Mirror Safety Preview** دائماً قبل التنفيذ.
- **كلمة مرور التشفير AES-256:** لا يتم حفظها في السحابة؛ احتفظ بها في مكان آمن لأن فقدانها يمنع فك تشفير اللقطة.
- **لقطات VSS للملفات المفتوحة:** تتطلب تشغيل البرنامج **كـمسؤول (Run as administrator)**.

## الدعم والموقع الرسمي
- **الموقع الرسمي:** [https://software.insight-ye.com/software/insight-sync](https://software.insight-ye.com/software/insight-sync)
- **GitHub:** [InsightSoftwareHub](https://github.com/orgs/InsightSoftwareHub) · [alarifi/insight-sync](https://github.com/alarifi/insight-sync)

</div>
