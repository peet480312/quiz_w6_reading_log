# Quiz Q1 + Q2 · ส่วนปฏิบัติ · คำตอบ

ชื่อ-สกุล: นนทพัทธ์ เพชรกรณ์ (Nontaphat Petgorn)  
รหัสนักศึกษา: 67115253  
ค่าของฉัน (จาก `lib/config.dart:3,9,12`): minTitle = 3 · maxPages = 300

## A1 · validation (Q1)

โค้ด validateTitle ของฉัน (`lib/validators.dart:3–10`):

```dart
String? validateTitle(String? v) {
  final title = (v ?? '').trim();
  if (title.isEmpty) return 'กรุณากรอกชื่อหนังสือ';
  if (title.length < minTitle) {
    return 'ชื่อต้องยาวอย่างน้อย $minTitle ตัวอักษร';
  }
  return null;
}
```

- input ที่ไม่ผ่าน: `ab` มีความยาว 2 ตัวอักษร และจำนวนหน้า 100
- ผลจริง: แสดงข้อความ “ชื่อต้องยาวอย่างน้อย 3 ตัวอักษร” และไม่สามารถเพิ่มหนังสือได้
- input ที่ผ่านพอดีขอบ: `  abc  ` มีความยาว 3 ตัวอักษรหลัง trim และจำนวนหน้า 100
- ผลจริง: สามารถบันทึกหนังสือได้สำเร็จ โดยแสดงชื่อ `abc` ในหน้า Home และจำนวนหนังสือเพิ่มจาก 3 เป็น 4 เล่ม

ช่องว่างด้านหน้าและด้านหลังไม่เปลี่ยนผลการตรวจสอบ เพราะบรรทัดที่ 4 ใช้ trim() เพื่อตัดช่องว่างออกก่อนตรวจสอบความยาวที่บรรทัดที่ 6

## A2 · setState (Q1)

บรรทัดที่เรียก setState หลังจากกดอ่านจบแล้ว อยู่ใน `lib/screens/home_screen.dart:37`

```dart
setState(() => b.finished = true);
```

ผมทดลองเปลี่ยนเป็น

```dart
b.finished = true;
```

ผลการทดลองจริง:

ก่อนทดลอง หน้า Home แสดงอ่านจบ 1/4 เล่ม จากนั้นผมกดหนังสือ Clean Code และกดอ่านจบแล้ว เมื่อกลับมาหน้า Home ตัวนับยังแสดงอ่านจบ 1/4 เล่ม ชื่อหนังสือยังไม่ถูกขีดฆ่า และไอคอนยังเป็นรูปหนังสือเหมือนเดิม

เหตุผลคือการกำหนดค่า `b.finished = true` เป็นการเปลี่ยนข้อมูลภายใน Book แต่ไม่ได้แจ้งให้ Flutter สร้าง UI ใหม่โดยตรง ทำให้หน้าจอยังคงแสดงข้อมูลเดิมจนกว่าจะเกิดการ build ใหม่

หลังทดลองเสร็จ ผมใส่ setState กลับคืนและทดสอบใหม่ โดยเพิ่มหนังสือ Clean Code จำนวน 120 หน้า แล้วกดอ่านจบแล้ว ผลคือหน้าจอแสดงอ่านจบ 1/1 เล่ม ชื่อหนังสือถูกขีดฆ่า และไอคอนเปลี่ยนเป็นเครื่องหมายถูกตามปกติ

## A3 · รับผลลัพธ์จาก Add (Q2)

โค้ดใน Home ที่รอผลจาก AddScreen (`lib/screens/home_screen.dart:18–27`):

```dart
Future<void> _openAdd() async {
  final book = await Navigator.push<Book>(
    context,
    MaterialPageRoute<Book>(
      builder: (_) => const AddScreen(),
    ),
  );
  if (!mounted || book == null) return;
  setState(() => _books.add(book));
}
```

เมื่อกด Back จากหน้า Add โดยไม่บันทึก จะได้รับค่า null และเงื่อนไขที่บรรทัดที่ 25 จะ return ออกจากฟังก์ชัน ทำให้ไม่มีการเพิ่มหนังสือลงในรายการ

ต้องตรวจสอบ mounted หลัง await เพราะระหว่างรอผลลัพธ์จาก AddScreen นั้น State ของ Home อาจถูก dispose ไปแล้ว หากเรียก setState ขณะที่ State ไม่ได้ mounted จะทำให้เกิดข้อผิดพลาดได้

เมื่อได้รับ Book ที่ไม่ใช่ null โปรแกรมจะเรียก setState ที่บรรทัดที่ 26 เพื่อเพิ่มหนังสือลงในรายการและอัปเดตหน้าจอ

## A4 · ข้อมูลระหว่างหน้า (Q2)

Home ส่งข้อมูล Book ที่ผู้ใช้เลือกไปยัง DetailScreen ผ่าน constructor โดยใช้ `DetailScreen(book: b)` ใน `lib/screens/home_screen.dart:29–35` และรับข้อมูลผ่าน constructor ใน `lib/screens/detail_screen.dart:6–8`

เมื่อผู้ใช้กดอ่านจบแล้ว DetailScreen จะส่งค่า true กลับด้วยคำสั่ง `Navigator.pop(context, true)` ใน `lib/screens/detail_screen.dart:25`

Home ตรวจสอบผลลัพธ์ที่ `lib/screens/home_screen.dart:36` และเปลี่ยนสถานะหนังสือผ่าน setState ที่บรรทัดที่ 37

รายการ `_books` ถูกเก็บไว้ใน `_HomeScreenState` ที่ `lib/screens/home_screen.dart:15–16` เพราะ Home เป็นเจ้าของรายการหนังสือและตัวนับจำนวนหนังสือที่อ่านจบ

AddScreen มีหน้าที่รับข้อมูล ตรวจสอบข้อมูล และสร้าง Book ใหม่แล้วส่งกลับไปยัง Home ตามโค้ดใน `lib/screens/add_screen.dart:18–25` จึงไม่จำเป็นต้องเก็บรายการหนังสือแยกเอง

TextEditingController ทั้งสองตัวถูก dispose ใน `lib/screens/add_screen.dart:28–32` เพื่อคืนทรัพยากรเมื่อหน้า Add ถูกนำออก

## การใช้ AI และแหล่งข้อมูล

- ใช้ ChatGPT ช่วยอ่านโจทย์และ Starter Code พัฒนาโค้ด P1–P6 อธิบาย validation, setState, navigation และ dispose รวมถึงช่วยตรวจสอบและร่างคำตอบ A1–A4
- ใช้เอกสาร Quiz_W6_Practical_EN.pdf, README.md และ Starter Code ที่อาจารย์ให้เป็นหลัก
- ได้ทดลองรันแอปจริงบน Chrome ทดสอบการเพิ่มหนังสือ การตรวจสอบข้อมูลผิด การแสดงชื่อหนังสือยาว การเปลี่ยนสถานะอ่านจบ และถ่ายภาพหลักฐาน S1–S4
- ได้ทดลองค่าขอบของชื่อหนังสือใน A1 และนำ setState ออกชั่วคราวใน A2 จากนั้นคืนโค้ดเดิมและทดสอบการทำงานอีกครั้ง
- ผลการรัน flutter analyze: No issues found!
- ผลการรัน flutter test: +1: All tests passed!