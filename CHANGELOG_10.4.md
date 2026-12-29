# SmartStore 10.4

- versionName: 10.4 / versionCode: 100400
- إضافة شاشة إعداد المتجر عند أول تشغيل (app/src/main/java/com/smartstore/app/ui/setup/SetupStoreScreen.kt):
  اسم المتجر، نوع النشاط، العملة، اللغة، هاتف المتجر، العنوان مع تحديد الموقع.
- إضافة مكتبة play-services-location وصلاحيات الموقع في AndroidManifest.xml.

## لم يُنفذ بعد
- ربط الشاشة بـ MainActivity وحفظ الإعدادات (يلزم تحديد منطق أول تشغيل).
- نقل النصوص إلى strings.xml.
