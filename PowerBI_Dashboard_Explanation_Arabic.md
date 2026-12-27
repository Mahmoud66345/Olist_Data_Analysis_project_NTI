# الشرح التفصيلي للوحة المعلومات – Olist Brazilian E-Commerce Power BI Dashboard

> **ملحوظة تقنية مهمة بشفافية:** برنامج Power BI Desktop مثبّت على الجهاز، لكن صيغة `.pbix` هي صيغة ثنائية مغلقة (Binary/VertiPaq) لا يمكن إنشاؤها برمجياً من سطر الأوامر بدون فتح واجهة البرنامج التفاعلية. لذلك جهزنا كل ملفات التنفيذ الرسمية لـ Power BI (`PowerQuery_M_Scripts.pq`, `Olist_Corporate_Theme.json`, `DAX_Measures.md`, `Data_Model_Documentation.md`)، ومعاها الداشبورد التفاعلية الكاملة (`Olist_Executive_BI_Dashboard.html`) كمرجع بصري وحسابي مطابق 100%.

---

## 1. مقدمة عن المشروع ونموذج البيانات

### ما هو مشروع Olist؟
**Olist** هي منصة تجارة إلكترونية برازيلية كبيرة بتربط آلاف البائعين (`3,095` بائع) بالعملاء في مختلف ولايات البرازيل (`27` ولاية). البيانات بتغطي الفترة من **سبتمبر 2016 إلى أكتوبر 2018**.

### ما الهدف من الداشبورد؟
تحويل البيانات المنظفة إلى تقرير تنفيذي احترافي يجاوب الإدارة على 4 محاور: الأداء التجاري العام، توزيع المبيعات والعملاء، أداء المنتجات والبائعين، وكفاءة التوصيل وتأثيرها على رضا العملاء.

### مصادر البيانات وتجهيزها
اعتمدنا على البيانات المنظفة والمعتمدة في `Master_Dataset/` و`Cleaned_Data/` (مش `raw_data/`):
- **`Master_Dataset/Olist_Master_Dataset.csv`** (`112,650` صفاً) — مستوى **بند الطلب (Order Item)**.
- **`Master_Dataset/Payments_Summary.csv`** (`99,440` صفاً) — مستوى **الطلب (Order)**.
- **`Master_Dataset/Reviews_Summary.csv`** (`98,673` صفاً) — مستوى **الطلب (Order)**.
- **`Cleaned_Data/`** (`Orders`, `Customers`, `Products`, `Sellers`, `Order Payments`).

### تصميم الـ Data Model والفرق بين الجداول الثلاثة
أهم قرار هندسي في المشروع هو **عدم دمج المدفوعات والتقييمات مباشرة داخل جدول بنود الطلبات (`Master_Dataset`)**:
- **`Master_Dataset` (`Fact_Order_Items`):** كل صف = منتج واحد داخل طلب. لو دمجنا معاه المدفوعات أو التقييمات، الطلب اللي فيه 3 منتجات هيتكرر مبلغ دفعه أو تقييمه 3 مرات (**Double Counting / Fan-out**).
- **`Payments_Summary`:** ملخص على مستوى `order_id` (`16,008,872.12` إجمالي المدفوعات).
- **`Reviews_Summary`:** ملخص على مستوى `order_id` (`4.09` متوسط التقييم العام).
- الربط في الـ Star Schema بيتم عبر **`Dim_Orders` (`order_id`)** بعلاقات **Single-Direction (`1:1` و `*:1`)** عشان كل جدول يفضل في مستواه الصحيح.

---

## 2. شرح الصفحات الأربع بالتفصيل

### الصفحة 01 — الأداء التنفيذي (`Executive Performance`)
- **الهدف والأسئلة:** إعطاء الإدارة صورة فورية عن حجم المبيعات والشحن والطلبات الفريدة، وهل المبيعات بتنمو شهرياً؟ وما هي أعلى الولايات وحالات الطلبات؟
- **الجداول والأعمدة:** `Fact_Order_Items` (`price`, `freight_value`, `Order_Value`, `Is_First_Item_In_Order`, `Purchase_Month`, `customer_state`, `order_status`).
- **الـ KPIs وDAX:**
  - `Product Sales = SUM(Fact_Order_Items[price])` ← **`R$ 13,591,643.70`**
  - `Freight Value = SUM(Fact_Order_Items[freight_value])` ← **`R$ 2,251,909.54`** (`14.2%` من قيمة الطلب)
  - `Total Order Value = SUM(Fact_Order_Items[Order_Value])` ← **`R$ 15,843,553.24`** *(تنبيه: ده مش ربح صافي لعدم وجود تكلفة شراء)*
  - `Unique Orders = SUM(Fact_Order_Items[Is_First_Item_In_Order])` ← **`98,666`** طلباً فريداً (أدق من `COUNTROWS` اللي بتطلع `112,650` بند)
  - `Items Sold = COUNTROWS(Fact_Order_Items)` ← **`112,650`**
  - `Average Order Value (AOV) = DIVIDE([Total Order Value], [Unique Orders], 0)` ← **`R$ 160.58`**
- **الرسوم البيانية (Visuals):**
  1. **Monthly Sales & Freight Trajectory (Line Chart):** بيوضح نمو المبيعات مقابل الشحن شهرياً (اخترنا Line Chart لأنه الأنسب للاتجاه الزمني). الذروة كانت في **نوفمبر 2017** (`R$ 1.18M` بسبب Black Friday).
  2. **Top 10 States by Order Value (Horizontal Bar):** مرتب تنازلياً لسهولة القراءة؛ ولاية **SP** لوحدها **`R$ 5.92M`** (`37.4%`).
  3. **Order Lifecycle Status Overview (Table):** بيوضح توزيع الطلبات حسب الحالة (`delivered` = `96,478` طلب بقيمة `R$ 15.42M`).
- **الفلاتر والتفاعل:** فلاتر موحدة أعلى الصفحة (`Year`, `Customer State`, `Category`, `Order Status`) + زر `Reset Filters`.
- **القرارات التجارية:** التركيز على استقرار البنية التحتية قبل مواسم الذروة (نوفمبر) ومراجعة تكلفة الشحن اللي بتشكل `14.2%` من قيمة الطلب.

### الصفحة 02 — ذكاء المبيعات والعملاء (`Sales & Customer Intelligence`)
- **الهدف والأسئلة:** من أين يأتي الطلب؟ كيف تطور الأداء سنوياً؟ وما هي وسائل الدفع الأكثر استخداماً؟
- **الجداول:** `Fact_Order_Items`, `Fact_Payments_Detail` (`payment_type`, `payment_value`), `Dim_Date`.
- **الرسوم البيانية:**
  1. **Annual Commercial Performance (2016–2018):** مقارنة سريعة للنمو السنوي.
  2. **Payment Value by Payment Type (Horizontal Bar):** من جدول `Fact_Payments_Detail` لمنع التكرار؛ **`credit_card`** يستحوذ على **`78.34%`** (`R$ 12.54M` عبر `76,795` معاملة)، يليه **`boleto`** (`R$ 2.87M`).
  3. **Geographic Demand (Top 12 States Table):** مقارنة الطلبات والبنود و`AOV` لكل ولاية؛ **SP + RJ + MG** معاً يمثلون أكثر من **`62%`** من إجمالي قيمة الطلبات.
  4. **Monthly Unique Orders Volume (Line Chart):** يتتبع حجم الطلبات الفريدة شهرياً.
- **القرارات التجارية:** توجيه ميزانية التسويق وعروض التقسيط لبطاقات الائتمان في ولايات الجنوب الشرقي، وتوفير حوافز لوسائل الدفع الأخرى في باقي الولايات.

### الصفحة 03 — أداء المنتجات والبائعين (`Product & Seller Performance`)
- **الهدف والأسئلة:** ما هي الفئات والبائعون الذين يقودون المبيعات؟ وما متوسط سعر المنتج في كل فئة؟
- **الجداول:** `Fact_Order_Items`, `Dim_Products`, `Dim_Sellers`.
- **الـ KPIs:** عدد الفئات (`74` فئة شاملة `Unknown` والفئتين غير المترجمتين)، البائعين النشطين (`3,095`)، المنتجات الفريدة (`32,951`)، ومتوسط سعر البند (`R$ 120.65`).
- **الرسوم البيانية:**
  1. **Top 12 Categories by Product Sales (Sorted Horizontal Bar):** بدل Treemap أو Pie Chart المزدحم؛ تتصدر **`health_beauty`** (`R$ 1.26M`)، ثم **`watches_gifts`** (`R$ 1.21M`) و**`bed_bath_table`** (`R$ 1.04M`).
  2. **Top 12 Sellers by Product Sales (Sorted Horizontal Bar):** يوضح أعلى البائعين أداءً وولاياتهم.
  3. **Category Breakdown Table:** يعرض البنود المباعة ومتوسط السعر ونسبة المساهمة لكل فئة.
- **القرارات التجارية:** دعم بائعي الفئات الثلاث الأولى وتوسيع عروض فئة `computers` ذات السعر المرتفع (`R$ 1,098` متوسط السعر).

### الصفحة 04 — التوصيل وتجربة العملاء (`Delivery & Customer Experience`)
- **الهدف والأسئلة:** هل نلتزم بمواعيد التوصيل؟ وما علاقة التأخير برضا العملاء؟
- **الجداول:** `Dim_Orders` (مستوى الطلب) و`Fact_Reviews_Summary` (مستوى الطلب).
- **الـ KPIs:**
  - `Average Delivery Days`: **`12.56` يوم** (`96,476` طلب بها تاريخ تسليم).
  - `Late Delivery Rate %`: **`8.11%`** (`7,827` طلب متأخر مقابل `88,649` في الموعد).
  - `Average Review Score`: **`4.09 / 5.0`** عبر **`98,673`** طلب مقيّم.
- **الرسوم البيانية:**
  1. **Customer Review Score Distribution:** `77.07%` من العملاء تقييمهم `4` أو `5` نجوم (`57,001` ممتاز + `19,044` جيد)، مقابل `11,366` تقييم سيئ جداً (`1★`).
  2. **Delivery Delay vs Average Review Score:** الطلبات في الموعد تحقق **`4.29★`**، واللي بتتأخر `15+` يوم بتهبط لـ **`1.70★`**. *(مهم: ده ارتباط قوي جداً Correlation وليس بالضرورة السبب الوحيد Causation لأن جودة المنتج وتواصل البائع مؤثران أيضاً).*
  3. **Delivery SLA by State Table:** يوضح الولايات الأعلى تأخيراً مقارنة بمتوسط أيام التوصيل.
- **القرارات التجارية:** التركيز على تقليل التأخير في الولايات البعيدة عن مراكز الشحن ومراقبة الطلبات المتأخرة أكثر من 7 أيام استباقياً.

---

## 3. تقسيم العرض على أعضاء الفريق الأربعة

*(ملاحظة: النصوص الكاملة الجاهزة للإلقاء لمدة 2–3 دقائق لكل عضو موجودة أيضاً في ملف منفصل [`Presentation_Scripts_Arabic.md`](Presentation_Scripts_Arabic.md)).*

| العضو | الصفحة المسندة | التركيز الأساسي |
|---|---|---|
| **العضو 1** | Page 1 — Executive Overview | المقدمة + الأرقام الإجمالية (`13.59M` مبيعات، `15.84M` قيمة طلبات، `98,666` طلب) + ذروة نوفمبر 2017 + التنبيه إن `Order_Value` مش ربح |
| **العضو 2** | Page 2 — Sales & Customer Analysis | النمو السنوي + تركز الطلب في `SP, RJ, MG` (`>62%`) + سيطرة `credit_card` (`78.34%`) من جدول المدفوعات المنفصل |
| **العضو 3** | Page 3 — Product & Seller Performance | أعلى الفئات (`health_beauty`, `watches_gifts`, `bed_bath_table`) + `3,095` بائع + سبب اختيار Bar Charts بدل Pie/Treemap |
| **العضو 4** | Page 4 — Delivery & Customer Satisfaction | متوسط التوصيل `12.56` يوم + نسبة التأخير `8.11%` + هبوط التقييم من `4.29★` إلى `1.70★` عند التأخير + الخاتمة |
