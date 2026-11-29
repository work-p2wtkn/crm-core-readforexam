# อธิบายโค้ด A — อสังหาริมทรัพย์ และหน้าแชร์ให้ลูกค้า

> อ่าน `00_โค้ด_ส่วนกลาง.md` ก่อน (คำว่า Server Action, RLS, `createClient` อธิบายไว้ที่นั่น)
> รูปแบบในแต่ละหัวข้อ: **คืออะไร** → **ทำอะไร** → **เรียกอะไรมาใช้** → **ใครเรียกใช้**

---

## 1. แผนที่ไฟล์ของส่วน A

```
app/(app)/properties/
  page.tsx                  หน้ารายการ + ค้นหา + ตัวกรอง + แบ่งหน้า
  property-filter-fields.tsx ช่องในแผง "เงื่อนไข"
  new/page.tsx              หน้าเพิ่ม (ใช้ PropertyForm + createProperty)
  [id]/page.tsx             หน้ารายละเอียด / แก้ไข (?edit=1) / แท็บรูป / แท็บประวัติ
  property-form.tsx         ฟอร์มเพิ่ม/แก้ (3 แท็บ)
  photo-uploader.tsx        อัปโหลด/ลบรูป
  actions.ts                Server Action ทั้งหมดของทรัพย์
  property-labels.ts        ป้ายทิศระเบียง / กรรมสิทธิ์ / โควตา
  loading.tsx, new/loading.tsx, [id]/loading.tsx, error.tsx, [id]/not-found.tsx
app/share/property/[id]/
  page.tsx                  หน้าแชร์ลูกค้า (ไม่ต้องล็อกอิน)
  og-image/route.ts         รูปตัวอย่างตอนวางลิงก์ใน LINE/Facebook
  not-found.tsx             หน้าเมื่อปิดแชร์แล้ว
components/
  share-link.tsx            กล่องเปิด/ปิดแชร์ + คัดลอกลิงก์
  property-badges.tsx       ป้ายสถานะ / รูปแบบประกาศ / ราคา
  photo-carousel.tsx        แกลเลอรีรูปหน้าแชร์
  download-all-photos-button.tsx  ดาวน์โหลดรูปทั้งหมดเป็น zip
lib/
  validation/property.ts    กฎตรวจฟอร์มทรัพย์ (zod)
  property-listing.ts       แสดงราคาตามรูปแบบประกาศ
  share.ts                  กฎการแชร์ + ลิงก์แชร์
  resize-image.ts, photo-limits.ts   ย่อรูป / ขนาดและจำนวนรูป
  recency.ts                สีป้าย "อัปเดตล่าสุด"
  price-ranges.ts           ช่วงราคาในตัวกรอง
  supabase/duplicates.ts    checkPropertyDuplicates (เตือนทรัพย์ซ้ำ)
```

---

## 2. ภาพรวมการทำงาน (จำ 3 เส้นทางนี้)

**เพิ่มทรัพย์**
```
/properties/new → PropertyForm → กดบันทึก → useFormAction
 → createProperty (actions.ts)
    1) getSignedInClient()          ยังล็อกอินอยู่ไหม
    2) validateProperty()           ตรวจทุกช่อง (zod)
    3) checkPropertyDuplicates()    RPC property_duplicates (ชื่อโครงการ+เลขห้อง+ชั้น ซ้ำไหม)
       └ ซ้ำและยังไม่ยืนยัน → คืน duplicates → DuplicateWarning [ไปรายการเดิม] [บันทึกต่อ]
    4) insert ตาราง properties      (created_by = ผู้สร้าง ตั้งค่าในฐานข้อมูล)
    5) revalidatePath + redirect /properties/{id}?saved=new
 → หน้ารายละเอียด + toast "บันทึกข้อมูลเรียบร้อยแล้ว สามารถเพิ่มรูปภาพได้ด้านล่าง"
```

**อัปโหลดรูป**
```
PhotoUploader (เบราว์เซอร์) → resizeImageFile (ย่อเหลือด้านยาว 1280px JPEG)
 → อัปโหลดเข้า storage "property-photos" ที่ {propertyId}/{uuid}.jpg
 → addPropertyPhoto (Server Action) บันทึกแถวใน property_photos
    └ ไม่ผ่าน (เช่น ครบ 6 รูปแล้ว) → ลบไฟล์ที่เพิ่งอัปโหลดทิ้ง กันไฟล์ค้าง
```

**ส่งลิงก์ให้ลูกค้า**
```
ShareLink (สวิตช์) → setPropertyShared → update is_shared
 → trigger ในฐานข้อมูล: ถ้าสถานะไม่ใช่ Active บังคับ is_shared = false
 → ลูกค้าเปิด /share/property/{id} → อ่านจาก view public_property_listings (ไม่ล็อกอิน)
```

---

## 3. หน้ารายการ `app/(app)/properties/page.tsx`

- **คืออะไร:** Server Component หน้า "อสังหาริมทรัพย์"
- **ทำอะไร (ตามลำดับในโค้ด):**
  1. อ่านตัวกรองจาก URL (`searchParams`): `q`, `listing`, `type`, `beds`, `agent`, `sale_min/max`, `rent_min/max`, `page`
  2. `range()` — ถ้าใส่ราคาต่ำสุด > สูงสุด สลับให้เอง; `toNumber()` ตัดจุลภาค
  3. `loadAgentDirectory(supabase)` → รู้ว่าเป็นแอดมินไหม + รายชื่อนายหน้า (ตัวกรอง "นายหน้าผู้ดูแล" แสดงเฉพาะแอดมิน)
  4. สร้าง query ตาราง `properties` (`count: 'exact'` เพื่อรู้จำนวนทั้งหมด) เรียงใหม่สุดก่อน `.range(from, to)` ทีละ 25
  5. ใส่เงื่อนไข: `buildSearchOr(['building_project_name','reference','zone_area'], q, คำพ้อง)`, รูปแบบประกาศ (`LISTING_QUERY`: "ขาย" = Sale + Sale and Rent), ประเภท, นายหน้า (`created_by`), ห้องนอน, ช่วงราคา
  6. `PGRST103` (หน้าเกินจริง) → redirect หน้า 1; ข้อผิดพลาดอื่น → `throw` ให้ `error.tsx` แสดง
  7. สร้าง "chip" ตัวกรองที่ใช้อยู่ (กดลบทีละตัวด้วย `hrefWithout`)
  8. แสดงตาราง (จอใหญ่) และการ์ด (มือถือ) — แถวใช้ `RowLink` กดทั้งแถวได้
- **เรียกใช้:** `lib/search`, `lib/search-aliases`, `lib/pagination`, `lib/agent-directory`, `lib/list-filters`, `lib/labels`, `lib/ui` (คลาสตาราง), `components/property-badges`, `RecencyBadge`, `SearchBar`, `Pagination`, `EmptyState`, `RowLink`, `PropertyFilterFields`
- **จำ:** นายหน้าเห็นเฉพาะทรัพย์ที่ตัวเองสร้าง — ไม่ได้กรองในโค้ดนี้ แต่ RLS (migration 0005) กรองให้

### `property-filter-fields.tsx`
- ช่องในแผง "เงื่อนไข": ประเภท → รูปแบบการประกาศ → นายหน้า (แอดมิน) → ห้องนอน → ช่วงราคา
- ช่วงราคาเป็น dropdown (`SALE_RANGES`, `RENT_RANGES` จาก `lib/price-ranges.ts`) แต่ส่งค่าเป็น `sale_min/sale_max` ผ่าน input ซ่อน
- ราคาขายแสดงเมื่อเลือก "ขาย" หรือ "ทั้งหมด"; ราคาเช่าแสดงเมื่อเลือก "เช่า" หรือ "ทั้งหมด"

---

## 4. ฟอร์ม `app/(app)/properties/property-form.tsx` → `PropertyForm`

- **คืออะไร:** Client Component ใช้ทั้งหน้าเพิ่มและหน้าแก้ (รับ `action` เข้ามา: `createProperty` หรือ `updateProperty.bind(null, id)`)
- **ทำอะไร:**
  - 3 แท็บ (`FORM_TABS`): **ข้อมูลหลัก** (ชื่อโครงการ โซน ประเภท สถานะ รหัส วันที่ รูปแบบประกาศ ราคา) / **ห้องและเจ้าของ** / **คำบรรยายและวิดีโอ** — ทุกช่องอยู่ใน `<form>` เดียว บันทึกพร้อมกัน
  - `ListingTypePicker` ปุ่ม ขาย/เช่า/ขายและเช่า → `needsSalePrice` / `needsRentPrice` ตัดสินว่าแสดงช่องราคาไหน
  - ถ้าเปลี่ยนจาก "ขายและเช่า" เป็น "ขาย" แต่ช่องเช่ามีค่า → ขึ้นหมายเหตุ "ราคาเช่าจะถูกล้างเมื่อบันทึก" (ยังไม่ล้างทันที เผื่อกดผิด)
  - `MoneyField` ใส่จุลภาคเมื่อออกจากช่อง (`formatMoneyInput`)
  - เลือกเจ้าของด้วย `EntityPicker` ที่ค้นผ่าน `searchOwners` (จาก `owners/actions.ts`)
  - คำเตือนซ้ำ: `useDuplicateConfirm` + `DuplicateWarning` + `<ConfirmDuplicateField />` (ช่องซ่อน `confirm_duplicate`)
- **เรียกใช้:** `useFormAction`, `useFormTabs/FormTabBar/FormTabPanel`, `FormField`, `FilteredInput` + `filterDecimal`, `FormErrorBanner`, `lib/labels`, `lib/property-listing`, `lib/validation/property`, `property-labels.ts`
- **ฟังก์ชันย่อยในไฟล์:** `Section`, `ListingTypePicker`, `MoneyField`, `NumberField`, `OptionField`, `TextAreaField`

---

## 5. Server Action `app/(app)/properties/actions.ts`

| ฟังก์ชัน | ทำอะไร | เรียกอะไร |
|---|---|---|
| `searchProperties(query)` | ค้นทรัพย์ 10 รายการแรก สำหรับช่องเลือกทรัพย์ในฟอร์มผู้สนใจ | `getSessionUser`, `buildSearchOr` |
| `createProperty(prev, formData)` | เพิ่มทรัพย์ (ขั้นตอนในหัวข้อ 2) | `validateProperty`, `checkPropertyDuplicates`, `isDuplicateConfirmed`, `insert properties`, `revalidatePath`, `redirect` |
| `updateProperty(id, prev, formData)` | แก้ทรัพย์ เหมือน create แต่ตรวจซ้ำโดยไม่นับตัวเอง (`excludeId`) และ `update ... .eq('id', id)` — ไม่มีแถวกลับมา = ไม่พบ/ไม่มีสิทธิ์ | เหมือนข้างบน |
| `addPropertyPhoto(id, path)` | บันทึกแถวรูป; ตรวจว่า `path` ขึ้นต้นด้วย `{id}/` (กันแอบผูกรูปของทรัพย์อื่น) | `insert property_photos` |
| `deletePropertyPhoto(...)` | ลบแถวก่อน แล้วค่อยลบไฟล์ใน storage (ถ้าลบไฟล์ก่อนแล้วแถวลบไม่ได้ จะเหลือแถวที่รูปเสีย) | `delete property_photos`, `storage.remove` |
| `setPropertyShared(id, shared)` | เปิด/ปิดแชร์; อ่านค่ากลับมาเทียบ ถ้าขอเปิดแต่ได้ `false` = ทรัพย์ไม่ Active → คืนข้อความ `SHARE_MESSAGES.notActive` | `update properties`, `revalidatePath` 2 หน้า |

- ตัวช่วยในไฟล์: `formValues` (แปลงฟอร์ม), `propertyPayload` (ตรวจด้วย zod), `dbErrorState` (แปลงรหัสข้อผิดพลาดฐานข้อมูลเป็นข้อความไทย), `getSignedInClient`
- type `PropertyFormState` = ค่าที่ส่งกลับให้ฟอร์ม (message / fieldErrors / duplicates)

---

## 6. กฎตรวจ `lib/validation/property.ts`

- `parseMoney(raw)` อ่านราคา (ตัดจุลภาค ต้องเป็นตัวเลขบวก)
- `isListingType`, `needsSalePrice` (Sale / Sale and Rent), `needsRentPrice` (Rent / Sale and Rent)
- `corePropertySchema` = 7 ช่องหลักที่จำเป็น; `propertySchema` = ทุกช่อง
- **กฎข้ามช่อง** (`superRefine(checkPrices)`): ราคาที่ต้องใช้ต้องกรอก; ราคาของรูปแบบที่ไม่ได้เลือก → บันทึกเป็น `null` (`normalizePrices`) — กันข้อมูล "ขาย 0 บาท"
- ลิงก์วิดีโอต้องขึ้นต้นด้วย `https://`; ชั้นติดลบได้ถึง -5 (ใต้ดิน)
- `validateProperty(input)` — ถ้ามีช่องอื่นผิด zod จะข้ามกฎราคา จึงตรวจ `corePropertySchema` อีกรอบ ให้ผู้ใช้เห็นข้อผิดพลาดครบในครั้งเดียว

---

## 7. หน้ารายละเอียด `app/(app)/properties/[id]/page.tsx`

- **ทำอะไร:**
  1. ดึง 2 อย่างพร้อมกัน (`Promise.all`): ทรัพย์ + เจ้าของ (`owner:owners(...)`), รายการรูป
  2. id ผิดรูปแบบ (`22P02`) หรือไม่พบ → `notFound()`
  3. `?edit=1` → แสดง `PropertyForm` โหมดแก้ไข
  4. ขอลิงก์รูปทุกรูปใน **คำขอเดียว** `createSignedUrls(..., 3600)` (ลิงก์อายุ 1 ชั่วโมง เพราะ bucket เป็นแบบส่วนตัว)
  5. หัวหน้า: ป้ายสถานะ + รูปแบบประกาศ + อัปเดตล่าสุด, ปุ่มแก้ไข, `TrashButton`
  6. `ShareLink` อยู่ใต้หัวข้อ **ทุกแท็บ** (คัดลอกส่งลูกค้าได้ทันที)
  7. แท็บ `PROPERTY_TABS`: ข้อมูล | รูปภาพ (`PhotoUploader` + `DownloadAllPhotosButton`) | ประวัติ (`AuditHistory`)
  8. แอดมินเห็น `OwnershipCard` (โอนนายหน้าผู้ดูแล)
- **เรียกใช้:** `lib/share` (`sharePath`, `shareBlockedReason`), `lib/property-listing` (`priceLines`), `detail-tabs`, `saved-toast`, `breadcrumb`, `ownership-card`, `property-labels`

### `photo-uploader.tsx` → `PhotoUploader`
- เลือกหลายรูปได้ ถ้าเกินที่เหลือ (สูงสุด `PHOTO_MAX_COUNT` = 6) อัปโหลดเฉพาะส่วนที่พอ พร้อมแจ้ง
- ย่อด้วย `resizeImageFile` → อัปโหลดด้วย `createClient()` ฝั่งเบราว์เซอร์ → `addPropertyPhoto`
- ลบรูปด้วย `DeleteButton` → `deletePropertyPhoto` (มีกล่องยืนยัน — รูปลบถาวร ไม่เข้าถังขยะ)

### `lib/resize-image.ts` + `lib/photo-limits.ts`
- `resizeImageFile(file)` ใช้ `canvas` ของเบราว์เซอร์ ย่อให้ด้านยาวไม่เกิน `PHOTO_MAX_DIMENSION` (1280) เป็น JPEG คุณภาพ `PHOTO_JPEG_QUALITY` (0.78) — ประหยัดพื้นที่และเปิดบนมือถือเร็ว
- ฐานข้อมูลกันซ้ำอีกชั้น: trigger `property_photos_check_limit` ไม่ให้เกิน 6 รูป

### `components/download-all-photos-button.tsx`
- โหลดไลบรารี `jszip` เฉพาะตอนกด (`await import('jszip')`) → ดึงรูปจาก signed URL → รวมเป็น zip → ดาวน์โหลด

### `components/share-link.tsx` → `ShareLink`
- สวิตช์ (`role="switch"`) เปิด/ปิดแชร์ → `setPropertyShared` → toast "เปิด/ปิดการแชร์เรียบร้อยแล้ว"
- ปิดแชร์ต้องยืนยันใน `ConfirmDialog` (ลิงก์ที่ส่งไปแล้วจะเปิดไม่ได้)
- ทรัพย์ไม่ Active → สวิตช์กดไม่ได้ + แสดงเหตุผลจาก `shareBlockedReason`
- ช่องลิงก์ + ปุ่มคัดลอก (ต่อ `window.location.origin` + `sharePath(id)`)

### `components/property-badges.tsx`
- `PropertyStatusBadge` (พร้อมขาย/เช่า, ขายแล้ว, เช่าแล้ว, ยกเลิกการประกาศ), `ListingTypeBadge`, `PriceList` (ใช้ `priceLines`)

---

## 8. แสดงราคา `lib/property-listing.ts`
- `formatSaleShort(4_500_000)` → `4.5 ลบ.`; `formatRentShort(18000)` → `18,000 บ./ด.`
- `priceLines(p)` → บรรทัดราคาตามรูปแบบประกาศ แต่ละบรรทัดมี `short` (บนจอ) และ `full` (ให้โปรแกรมอ่านจอ เช่น "ราคาขาย 4,500,000 บาท") ไม่มีบรรทัดราคา 0
- `formatMoneyInput(raw)` ใส่จุลภาคในช่องราคา
- **ใครเรียก:** หน้ารายการ, รายละเอียด, หน้าแชร์, ฟอร์ม, หน้าเจ้าของ

## 9. กฎแชร์ `lib/share.ts`
- `SHARE_MESSAGES` ข้อความไทย (ไม่ Active / บันทึกไม่สำเร็จ / หมดเวลา / ไม่พบ)
- `shareBlockedReason(status)` → `null` ถ้าเปิดได้ (เฉพาะ `Active`) ไม่งั้นคืนเหตุผล
- `sharePath(id)` → `/share/property/{id}`

## 10. ป้ายอัปเดตล่าสุด `lib/recency.ts`
- `getDaysSince(date)` จำนวนวันนับจากวันที่ถึงวันนี้
- `getRecencyBucket(date)` → เขียว ≤ 30 วัน / เหลือง 31–90 / แดง > 90 / เทา ไม่มีวันที่
- ใช้ใน `components/ui/recency-badge.tsx`

---

## 11. หน้าแชร์ลูกค้า `app/share/property/[id]/page.tsx`

- **คืออะไร:** หน้าที่ลูกค้าเปิดจากลิงก์ ไม่ต้องล็อกอิน (`proxy.ts` ยกเว้น `/share/`)
- **ดึงข้อมูลอย่างไร (สำคัญเรื่องความปลอดภัย):**
  - ใช้ `createPublicClient()` (สิทธิ์ผู้ไม่ล็อกอิน)
  - `getPublicProperty(id)` อ่านจาก **view `public_property_listings`** เท่านั้น เลือกเฉพาะคอลัมน์ที่เปิดเผยได้ (`PUBLIC_COLUMNS`) — **ไม่มีเลขห้อง ข้อมูลเจ้าของ คำบรรยายภายใน**
  - view นี้มีเฉพาะทรัพย์ที่ `is_shared` + ไม่อยู่ในถังขยะ + สถานะ `Active`
  - รูป: อ่าน `property_photos` แล้วขอ signed URL ทีเดียวด้วย `createSignedUrls`
  - `getShareContact(id)` → RPC `share_contact` (migration 0004) คืนชื่อ/เบอร์/LINE ของนายหน้าผู้ดูแล + เบอร์/อีเมล/LINE OA/WhatsApp ของบริษัท — ถ้าเรียกไม่ได้ ซ่อนกล่องติดต่อ หน้าไม่พัง
- **`generateMetadata`:** ตั้งชื่อหน้า คำอธิบาย และรูปตัวอย่าง (og:image) ตอนวางลิงก์ใน LINE/Facebook; ปิดแชร์แล้ว → "อสังหาริมทรัพย์นี้ปิดการเผยแพร่แล้ว"
- **หน้าตา:** หัวเว็บโลโก้ (`LogoMark` + `BrandName`) → ป้ายรูปแบบประกาศ/ประเภท + ชื่อ + โซน → ซ้าย: รูป (`PhotoCarousel`), กลุ่มข้อมูล "ข้อมูลประกาศ" และ "ห้องและพื้นที่" (ไอคอน `SpecIcon`), "รายละเอียดเพิ่มเติม" (+ ปุ่มวิดีโอเฉพาะลิงก์ https) → ขวา: การ์ดราคา + การ์ดติดต่อ (`ContactButton`) → แถบโทรล่างจอบนมือถือ
- **ตัวช่วยในไฟล์:** `ContactButton`, `digits`, `lineHref`, `lineOaHref`, `waHref` (แปลง 08x → 668x สำหรับ wa.me)
- พื้นหลังโปร่งใส จึงเห็นภาพเมือง (`CityBackdrop` สีฟ้าจาง) จาก `app/layout.tsx`

### `og-image/route.ts` → `GET`
- **ทำไมมี:** เดิมใช้ signed URL อายุ 1 ปีเป็นรูปตัวอย่าง → ปิดแชร์แล้วรูปยังเปิดได้ จึงเปลี่ยนเป็นเส้นทางของเราเอง
- **ทำอะไร:** ตรวจ `public_property_listings` ว่ายังเปิดแชร์ → เอารูปแรก → ดาวน์โหลดจาก storage → ส่งรูปกลับ แคชแค่ 5 นาที (`max-age=300`)
- ปิดแชร์แล้ว → 404 ทันที

### `not-found.tsx` (ในโฟลเดอร์แชร์)
- หน้าที่ลูกค้าเห็นเมื่อทรัพย์ปิดแชร์/ถูกลบ มีโลโก้ ไม่โชว์ข้อความเทคนิค

### `components/photo-carousel.tsx` → `PhotoCarousel`
- กรอบ 4:3 + แถบรูปย่อ + กดดูเต็มจอ (ลูกศร / ปัดซ้ายขวา / คีย์บอร์ด / Esc)

---

## 12. ฐานข้อมูลที่เกี่ยวกับส่วน A

| ชื่อ | ชนิด | หน้าที่ |
|---|---|---|
| `properties` | ตาราง | ข้อมูลทรัพย์ (`created_by` = นายหน้าผู้ดูแล, `is_shared`, `listing_type`, `sale_price`, `rent_price`, `deleted_at`) |
| `property_photos` | ตาราง | แถวรูป (`storage_path`, `sort_order`) |
| `property-photos` | storage bucket (ส่วนตัว) | ไฟล์รูป ต้องใช้ signed URL |
| `public_property_listings` | view (`security_invoker`) | ทรัพย์ที่เปิดแชร์ เฉพาะคอลัมน์สาธารณะ — anon อ่านได้ |
| `properties_unshare_when_inactive` | trigger | สถานะไม่ใช่ Active → ปิดแชร์อัตโนมัติ |
| `property_photos_check_limit` | trigger | สูงสุด 6 รูปต่อทรัพย์ |
| `property_duplicates` | RPC | หาทรัพย์ที่ชื่อโครงการ + เลขห้อง + ชั้น ตรงกัน (ตรวจเฉพาะเมื่อกรอกเลขห้อง — `shouldCheckPropertyDuplicate`) |
| `share_contact` | RPC (0004) | ข้อมูลติดต่อในหน้าแชร์ คืนเฉพาะทรัพย์ที่เปิดแชร์ |
| `is_property_shared`, `is_property_photo_path_shared` | ฟังก์ชัน | ใช้ในนโยบาย storage: anon อ่านรูปได้เฉพาะทรัพย์ที่เปิดแชร์ |
| policy ใน `0005` | RLS | นายหน้าเห็น/แก้ทรัพย์และรูปเฉพาะที่ตัวเองสร้าง |

---

## 13. คำถามที่อาจโดนถาม (ส่วน A)
- **ลูกค้าเห็นเบอร์เจ้าของหรือเลขห้องไหม?** ไม่เห็น หน้าแชร์อ่านจาก view `public_property_listings` ที่ไม่มีคอลัมน์เหล่านั้น
- **ปิดแชร์แล้ว ลิงก์เก่ายังเปิดได้ไหม?** ไม่ได้ view จะไม่คืนแถว → หน้า not-found; รูป og-image ก็ 404
- **ทรัพย์ขายแล้วแต่ลืมปิดแชร์?** trigger ในฐานข้อมูลปิดให้เองเมื่อเปลี่ยนสถานะจาก Active
- **ทำไมย่อรูปก่อนอัปโหลด?** รูปจากมือถือใหญ่หลาย MB ย่อแล้วเปิดเร็วและประหยัดพื้นที่
- **เลือก "ขาย" อย่างเดียว ราคาเช่าที่กรอกค้างไว้ไปไหน?** บันทึกเป็น `null` (`normalizePrices`) และมีหมายเหตุบอกก่อนบันทึก
- **เตือนทรัพย์ซ้ำแล้วบันทึกต่อได้ไหม?** ได้ กด "บันทึกต่อ" → ส่ง `confirm_duplicate=true` ข้ามการตรวจซ้ำครั้งนั้น (เป็นคำเตือน ไม่ใช่การห้าม)
- **ลิงก์รูปในหน้าระบบหมดอายุเมื่อไร?** 1 ชั่วโมง (`createSignedUrls(..., 3600)`) โหลดหน้าใหม่ก็ได้ลิงก์ใหม่
