# Product Spec · مواصفات المنتج

## Roles · الأدوار
| الدور · Role | الصلاحيات · Permissions |
|---|---|
| مستأجر · Guest | Browse, book, pay deposit, upload ID · تصفح، حجز، دفع عربون، رفع الهوية |
| مالك · Owner | Manage units and calendar, confirm payments · إدارة الوحدات والتقويم وتأكيد الدفعات |
| إدارة · Admin | Approve units/licences, disputes, reports · اعتماد الوحدات والتراخيص والنزاعات والتقارير |

## Booking states · حالات الحجز
`pending` → `deposit_paid` | `pay_on_arrival` → `confirmed_paid` → `completed` (or `cancelled`)

## Core entities · الكيانات
users, units (licence_no, area, prices daily/weekly/monthly), availability, bookings, payments (method, amount, status, gateway_ref), reviews, guest_documents.

## Payment rules · قواعد الدفع
- In-app: 30% deposit, remainder on arrival · عربون 30% والباقي عند الوصول.
- Outside app: owner confirms receipt in app · يؤكد المالك الاستلام داخل التطبيق.
- Prevent double booking via availability lock · منع الحجز المزدوج.
