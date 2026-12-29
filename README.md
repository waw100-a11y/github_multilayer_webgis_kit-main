# حزمة خريطة متعددة الطبقات لـ GitHub Pages

## طريقة التشغيل على GitHub (بدون أي برامج):
1. أنشئ مستودعاً جديداً (Repository) في GitHub واجعله **Public**.
2. ارفع ملف `index.html` ومجلد `data/` كاملاً كما هو.
3. فعّل **GitHub Pages** من: `Settings → Pages → Branch: main → Save`.
4. افتح الرابط الحي الذي يظهر لك؛ ستجد جميع الطبقات محمّلة مع أزرار الإظهار/الإلغاء وشريط الشفافية.

## ملفات البيانات المستقلة داخل مجلد data/:
- `centers.geojson`: طبقة المراكز (تُدمج تلقائياً مع `centers_metadata.csv` عبر الحقل `id`).
- `zones.geojson`: طبقة مضلعات نطاقات التغطية.
- `incidents_spatial.csv`: طبقة نقاط مكانية مباشرة من ملف CSV (`lat, lon`).
- `centers_metadata.csv`: جدول بيانات وصفية يُربط تلقائياً بطبقة المراكز.
