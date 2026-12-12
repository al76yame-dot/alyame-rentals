<div align="center">

# اليامي للإقامة في مصر · Al-Yami Stays Egypt

**بوابتك إلى العالم · Your gateway to the world**

[العربية](#العربية) · [English](#english)

</div>

---

## العربية

### نظرة عامة
تطبيق لحجز الشقق المفروشة في مصر (يومي / أسبوعي / شهري) بهوية اليامي للسفر والسياحة. يتيح للعميل الحجز المباشر والدفع **داخل التطبيق أو خارجه**، ويمنح المالك لوحة لإدارة الحجوزات وتأكيد الدفعات.

### نطاق الإطلاق الأول
القاهرة فقط: **مدينة نصر، التجمع، الرحاب، مدينتي**.

### المزايا
- بحث وتصفية حسب المنطقة ومدة الإيجار (يومي / أسبوعي / شهري).
- حجز مباشر مع حساب الإجمالي تلقائياً.
- **دفع داخل التطبيق:** عربون 30% عبر بطاقة أو محفظة (Vodafone Cash) أو InstaPay أو فوري، والباقي عند الوصول.
- **دفع خارج التطبيق:** نقداً أو تحويلاً عند الوصول، ويؤكده المالك داخل التطبيق.
- واجهة المالك: متابعة الحجوزات وتأكيد الدفعات، وإضافة وحدة برفع **5 إلى 25 صورة** مع اختيار صورة الغلاف.
- **مراجعة الإدارة:** لا تُنشر أي وحدة قبل مراجعة صورها وترخيصها واعتمادها.
- واجهة عربية RTL بالكامل، مع خطة لدعم الإنجليزية.

### الحالة الحالية
نموذج أولي تفاعلي (HTML) في المجلد [`web/`](web/index.html). البيانات والأسعار والدفع **تجريبية**. لا توجد خلفية (Backend) بعد.

### الامتثال والتراخيص (مصر)
- القرار الوزاري 209 لسنة 2025 ينظّم «شقق الإجازات» ويشترط إخطار وزارة السياحة والحصول على شهادة الصلاحية السياحية.
- التزام الملاك بإبلاغ الجهات المختصة بعقود الإيجار المفروشة.
- لذلك يتضمن التصميم حقل **رقم ترخيص الوحدة** وتصدير بيانات النزلاء للجهات الرسمية.

> هذه ملاحظات عامة وليست استشارة قانونية؛ يجب التحقق من المتطلبات الحالية مع الجهات الرسمية قبل الإطلاق.

### الدفع
بوابات مرشحة: Paymob أو Kashier (بطاقات ومحافظ)، وInstaPay، وفوري للدفع النقدي. Stripe غير متاح في مصر.

### خارطة الطريق
1. نموذج تفاعلي (متوفر).
2. تطبيق Flutter + قاعدة بيانات Supabase (حسابات، وحدات، تقويم توفر).
3. تكامل بوابة الدفع وWebhooks.
4. لوحة إدارة، وتقييمات، ورفع مستندات النزلاء.
5. الإنجليزية وإضافة مدن أخرى.

---

## English

### Overview
A booking app for furnished apartments in Egypt (daily / weekly / monthly), branded for Al-Yami Travel & Tourism. Guests book directly and pay **in-app or outside the app**; owners get a dashboard to manage bookings and confirm payments.

### Launch scope
Cairo only: **Nasr City, New Cairo (Tagamoa), Al-Rehab, Madinaty**.

### Features
- Search and filter by area and rental period (daily / weekly / monthly).
- Direct booking with automatic totals.
- **In-app payment:** 30% deposit by card, wallet (Vodafone Cash), InstaPay or Fawry; balance on arrival.
- **Outside-app payment:** cash or transfer on arrival, confirmed by the owner in the app.
- Owner view: track bookings, confirm payments, and add a unit with **5–25 photos** and a cover image.
- **Admin review:** no unit is published before its photos and licence are reviewed and approved.
- Full RTL Arabic UI, English planned.

### Current status
Interactive prototype (HTML) in [`web/`](web/index.html). Data, prices and payments are **mock**. No backend yet.

### Compliance (Egypt)
- Ministerial Decree 209 of 2025 regulates "holiday homes" and requires notifying the Ministry of Tourism and obtaining a tourism fitness certificate.
- Owners are expected to report furnished-rental contracts to the authorities.
- The design therefore includes a **unit licence number** field and guest-data export for official requests.

> General notes, not legal advice; verify current requirements with the authorities before launch.

### Payments
Candidate gateways: Paymob or Kashier (cards and wallets), InstaPay, and Fawry for cash. Stripe is not available in Egypt.

### Roadmap
1. Interactive prototype (done).
2. Flutter app + Supabase backend (accounts, units, availability calendar).
3. Payment gateway integration and webhooks.
4. Admin panel, reviews, guest document upload.
5. English UI and more cities.

---

## Structure · الهيكل
```
web/index.html   # interactive prototype · النموذج التفاعلي
docs/backend.md  # Supabase backend · الخلفية
docs/            # product docs · وثائق المنتج
```

## License · الترخيص
All rights reserved © Al-Yami Travel & Tourism. جميع الحقوق محفوظة © اليامي للسفر والسياحة.
