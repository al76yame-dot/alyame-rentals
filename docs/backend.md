# Backend · الخلفية (Supabase)

**Project / المشروع:** `alyame-rentals` (ref `jbnouehrrcejzanuiyae`, region `eu-central-1`) — separate from all other Al-Yami databases · منفصل تماماً عن بقية قواعد بيانات اليامي.

**API URL:** `https://jbnouehrrcejzanuiyae.supabase.co`
**Publishable key (safe for clients · آمن للعميل):** `sb_publishable_Rz_dqf0R93W4-0tu6jmcuA_JPMT7C97`

> Never put the `service_role` key in the app or in this repo · لا تضع مفتاح `service_role` في التطبيق أو المستودع.

## Tables · الجداول
| Table | Purpose · الغرض |
|---|---|
| `areas` | Cairo areas: Nasr City, Tagamoa, Al-Rehab, Madinaty · المناطق |
| `profiles` | User profile + role (`guest` / `owner` / `admin`), created automatically at sign-up |
| `units` | Apartments, 3 prices (daily/weekly/monthly), licence no., status `draft/pending/approved/rejected` |
| `unit_photos` | Photos (max **25**, cover required, min **5** before approval) |
| `availability_blocks` | Dates closed by the owner · تواريخ مغلقة |
| `bookings` | Bookings; overlapping dates are impossible (DB exclusion constraint) · لا حجز مزدوج |
| `payments` | In-app and outside-app payments · المدفوعات |
| `guest_documents` | Guest ID/passport uploads (private) |
| `reviews` | One review per completed booking |

## Storage buckets · التخزين
- `unit-photos` (private, 8 MB, JPEG/PNG/WebP): visible to the public **only after the unit is approved**; owner and admin always.
- `guest-docs` (private, 10 MB): visible only to the guest and admin.

## RPC functions · الدوال
| Function | Who | What |
|---|---|---|
| `create_booking(unit, period, qty, start, mode)` | signed-in | Computes total and 30% deposit **server-side**, checks dates |
| `owner_confirm_payment(booking)` | unit owner / admin | Confirms cash/transfer received |
| `unit_unavailable(unit)` | everyone | Booked/blocked date ranges for the calendar, no guest details |
| `become_owner()` | signed-in guest | Upgrades own role to owner (units still need admin approval) |

## Security · الأمان
- Row Level Security on every table; clients cannot insert bookings or payments directly.
- Users cannot change their own role; only admins approve units.
- Approval is blocked unless the unit has ≥ 5 photos and a cover (database trigger).
- Tested: approval guard, 25-photo limit, overlapping-booking block, adjacent bookings allowed.

## Still to do · المتبقي
- Phone OTP sign-in (needs an SMS provider configured in Supabase Auth).
- Payment gateway webhook (Paymob/Kashier) to mark deposits paid.
- Expire unpaid `pending` bookings so dates are released.
- Create the first admin: set `profiles.role = 'admin'` for your account.
