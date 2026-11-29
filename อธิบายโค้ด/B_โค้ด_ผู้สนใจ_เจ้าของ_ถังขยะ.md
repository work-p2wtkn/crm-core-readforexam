# อธิบายโค้ด B — ผู้สนใจ เจ้าของ กิจกรรม ถังขยะ และการโอนผู้ดูแล

> อ่าน `00_โค้ด_ส่วนกลาง.md` ก่อน (คำว่า Server Action, RLS, `useFormAction`, `RowLink` อธิบายไว้ที่นั่น)
> รูปแบบในแต่ละหัวข้อ: **คืออะไร** → **ทำอะไร** → **เรียกอะไรมาใช้** → **ใครเรียกใช้**

---

## 1. แผนที่ไฟล์ของส่วน B

```
app/(app)/owners/
  page.tsx               รายการเจ้าของ + ค้นหา + ตัวกรองโซน/นายหน้า
  new/page.tsx           เพิ่มเจ้าของ
  [id]/page.tsx          รายละเอียด / แก้ไข / แท็บกิจกรรม / แท็บประวัติ + ตารางทรัพย์ของเจ้าของ
  owner-form.tsx         ฟอร์มเจ้าของ (2 แท็บ)
  actions.ts             searchOwners, createOwner, updateOwner
  query-error-state.tsx  กล่อง "โหลดส่วนนี้ไม่ได้" (ใช้เมื่อโหลดตารางทรัพย์ของเจ้าของไม่ได้)
app/(app)/inquiries/
  page.tsx, new/page.tsx, [id]/page.tsx
  inquiry-form.tsx       ฟอร์มผู้สนใจ (2 แท็บ + เลือกทรัพย์ที่สนใจหลายรายการ)
  inquiry-filter-fields.tsx  ตัวกรองสถานะ/ประเภทลูกค้า/โซน/งบ/นายหน้า
  actions.ts             createInquiry, updateInquiry
app/(app)/activities/actions.ts   createActivity, updateActivityStatus, deleteActivity
app/(app)/trash/
  page.tsx               หน้าถังขยะ (แท็บ ทั้งหมด/เจ้าของ/อสังหาฯ/ผู้สนใจ)
  trash-row-actions.tsx  ปุ่ม [กู้คืน] [ลบถาวร]
  actions.ts             trashItem, restoreItem, purgeItem
app/(app)/ownership-actions.ts    transferRecord (แอดมินโอนผู้ดูแล)
components/
  activity-section.tsx, activity-form.tsx, activity-row-actions.tsx
  trash-button.tsx, delete-button.tsx
  duplicate-warning.tsx, use-duplicate-confirm.tsx
  entity-picker.tsx, entity-multi-picker.tsx
  ownership-card.tsx, ownership-transfer-form.tsx
  agent-filter-field.tsx
lib/
  phone.ts               จัดรูปแบบ/ตรวจเบอร์โทร
  duplicates.ts          แปลงผลตรวจซ้ำเป็นคำเตือน (ไม่เรียกฐานข้อมูลเอง)
  supabase/duplicates.ts checkPhoneDuplicates (เรียก RPC phone_conflicts)
  trash.ts               ชื่อตาราง ป้าย แท็บ วันลบถาวร
  agent-directory.ts     รายชื่อนายหน้าสำหรับตัวกรอง/คอลัมน์ (แอดมิน)
  list-filters.ts, inquiry-filters.ts
  validation/owner.ts, inquiry.ts, activity.ts
```

---

## 2. ภาพรวมการทำงาน

**เพิ่มเจ้าของ / ผู้สนใจ (เหมือนกันเกือบทั้งหมด)**
```
ฟอร์ม → useFormAction → createOwner / createInquiry
   1) ยังล็อกอินอยู่ไหม (getSignedInClient)
   2) validateOwner / validateInquiry (zod + จัดรูปเบอร์ด้วย normalizePhone)
   3) checkPhoneDuplicates → RPC phone_conflicts (เบอร์นี้มีในระบบแล้วไหม)
       └ ซ้ำ + ยังไม่กดยืนยัน → คืน duplicates → DuplicateWarning
   4) insert (ผู้สนใจ: insert inquiry_properties ทรัพย์ที่สนใจต่อ)
   5) revalidatePath + redirect /owners/{id}?saved=new
```

**ลบ = ย้ายไปถังขยะ (ไม่ลบจริงทันที)**
```
TrashButton → ConfirmDialog → trashItem → RPC trash_item (ตั้ง deleted_at = now())
 → toast "ย้ายรายการไปถังขยะเรียบร้อยแล้ว" [เลิกทำ] → restoreItem
หน้า /trash → list_trash → [กู้คืน] restore_item / [ลบถาวร] purge_item (แอดมิน)
ครบ 30 วัน → แอดมินเปิดหน้าถังขยะ → purge_expired_trash ลบให้เอง
```

---

## 3. เบอร์โทรศัพท์ `lib/phone.ts` (ถูกถามบ่อย)

- **คืออะไร:** ฟังก์ชันล้วน (ไม่ต่อฐานข้อมูล) ตรวจและจัดรูปเบอร์
- `phoneDigits(input)` — ตัดทุกอย่างที่ไม่ใช่ตัวเลข; ขึ้นต้น `66` และยาว 10–11 หลัก → เปลี่ยนเป็น `0` (เช่น `+66 81 234 5678` → `0812345678`) **ต้องตรงกับฟังก์ชัน `phone_digits()` ใน SQL** เพื่อให้ตรวจซ้ำเทียบกันได้
- `normalizePhone(input)` — คืนผล:
  - ว่าง → ผ่าน (ไม่บังคับ)
  - รูปแบบ Excel เช่น `8.12E+08` → ไม่ผ่าน ข้อความ `PHONE_MESSAGES.excel`
  - มีตัวอักษรอื่นนอกจาก ตัวเลข ช่องว่าง `-` `.` `()` `+` → ไม่ผ่าน
  - ขึ้นต้น `+` ที่ไม่ใช่ +66 → เบอร์ต่างประเทศ เก็บตามที่พิมพ์ (8–15 หลัก)
  - มือถือไทย 10 หลัก (06/08/09) → แสดง `081-234-5678`; เบอร์บ้าน 9 หลัก → `02-123-4567`
- **ใครเรียก:** `optionalPhone` ใน `lib/validation/common.ts` (ใช้ในฟอร์มเจ้าของ ผู้สนใจ โปรไฟล์ บริษัท)

## 4. เตือนเบอร์ซ้ำ

### `lib/supabase/duplicates.ts` → `checkPhoneDuplicates(supabase, entries, excludeId)`
- วนแต่ละเบอร์ (ข้ามช่องว่าง และเบอร์เดียวกันที่กรอก 2 ช่อง ตรวจครั้งเดียว — `phonesToCheck`)
- เรียก RPC `phone_conflicts(p_phone, p_exclude_id)` (`excludeId` = ไม่นับตัวเองตอนแก้ไข)
- แปลงผลด้วย `phoneConflictsToHits` แล้วรวมรายการซ้ำด้วย `dedupeHits`
- ตรวจไม่สำเร็จ → คืน `null` (ไม่บล็อกการบันทึก เพราะเป็นแค่คำเตือน)

### `lib/duplicates.ts`
- `DUPLICATE_MESSAGES.summary` / `.anonymous` ("เบอร์โทรศัพท์นี้อยู่ในความดูแลของนายหน้าท่านอื่น กรุณาติดต่อผู้ดูแลระบบ")
- **ความเป็นส่วนตัว:** RPC คืน `visible=false` ถ้าผู้ใช้ไม่มีสิทธิ์เห็นรายการนั้น → แสดงแค่ข้อความกลาง ไม่บอกชื่อ ไม่มีลิงก์
- `isDuplicateConfirmed(values)` = ผู้ใช้กด "บันทึกต่อ" แล้ว (`confirm_duplicate === 'true'`)

### `components/duplicate-warning.tsx` + `components/use-duplicate-confirm.tsx`
- `DuplicateWarning` = กล่องในฟอร์ม: [ไปรายการเดิม] [บันทึกต่อ]
- `useDuplicateConfirm(onSubmit)` → `continueAnyway()` ตั้งช่องซ่อน `confirm_duplicate = 'true'` แล้วส่งฟอร์มอีกรอบ; หลังส่งล้างค่าทันที (แก้ฟอร์มแล้วบันทึกใหม่ ต้องตรวจซ้ำอีกรอบ)
- `ConfirmDuplicateField` = `<input type="hidden" name="confirm_duplicate">`

---

## 5. เจ้าของ

### `app/(app)/owners/page.tsx` (รายการ)
- query ตาราง `owners` เรียงตามชื่อ แบ่งหน้า 25
- ค้นหา: `buildSearchOr(['first_name','last_name','phone_primary','line_id'], q, คำพ้อง, ['phone_primary_digits','phone_secondary_digits'])` → พิมพ์เบอร์แบบไม่มีขีดก็เจอ
- ตัวกรอง: โซน (`areas_covered` ilike, ทำความสะอาดด้วย `cleanZone`), นายหน้า (`created_by`, แอดมินเท่านั้น — `loadAgentDirectory`, `AgentFilterField`)
- แถว `RowLink`; คอลัมน์นายหน้าใช้ `tdAgentClass`

### `owner-form.tsx` → `OwnerForm`
- แท็บ **ข้อมูลติดต่อ** (ชื่อ นามสกุล ประเภทผู้ติดต่อ เบอร์หลัก เบอร์รอง LINE อีเมล) / **อื่น ๆ** (โซนที่ดูแล วันที่ติดต่อล่าสุด บันทึก)
- `lib/validation/owner.ts`: `requireOneContact` = ต้องมีอย่างน้อย 1 ช่องทาง (เบอร์ / LINE / อีเมล)

### `owners/actions.ts`
| ฟังก์ชัน | ทำอะไร |
|---|---|
| `searchOwners(query)` | ค้นเจ้าของ 10 รายการ สำหรับ `EntityPicker` ในฟอร์มทรัพย์ (หมดเวลาล็อกอิน → คืนรายการว่าง) |
| `createOwner` | ตรวจ → ตรวจเบอร์ซ้ำ 2 ช่อง (`phone_primary`, `phone_secondary`) → insert → redirect `?saved=new` |
| `updateOwner(ownerId, …)` | เหมือน create แต่ `excludeId = ownerId` และ update; ไม่มีแถวกลับ = ไม่พบ/ไม่มีสิทธิ์ |
- ตัวช่วย: `formValues`, `dbErrorState` (แปลงรหัสฐานข้อมูลเป็นข้อความไทย), `getSignedInClient`

### `owners/[id]/page.tsx` (รายละเอียด)
- ดึงพร้อมกัน: เจ้าของ + ทรัพย์ของเจ้าของ (`properties` ที่ `owner_id` ตรงกัน)
- แท็บ `DETAIL_TABS`: ข้อมูล (ข้อมูลติดต่อ + `CopyButton` คัดลอก LINE + ตารางทรัพย์ใช้ `RowLink`) | กิจกรรม (`ActivitySection`) | ประวัติ (`AuditHistory`)
- โหลดตารางทรัพย์ไม่ได้ → `OwnersQueryErrorState` เฉพาะส่วนนั้น ส่วนอื่นยังแสดง
- `TrashButton` ส่งข้อความ `ownerTrashMessage(จำนวนทรัพย์)` เตือนว่าเจ้าของคนนี้มีทรัพย์ผูกอยู่
- แอดมินเห็น `OwnershipCard`

---

## 6. ผู้สนใจ

### `app/(app)/inquiries/page.tsx` (รายการ)
- query `inquiries` เรียงใหม่สุดก่อน
- ค้นหา: ชื่อ นามสกุล เบอร์ โซนที่ต้องการ + `client_phone_digits`
- ตัวกรอง: สถานะ, ผู้ซื้อ/ผู้เช่า, โซน, นายหน้า (`assigned_agent_id`), ประเภททรัพย์, งบซื้อ/งบเช่า — อ่านด้วย `parseInquiryFilters` (`lib/inquiry-filters.ts`) ซึ่งรับเฉพาะค่าที่อยู่ในรายการที่กำหนด
- สถานะแสดงด้วย `StatusBadge`
- แสดงบรรทัด "พบ N รายการ" (นับจาก `count` ของ query) เหมือนหน้าอสังหาริมทรัพย์/เจ้าของ
- วันที่เข้ามา (`date_in`) แสดงแบบไทยสั้นด้วย `thaiDate` จาก `lib/format.ts` เช่น "15 ก.ย. 2569" (เดิมแสดง `2026-09-15`)

### `inquiry-form.tsx` → `InquiryForm`
- แท็บ **ข้อมูลลูกค้า** / **ความต้องการและหมายเหตุ**
- เลือกทรัพย์ที่สนใจหลายรายการด้วย `EntityMultiPicker` ซึ่งค้นผ่าน `searchProperties` (ของส่วน A)
- ตรวจเบอร์ซ้ำช่อง `client_phone`

### `inquiries/actions.ts`
- `prepare(supabase, formData, excludeId)` — ตัวกลางที่ create/update ใช้ร่วม: ตรวจ `validateInquiry` → ตรวจเบอร์ซ้ำ → คืน `payload`
- **นายหน้าผู้ดูแล (`assigned_agent_id`) ไม่รับจากฟอร์ม**: ตอนเพิ่ม ฐานข้อมูลตั้งเป็นผู้สร้างเอง; เปลี่ยนได้เฉพาะแอดมินผ่าน `OwnershipCard`
- `createInquiry` → insert `inquiries` → insert `inquiry_properties` (ทรัพย์ที่เลือก) → redirect
- `updateInquiry(id, …)` → update → **ลบความเชื่อมโยงทรัพย์เดิมทั้งหมด แล้ว insert ชุดใหม่** → redirect

### `inquiries/[id]/page.tsx`
- ดึงพร้อมกัน 3 อย่าง: `getCurrentProfile()`, ผู้สนใจ, ทรัพย์ที่เชื่อมไว้ → แล้วดึงชื่อนายหน้าผู้ดูแล 1 ครั้ง
- แท็บ ข้อมูล | กิจกรรม | ประวัติ; ใช้ชิ้นส่วนอ่านอย่างเดียวจาก `detail-view.tsx` (`InfoCard`, `Item`, `ContactRow`, `baht`)

---

## 7. กิจกรรม (โทร นัดชม งานค้าง)

### `components/activity-section.tsx` → `ActivitySection({inquiryId | ownerId, contextPath})`
- Server Component อ่าน `activities` ของผู้สนใจหรือเจ้าของคนนั้น เรียงวันล่าสุดก่อน
- ผูก `createActivity` กับเจ้าของรายการด้วย `.bind(null, {inquiry_id, owner_id}, contextPath)` แล้วส่งให้ `ActivityForm`
- แต่ละรายการแสดง ประเภท สถานะ วันครบกำหนด (`dueLabel` จาก `lib/due.ts`) + `ActivityRowActions`

### `activity-form.tsx` / `activity-row-actions.tsx`
- ฟอร์มเพิ่มกิจกรรม (ใช้ `useFormAction`)
- ปุ่ม "ทำเสร็จแล้ว/เปลี่ยนกลับ" (`updateActivityStatus`) และ "ลบ" (`deleteActivity` — ลบถาวร มีกล่องยืนยัน)

### `app/(app)/activities/actions.ts`
| ฟังก์ชัน | ทำอะไร |
|---|---|
| `createActivity(parent, contextPath, prev, formData)` | ต้องมีผู้สนใจหรือเจ้าของ → `validateActivity` → insert โดยตั้ง `assigned_agent_id` = ผู้ใช้ปัจจุบัน → `revalidatePath(contextPath)` → คืน `{ saved: true }` (ไม่ย้ายหน้า) |
| `updateActivityStatus(id, status, contextPath)` | สลับ Done ↔ Pending (trigger ในฐานข้อมูลตั้ง `completed_at` ให้) |
| `deleteActivity(id, contextPath)` | ลบกิจกรรม |
- ประเภทกิจกรรม (`lib/validation/activity.ts`): Note, Call, Task, Viewing/Appointment, Email/Message, Status Change; สถานะ: Done, Pending
- **เชื่อมกับส่วน D:** งาน Pending ที่มีวันครบกำหนด ไปขึ้นในหน้าภาพรวม และนับเป็นจุดแดงที่เมนู

---

## 8. ถังขยะ

### `lib/trash.ts`
- `TRASH_TABLES` = owners, properties, inquiries; `TRASH_TABLE_LABEL`; `TRASH_TABS`; `parseTrashTab`
- `daysUntilPurge(purgeAt)` = เหลืออีกกี่วันจะลบถาวร (เก็บ 30 วัน)
- `TRASH_CONFIRM_BASE`, `ownerTrashMessage(n)` ข้อความในกล่องยืนยัน

### `components/trash-button.tsx` → `TrashButton`
- ปุ่มแดงในหน้ารายละเอียด → `ConfirmDialog` → `trashItem` → toast พร้อมปุ่ม **[เลิกทำ]** (เรียก `restoreItem` แล้วกลับหน้ารายละเอียด) → ไปหน้ารายการ

### `app/(app)/trash/actions.ts`
| ฟังก์ชัน | RPC | หมายเหตุ |
|---|---|---|
| `trashItem(table, id)` | `trash_item` | ตั้ง `deleted_at` |
| `restoreItem(table, id)` | `restore_item` | ผู้ลบกู้ได้ แอดมินกู้ได้ทุกรายการ |
| `purgeItem(table, id)` | `purge_item` | แอดมินเท่านั้น; ถ้าเป็นทรัพย์ RPC คืน path รูป → แอปลบไฟล์ใน storage ต่อ |
- ตรวจชื่อตารางด้วย `isTable` ก่อนทุกครั้ง (กันส่งชื่อตารางแปลก ๆ)
- `messageFor(code)`: `42501` = ไม่มีสิทธิ์, `P0002` = ไม่พบในถังขยะ

### `app/(app)/trash/page.tsx`
- แอดมินเปิดหน้า → เรียก `purge_expired_trash` ลบรายการที่ครบ 30 วัน + ลบไฟล์รูปที่คืนมา
- `list_trash` → รายการที่ผู้ใช้มีสิทธิ์เห็น → ดึงชื่อผู้ลบจาก `profiles` → กรองตามแท็บและคำค้น
- แต่ละแถวมี `TrashRowActions` (ลบถาวรต้องพิมพ์คำว่า "ลบ" ยืนยัน)

### ทำไม RPC ถังขยะเป็น `security definer`
- รายการในถังขยะถูก RLS ซ่อน (`deleted_at is null`) ผู้ใช้จึงอ่านเองไม่ได้ → RPC ทำงานด้วยสิทธิ์สูง แต่ **ตรวจสิทธิ์เองข้างใน** ผ่าน `_trash_allowed` (0005 ปรับให้นายหน้าจัดการได้เฉพาะเจ้าของ/ทรัพย์ที่ตัวเองสร้าง)

### `components/delete-button.tsx`
- ปุ่มลบ + `ConfirmDialog` สำหรับสิ่งที่ **ลบถาวร** ไม่เข้าถังขยะ — ตอนนี้ใช้ที่ปุ่มลบรูปทรัพย์ (`photo-uploader.tsx`)

---

## 9. นายหน้าผู้ดูแล และการโอน (แอดมิน)

### `lib/agent-directory.ts` → `loadAgentDirectory(supabase)`
- เรียก `getCurrentProfile()`; ไม่ใช่แอดมิน → คืน `isAdmin:false` ไม่ถามฐานข้อมูลต่อ
- แอดมิน → อ่าน `profiles` ทั้งหมด คืน `options` (ผู้ใช้ที่เปิดใช้งาน สำหรับตัวกรอง) และ `nameOf(id)` (ชื่อในคอลัมน์ "นายหน้าผู้ดูแล")
- **ใครเรียก:** หน้ารายการ properties / owners / inquiries

### `components/ownership-card.tsx` → `OwnershipCard({table, id})`
- เรียก `rpc('is_admin')` — ไม่ใช่แอดมิน → ไม่แสดงอะไรเลย
- แสดงผู้ดูแลปัจจุบัน (`created_by` สำหรับเจ้าของ/ทรัพย์, `assigned_agent_id` สำหรับผู้สนใจ) + `OwnershipTransferForm`
- ทรัพย์: เตือนให้โอนเจ้าของด้วย ไม่งั้นนายหน้าผู้รับโอนจะไม่เห็นข้อมูลเจ้าของ

### `app/(app)/ownership-actions.ts` → `transferRecord`
1. ตรวจชื่อตาราง + `isUuid(id)`
2. `requireAdminSession` (ฐานข้อมูลตัดสินว่าเป็นแอดมิน)
3. ผู้รับโอนต้องเป็นผู้ใช้ที่ `is_active = true`
4. update คอลัมน์ตาม `OWNER_COLUMN` → `revalidatePath` หน้ารายละเอียดและรายการ → คืน `{ saved: true }`

---

## 10. ฐานข้อมูลที่เกี่ยวกับส่วน B

| ชื่อ | ชนิด | หน้าที่ |
|---|---|---|
| `owners` | ตาราง | เจ้าของ (`created_by`, `phone_primary_digits` สำหรับค้น/ตรวจซ้ำ) |
| `inquiries` | ตาราง | ผู้สนใจ (`assigned_agent_id`, `status` New/Active/Closed Won/Closed Lost) |
| `inquiry_properties` | ตาราง | ผู้สนใจ ↔ ทรัพย์ที่สนใจ (หลายต่อหลาย) |
| `activities` | ตาราง | กิจกรรมของผู้สนใจหรือเจ้าของ |
| `phone_digits()` | ฟังก์ชัน | กฎตัดเบอร์ (ตรงกับ `lib/phone.ts`) |
| `phone_conflicts` | RPC | หาเบอร์ซ้ำใน owners/inquiries พร้อมบอกว่าผู้ใช้เห็นรายการนั้นได้ไหม |
| `trash_item`, `restore_item`, `purge_item`, `list_trash`, `purge_expired_trash`, `_trash_allowed` | RPC | ถังขยะ |
| `set_deleted_by` | trigger | บันทึกว่าใครย้ายลงถังขยะ |
| `activities_set_completed_at` | trigger | ตั้งเวลาเสร็จเมื่อเปลี่ยนเป็น Done |
| `inquiry_last_activity` | view | ความเคลื่อนไหวล่าสุดของผู้สนใจ (ใช้ในส่วน D) |
| policy ใน `0005` | RLS | นายหน้าเห็นเจ้าของ + กิจกรรมของเจ้าของ เฉพาะที่ตัวเองสร้าง; ผู้สนใจเห็นตาม `assigned_agent_id` |

---

## 11. คำถามที่อาจโดนถาม (ส่วน B)
- **กรอกเบอร์ `+66 81-234-5678` กับ `0812345678` ระบบรู้ไหมว่าซ้ำ?** รู้ เพราะ `phoneDigits` แปลงเป็น `0812345678` เหมือนกัน และ SQL `phone_digits()` ใช้กฎเดียวกัน
- **เบอร์ซ้ำกับของนายหน้าคนอื่น จะเห็นชื่อลูกค้าเขาไหม?** ไม่เห็น ได้แค่ข้อความ "อยู่ในความดูแลของนายหน้าท่านอื่น"
- **ลบผิดทำอย่างไร?** กด [เลิกทำ] ที่ toast ทันที หรือไปกู้คืนในหน้าถังขยะภายใน 30 วัน
- **ใครลบถาวรได้?** แอดมินเท่านั้น (`purge_item` ตรวจ `is_admin()`)
- **นายหน้าเปลี่ยนผู้ดูแลของผู้สนใจเองได้ไหม?** ไม่ได้ ฟอร์มไม่รับค่านี้ ต้องให้แอดมินโอนผ่าน `OwnershipCard`
- **ทำไมแก้ผู้สนใจแล้วลบทรัพย์ที่สนใจทั้งหมดก่อน?** ง่ายและไม่พลาด: ลบชุดเดิมแล้วใส่ชุดใหม่ตามที่เลือกในฟอร์ม
