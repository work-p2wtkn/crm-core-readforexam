# อธิบายโค้ด C — เข้าสู่ระบบ ผู้ใช้ บทบาท และสิทธิ์

> อ่าน `00_โค้ด_ส่วนกลาง.md` ก่อน (ตัวเชื่อม Supabase 4 แบบ, `getCurrentProfile`, `requireAdminSession` อธิบายไว้ที่นั่น)
> รูปแบบในแต่ละหัวข้อ: **คืออะไร** → **ทำอะไร** → **เรียกอะไรมาใช้** → **ใครเรียกใช้**

---

## 1. แผนที่ไฟล์ของส่วน C

```
proxy.ts                        ด่านแรก: ยังไม่ล็อกอิน → /login
app/login/page.tsx              หน้าเข้าสู่ระบบ + แนะนำระบบ
app/auth/signout/route.ts       ออกจากระบบ (POST)
app/(app)/layout.tsx            ตรวจบัญชีถูกปิด + ส่งเมนูตามบทบาท
app/(app)/team/
  page.tsx                      หน้า "ตั้งค่าระบบ" แท็บ ผู้ใช้งาน / ข้อมูลบริษัท (แอดมิน)
  actions.ts                    updateUserRole, updateCompanySettings
  admin-actions.ts              createUserWithPassword, setUserActive (ใช้กุญแจแอดมินระบบ)
app/(app)/profile/
  page.tsx, actions.ts          โปรไฟล์ของฉัน → updateMyProfile
components/team/
  create-user-form.tsx          ฟอร์มสร้างบัญชี
  member-active-toggle.tsx      ปุ่มปิด/เปิดใช้งานบัญชี
  role-switch-button.tsx        ปุ่มเปลี่ยนบทบาท
  company-settings-form.tsx     ฟอร์มข้อมูลบริษัท + ตัวอย่างหน้าแชร์
components/profile-form.tsx     ฟอร์มโปรไฟล์
components/nav/user-chip.tsx    รูปย่อ / จุดแดงเตือนกรอกเบอร์ / ฟอร์มออกจากระบบ
lib/
  auth-messages.ts              ข้อความล็อกอิน + isProfileActive
  current-user.ts               getCurrentProfile (แสดง/ซ่อน)
  supabase/admin.ts             createAdminClient (สิทธิ์สูงสุด)
  supabase/session.ts           getSessionUser, requireAdminSession
  nav-items.ts                  visibleNavItems(role)
  validation/login.ts, team.ts, company.ts, profile.ts
```

---

## 2. หลักคิดเรื่องสิทธิ์ (ต้องตอบได้)

- มี 2 บทบาท: **ผู้ดูแลระบบ (admin)** เห็นและแก้ทุกอย่าง / **นายหน้า (agent)** เห็นเฉพาะข้อมูลที่ตัวเองดูแล
- สิทธิ์ตัดสิน **3 ชั้น**:

| ชั้น | อยู่ที่ไหน | ทำอะไร |
|---|---|---|
| 1. หน้าจอ | `getCurrentProfile()` → `profile.role` | แค่ซ่อน/แสดงเมนู ปุ่ม คอลัมน์ (ปลอมได้ ไม่ใช่ความปลอดภัย) |
| 2. Server Action | `requireAdminSession()` → `rpc('is_admin')` | ถามฐานข้อมูลทุกครั้งก่อนทำงานของแอดมิน |
| 3. ฐานข้อมูล | RLS + `is_admin()` + `is_active_user()` + trigger | ด่านสุดท้าย ต่อให้ข้าม 2 ชั้นแรกก็ไม่ได้ข้อมูล |

- **เช็กแอดมิน 2 แบบตั้งใจ:** หน้าจอใช้ `profile.role` (เร็ว แสดงผล), action ใช้ `rpc('is_admin')` (ตัดสินจริง)

---

## 3. เข้าสู่ระบบ

### `app/login/page.tsx`
- **คืออะไร:** Client Component (ห่อด้วย `Suspense` เพราะอ่าน `useSearchParams`)
- **หน้าตา:** ซ้าย = แนะนำระบบ (โลโก้ ภาพเมืองโทนเข้ม `CityBackdrop tone="dark"`, `FEATURES` 5 ข้อ), ขวา = ฟอร์ม
- **`handleSubmit` ทำอะไร:**
  1. `validateLogin({email, password})` (zod ข้อความไทย) ไม่ผ่าน → แสดงที่ช่อง + โฟกัสช่องแรก
  2. `supabase.auth.signInWithPassword` (ตัวเชื่อมฝั่งเบราว์เซอร์ `lib/supabase/client.ts`)
  3. ผิด → `loginErrorMessage(error)` ("อีเมลหรือรหัสผ่านไม่ถูกต้อง" หรือ "บัญชีถูกปิดการใช้งาน" ถ้าถูกแบน)
  4. ถูก → อ่าน `profiles.is_active` → `isProfileActive` เป็นเท็จ → `signOut()` + แจ้งบัญชีถูกปิด
  5. ผ่านหมด → `router.replace('/dashboard')`
- ข้อความจาก URL `?error=link|disabled` → `queryErrorMessage`
- มีปุ่มแสดง/ซ่อนรหัสผ่าน (`showPassword`)

### `lib/auth-messages.ts`
- `MSG_BAD_CREDENTIALS`, `MSG_ACCOUNT_DISABLED`, `MSG_LINK_INVALID`
- `loginErrorMessage(error)` — ไม่บอกว่า "อีเมลไม่มีในระบบ" หรือ "รหัสผิด" แยกกัน (กันคนเดาว่าอีเมลไหนมีบัญชี)
- `isProfileActive(profile)` — อ่านโปรไฟล์ไม่ได้ (null) ก็นับว่าถูกปิด เพราะ RLS ให้อ่านได้เฉพาะผู้ใช้ที่ยังเปิดใช้งาน

### `app/auth/signout/route.ts` → `POST`
- `supabase.auth.signOut()` → redirect `/login` (เป็น POST เพื่อกันลิงก์แปลก ๆ สั่งออกจากระบบแทนเรา)
- เรียกจาก `SignOutForm` ใน `user-chip.tsx` และปุ่มในกล่อง "บัญชีถูกปิด"

### ชั้นที่ตรวจทุกครั้งที่เปิดหน้า
- `proxy.ts` — ไม่มี session → `/login`
- `app/(app)/layout.tsx` — มี session แต่ `is_active = false` → กล่อง "ไม่สามารถเข้าใช้งานได้"

---

## 4. หน้าตั้งค่าระบบ `app/(app)/team/page.tsx`

- **คืออะไร:** Server Component แท็บ `?tab=users` (ผู้ใช้งาน) และ `?tab=company` (ข้อมูลบริษัท)
- **ทำอะไร:**
  1. `getCurrentProfile()` → ไม่ใช่แอดมิน → แสดงข้อความ "หน้านี้สำหรับผู้ดูแลระบบเท่านั้น" (เมนูนี้ก็ถูกซ่อนจากนายหน้าอยู่แล้ว)
  2. อ่าน `profiles` ทั้งหมด และ `company_settings`
  3. **ข้อมูลที่แต่ละคนดูแล:** นับด้วย count query (`head: true` = ขอแค่จำนวน ไม่ดึงแถว) 4 ค่า/คน พร้อมกัน — ทรัพย์และเจ้าของนับจาก `created_by`, ผู้สนใจจาก `assigned_agent_id`, และผู้สนใจที่ยังเปิด (New/Active)
  4. แสดงหัวข้อ "รายชื่อผู้ใช้ในระบบ (N คน)" แต่ละแถว: `Avatar` + ชื่อ/อีเมล/บทบาท, ช่องตัวเลขที่ดูแล (`HoldingTile` กดไปหน้ารายการพร้อมกรอง `?agent=`), ปุ่มจัดการ
  5. แถวของตัวเอง: "ไม่สามารถจัดการบัญชีของตนเองได้" (กันปิด/ลดสิทธิ์ตัวเอง)
  6. `CreateUserForm` ด้านบน; `?created=1` → `SavedToast`
- **เรียกใช้:** `DATA_CATEGORIES` (`lib/ui`), `ROLE_LABEL` (`lib/validation/team`), `NavIcon`, `Avatar`, `PageHeader`

---

## 5. Server Action ของแอดมิน

### `app/(app)/team/admin-actions.ts` (ใช้กุญแจแอดมินระบบ)
- `requireAdminCaller()` — ล็อกอินอยู่ + `rpc('is_admin')` เป็นจริง
- `logAdminAction(...)` — เขียน `audit_logs` (`table_name = 'auth_admin'`) ว่าแอดมินคนไหนทำอะไรกับบัญชีใคร

**`createUserWithPassword(prev, formData)`**
```
requireAdminCaller → validateCreateUser (อีเมล ชื่อ บทบาท รหัสผ่าน 8–72 ตัว)
 → createAdminClient()   (ไม่มีกุญแจ → ข้อความ "ระบบยังไม่พร้อมสร้างบัญชีผู้ใช้…" แทนที่จะพัง)
 → admin.auth.admin.createUser({ email, password, email_confirm: true, user_metadata: { full_name } })
     └ อีเมลซ้ำ (422) → ข้อผิดพลาดที่ช่องอีเมล
 → trigger handle_new_user สร้างแถว profiles ให้เอง (เป็น agent)
 → ถ้าเลือก admin → update role = 'admin'
 → logAdminAction → revalidatePath('/team') → redirect /team?created=1
```

**`setUserActive(userId, active)`** — ปิด/เปิดบัญชี (ไม่ลบถาวร)
```
requireAdminCaller → ตรวจ UUID → ห้ามปิดตัวเอง
 1) update profiles.is_active   (RLS ตัดสิทธิ์ session ที่ค้างอยู่ทันที; trigger กันแอดมินคนสุดท้าย → P0001)
 2) admin.auth.admin.updateUserById(ban_duration: '876000h' หรือ 'none')   (กันล็อกอินใหม่)
     └ ขั้น 2 ล้ม → ย้อน is_active กลับ ให้ 2 ที่ตรงกัน
 → logAdminAction → revalidatePath('/team')
```

### `app/(app)/team/actions.ts` (ใช้สิทธิ์ผู้ใช้ปกติ + RLS)
- `updateUserRole(profileId, role)` — `requireAdminSession` → ตรวจ UUID + บทบาทใน `TEAM_ROLES` → update `profiles.role` → `P0001` = "ระบบต้องมีผู้ดูแลระบบอย่างน้อย 1 คน"
- `updateCompanySettings(prev, formData)` — `requireAdminSession` → `isCompanySettingsId(id)` → `validateCompany` → update `company_settings`

### ปุ่ม/ฟอร์มที่เรียก action เหล่านี้
| ไฟล์ | เรียก | หมายเหตุ |
|---|---|---|
| `create-user-form.tsx` | `createUserWithPassword` | ผ่าน `useFormAction` |
| `member-active-toggle.tsx` | `setUserActive` | ปิดบัญชีต้องยืนยัน; ถ้ายังมีผู้สนใจที่เปิดอยู่ (`openInquiries`) เตือนให้โอนก่อน |
| `role-switch-button.tsx` | `updateUserRole` | ผิดพลาดแสดงเป็น toast |
| `company-settings-form.tsx` | `updateCompanySettings` | ดูหัวข้อ 6 |

---

## 6. ข้อมูลบริษัท `components/team/company-settings-form.tsx`
- กลุ่มช่อง: "หมายเลขโทรศัพท์" (โทรศัพท์ + WhatsApp), "ช่องทางออนไลน์" (อีเมล + LINE OA) — ทุกช่องมีไอคอน (`ContactIcon`)
- ฝั่งขวา "ตัวอย่างการแสดงผลต่อลูกค้า" อัปเดตทันทีตามที่พิมพ์ = กล่องติดต่อบริษัทในหน้าแชร์
- ปุ่ม "บันทึกการเปลี่ยนแปลง" → แถบสำเร็จ
- ข้อมูลนี้ไปแสดงในหน้าแชร์ผ่าน RPC `share_contact` (ส่วน A)

---

## 7. โปรไฟล์ของฉัน

### `app/(app)/profile/page.tsx`
- อ่าน `profiles` ของตัวเอง (`full_name, phone, line_id, email, role`) → บัตรสรุปบัญชี + `ProfileForm`
- คำอธิบายหน้า: ข้อมูลติดต่อจะแสดงต่อลูกค้าในหน้าแชร์ทรัพย์ที่คุณดูแล

### `components/profile-form.tsx` → `ProfileForm`
- ชื่อ + เบอร์โทร **บังคับ** (ลูกค้าต้องติดต่อได้), LINE ID ไม่บังคับ — กฎใน `lib/validation/profile.ts`

### `app/(app)/profile/actions.ts` → `updateMyProfile`
- ล็อกอินอยู่ไหม → `validateProfile` → update **เฉพาะ** `full_name, phone, line_id` ของ `user.id` ตัวเอง → `{ saved: true }`
- แก้ `role` หรือ `is_active` ของตัวเองไม่ได้: โค้ดไม่ส่งช่องนั้น และ trigger `protect_profile_role` บังคับค่าเดิมอีกชั้น

### จุดแดงเตือนกรอกเบอร์
- `(app)/layout.tsx` ส่ง `needsPhone: !profile?.phone` → `RedDot` + `PhoneAlertText` ที่รูปโปรไฟล์ในเมนู

---

## 8. กฎตรวจข้อมูล `lib/validation/`
| ไฟล์ | ตรวจอะไร |
|---|---|
| `login.ts` | อีเมลรูปแบบถูก, รหัสผ่านไม่ว่าง (`validateLogin`) |
| `team.ts` | `TEAM_ROLES` (admin/agent), `ROLE_LABEL` (ผู้ดูแลระบบ/นายหน้า), `TEAM_MESSAGES`, `createUserSchema` (รหัสผ่าน 8–72 ตัว — 72 เป็นเพดานของระบบเข้ารหัสผ่าน), `userIdSchema` (UUID) |
| `company.ts` | เบอร์/อีเมล/LINE OA/WhatsApp ของบริษัท, `isCompanySettingsId` |
| `profile.ts` | ชื่อ เบอร์ (บังคับ) LINE ID |

---

## 9. ฐานข้อมูลที่เกี่ยวกับส่วน C

| ชื่อ | ชนิด | หน้าที่ |
|---|---|---|
| `profiles` | ตาราง | ผู้ใช้ 1 แถวต่อ 1 บัญชี (`role`, `is_active`, `full_name`, `phone`, `line_id`) |
| `company_settings` | ตาราง | ข้อมูลติดต่อบริษัท (แถวเดียว) |
| `is_admin()` | ฟังก์ชัน | เป็นแอดมิน **และ** ยังเปิดใช้งาน |
| `is_active_user()` | ฟังก์ชัน | ยังเปิดใช้งาน — ใช้ในเกือบทุก policy |
| `handle_new_user` | trigger บน `auth.users` | สร้างแถว `profiles` ให้อัตโนมัติ; **คนแรกของระบบเป็นแอดมิน** คนต่อไปเป็นนายหน้า (มี lock กันสร้างพร้อมกันแล้วได้แอดมิน 2 คน) |
| `protect_profile_role` | trigger บน `profiles` | ผู้ใช้ที่ไม่ใช่แอดมินแก้ `role`/`is_active` → ระบบคืนค่าเดิม; และ **ต้องเหลือแอดมินที่เปิดใช้งานอย่างน้อย 1 คน** (ไม่งั้น error `P0001`) |
| `audit_logs` | ตาราง | บันทึกการกระทำของแอดมินต่อบัญชี (`auth_admin`) |
| `0003_api_grants.sql` | migration | ให้สิทธิ์ระดับตารางแก่ผู้ใช้ที่ล็อกอิน — ถ้าไม่รัน ล็อกอินแล้วจะขึ้น "บัญชีนี้ถูกปิดการใช้งาน" เพราะอ่าน `profiles` ไม่ได้ |
| `0005_owner_property_scoping.sql` | migration | นายหน้าเห็นเจ้าของ/ทรัพย์เฉพาะที่ตัวเองสร้าง |

---

## 10. คำถามที่อาจโดนถาม (ส่วน C)
- **นายหน้าแก้ HTML ให้เห็นเมนูแอดมินแล้วกดได้ไหม?** กดได้แต่ทำไม่สำเร็จ เพราะ action เรียก `rpc('is_admin')` และ RLS ในฐานข้อมูลปฏิเสธ
- **ทำไมปิดบัญชีต้องทำ 2 ที่?** `is_active` ตัดสิทธิ์ข้อมูลทันที (RLS) ส่วนการแบนในระบบล็อกอินกันการล็อกอินใหม่ ถ้าที่ 2 ล้มจะย้อนที่ 1 ให้ตรงกัน
- **ทำไมไม่ลบผู้ใช้ทิ้ง?** ข้อมูลที่เขาเคยสร้าง/ประวัติยังอ้างถึงเขาอยู่ จึงใช้ "ปิดการใช้งาน" แทน
- **ถ้าแอดมินคนสุดท้ายลดตัวเองเป็นนายหน้า?** trigger `protect_profile_role` ปฏิเสธ (ต้องมีแอดมินอย่างน้อย 1 คน) และหน้าจอไม่ให้จัดการบัญชีตัวเอง
- **`SUPABASE_SERVICE_ROLE_KEY` เก็บที่ไหน ใช้ทำอะไร?** ใน `.env.local` บนเซิร์ฟเวอร์เท่านั้น (ห้ามขึ้น git ห้ามส่งไปเบราว์เซอร์) ใช้ใน `createAdminClient` เพื่อสร้าง/แบนบัญชี
- **ใครเป็นแอดมินคนแรก?** บัญชีแรกที่สมัครในระบบ (`handle_new_user`)
