# تعليمات التحديث الديناميكي (Refresh Instructions) – Olist Power BI

## 1. كيف تم إعداد التقرير ليكون ديناميكياً؟
جميع استعلامات Power Query في ملف `PowerQuery_M_Scripts.pq` مربوطة بالملفات المنظفة والمعتمدة (`Master_Dataset/*.csv` و`Cleaned_Data/*.csv`) باستخدام Parameter اسمه **`pBaseFolder`**:
- القيمة الحالية: `C:\Users\alzahraa\Downloads\nti2027`
- لو نقلت مجلد المشروع لأي مكان تاني على جهازك أو جهاز زميلك، كل اللي عليك تعمله في Power BI Desktop:
  `Home → Transform Data → Edit Parameters` ← غير مسار `pBaseFolder` ← اضغط **Refresh**.

---

## 2. ماذا يحدث عند إضافة صفوف جديدة أو تحديث البيانات؟
1. **تحديث الملفات المصدرية:** عند استبدال أو تحديث ملفات CSV في `Master_Dataset/` أو `Cleaned_Data/` بنفس أسماء الأعمدة والضغط على **Refresh** في Power BI:
   - بتتحدث جداول `Fact_Order_Items` و`Fact_Payments_Summary` و`Fact_Reviews_Summary` و`Dim_Orders` تلقائياً.
   - جدول **`Dim_Date`** مكتوب بدالة `DateTime.LocalNow()` فبيمدّ التواريخ ديناميكياً لحد تاريخ اليوم.
   - جميع معادلات **DAX Measures** (مثل `Product Sales`, `Unique Orders`, `Late Delivery Rate %`) بتعيد الحساب فوراً على البيانات الجديدة.
2. **حماية ضد الأخطاء:**
   - لو أضيف طلب جديد له أكتر من دفعة في `Payments_Summary.csv`، هيفضل صف واحد في `Fact_Payments_Summary` ومش هيكرر المبيعات.
   - لو زادت فئات جديدة، هتظهر تلقائياً في `Dim_Products` والرسوم المرتبطة بيها.

---

## 3. القيود والاعتبارات التقنية (Limitations & Gateway)
1. **تغيير مسار الملفات المحلية (Local File Paths):**
   - لأن الملفات مخزنة محلياً (`File.Contents`), لو فتحت التقرير على جهاز تاني بدون تعديل `pBaseFolder` هيظهر خطأ `Could not find file`.
2. **النشر على Power BI Service والتحديث المجدول (Scheduled Refresh & Gateway):**
   - عند نشر التقرير على **Power BI Service (app.powerbi.com)**، السحابة لا تستطيع الوصول مباشرة لمجلد على جهازك الشخصي (`C:\Users\...`).
   - لتشغيل **Scheduled Refresh** على Power BI Service، لازم أحد حلين:
     1. تثبيت **On-Premises Data Gateway (Standard أو Personal Mode)** على جهاز شغال وقت التحديث وربط الـ Dataset به.
     2. أو رفع ملفات CSV على **SharePoint / OneDrive for Business** وتعديل المصدر من `File.Contents` إلى `SharePoint.Files` أو `Web.Contents` (وهنا مش هتحتاج Gateway).
3. **تنبيه تعديل الهيكل (Schema Changes):**
   - لو تم تغيير اسم عمود في CSV (مثلاً تغيير `Order_Value` إلى اسم آخر)، خطوة `ChangedType` في Power Query هتتوقف وتحتاج تعديل الاسم يدوياً.
