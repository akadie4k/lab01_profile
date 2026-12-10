# Lab L3 · answers.md (TH)

ชื่อ-สกุล: นายธนภัทร ชุพรัตน์
รหัสนักศึกษา: 67120618
ลิงก์ repo: https://github.com/akadie4k/lab01_profile/tree/lab03

## Q1 · Requirement → โค้ด

เลือก AC3 เรื่องรหัสนักศึกษา อยู่ในฟังก์ชัน `validateStudentId` ไฟล์ `validators.dart`

บรรทัด 21 `if (!_digits.hasMatch(text)) return 'Digits only';` ดักกรณีมีตัวอักษรปน เช่น 66a2345 ส่วนบรรทัด 22 `if (text.length < 7 || text.length > 10) return 'Must be 7–10 digits';` ดักกรณีจำนวนหลักไม่ถูก เช่น 661234 ที่มีแค่ 6 หลัก

test ที่เช็กข้อนี้คือ `AC3: student ID with a letter is Digits only` กับ `AC3: 6 and 11 digits are rejected, 7 and 10 are OK` ใน `validators_test.dart` แล้วก็มี `AC3: student ID errors` ใน `register_page_test.dart` ที่ลองกดปุ่มบนหน้าฟอร์มด้วย

ถ้าเปลี่ยนเป็น 8 หลักพอดี แก้แค่บรรทัด 22 เป็น `if (text.length != 8) return 'Must be 8 digits';` แต่ต้องตามไปแก้ test ด้วย เพราะรหัส 6612345 ที่ใช้อยู่มี 7 หลัก จะกลายเป็นไม่ผ่านทันที

## Q2 · Event flow

พอกด Register ปุ่มจะเรียก `_register()` จาก `onPressed` อย่างแรกที่ทำคือ `_formKey.currentState!.validate()` ซึ่งจะไล่เรียก validator ของทั้ง 4 ช่อง ถ้ามีช่องไหนผิดก็ขึ้นข้อความแดงแล้ว `return` ออกเลย ไม่ทำต่อ

ถ้าผ่านหมด จะเก็บชื่อกับรหัสที่ `trim()` แล้วไว้ก่อน จากนั้น `setState` บวก `_count` ต่อด้วย `showSnackBar` แล้วค่อย `clear()` ทุกช่อง พอจบฟังก์ชัน Flutter จะ `build()` หน้าใหม่ เราเลยเห็นตัวเลขเปลี่ยนพร้อมกับ SnackBar เด้งขึ้นมา

ที่ `_count++` ต้องอยู่ใน `setState` เพราะเลขนี้เอาไปโชว์ใน `build()` ถ้าบวกเฉย ๆ ค่าในตัวแปรเปลี่ยนจริง แต่ Flutter ไม่รู้ว่าต้องวาดใหม่ เลขบนจอก็ค้างอยู่ที่เดิม ส่วน SnackBar ไม่ได้ใช้ตัวแปรในหน้าเรา `ScaffoldMessenger` เป็นคนจัดการแสดงให้เอง เลยไม่ต้องใช้

## Q3 · ลำดับการตรวจและค่าขอบ

เรียงแบบนี้เพื่อให้ข้อความที่ขึ้นตรงกับสิ่งที่ผู้ใช้ทำผิดจริง ๆ ถ้าไม่เช็กว่างก่อน ช่องที่ยังไม่ได้กรอกจะขึ้น “Digits only” ซึ่งอ่านแล้วงง หรือถ้าเช็กความยาวก่อนตัวเลข คนที่พิมพ์ 66ab จะเห็น “Must be 7–10 digits” ก็อาจพิมพ์ตัวอักษรเพิ่มจนครบ แล้วค่อยมาเจอว่าต้องเป็นตัวเลขอีกที

ค่าขอบที่ใช้

- Year: 0 กับ 1 เพราะขั้นต่ำคือ 1 เลย 0 ต้องไม่ผ่าน ส่วน 1 ต้องผ่าน
- Student ID: 661234 (6 หลัก) กับ 6612345 (7 หลัก) เพราะขั้นต่ำคือ 7 หลัก

เลือกค่าที่ติดกันตรงขอบ เพราะถ้าเขียนเครื่องหมายผิด เช่น `<= 7` แทน `< 7` รหัส 7 หลักจะไม่ผ่านทันที แต่ถ้าลองแค่รหัส 8 หลักจะไม่มีทางรู้เลย

## ตารางทดสอบ

| ประเภท | input หรือการกระทำ | ผลที่คาดหวัง | ผลจริง |
|---|---|---|---|
| AC1 | ทุกช่องว่าง กด Register | “Required” 4 ช่อง ไม่มี SnackBar | ขึ้น “Required” ครบ 4 ช่อง ไม่มี SnackBar ตรงตามคาด (flutter test) |
| AC2 | Name “  Nok  ” ช่องอื่นถูก | SnackBar “Registered: Nok (6612345)” | ขึ้น “Registered: Nok (6612345)” ช่องว่างหัวท้ายถูกตัด ตรงตามคาด (flutter test) |
| AC3 | Student ID “66a2345” | “Digits only” | ขึ้น “Digits only” ตรงตามคาด (flutter test) |
| AC3 | Student ID “661234” (6 หลัก) | “Must be 7–10 digits” | ขึ้น “Must be 7–10 digits” ตรงตามคาด (flutter test) |
| AC4 | Email “nok@mail” | “Invalid email” | ขึ้น “Invalid email” ใต้ช่อง Email ตรงตามคาด |
| AC5 | Year 0 แล้ว 9 | “Must be 1–8” ทั้งสองค่า | ทั้ง 0 และ 9 ขึ้น “Must be 1–8” ใต้ช่อง Year ตรงตามคาด |
| AC5 | Year 1 แล้ว 8 | ผ่าน ไม่มี error | ทั้ง 1 และ 8 ผ่าน ไม่มี error ตรงตามคาด (flutter test) |
| AC6 | กรอกถูกทุกช่อง กด Register | SnackBar ช่องว่างหมด “Registered: 1” | SnackBar ขึ้น “Registered: Nok (6612345)” ทุกช่องว่าง ตัวนับเป็น “Registered: 1” ตรงตามคาด |

แถวที่เขียนว่า (flutter test) คือผลจากการรัน `flutter test` ผ่านครบ 13 test แถวที่เหลือลองกดบนแอปเอง

## การใช้ AI

ใช้ Claude ช่วยอธิบายขั้นตอน เขียนโค้ดตามสไลด์
