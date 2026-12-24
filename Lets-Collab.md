# งาน Let's Collab

## 1. ข้อมูลที่ใช้

ตัวอย่างการใช้งานบนเครื่อง **Ubuntu ส่วนตัว** โดยมีผู้ใช้งานและข้อมูลการเชื่อมต่อดังนี้

| User | Device / App | Terminal | Login time | IP Address |
|---|---|---|---|---|
| `root` | `macOS/Terminal` | `pts/0` | 2026-12-22 23:26 | `100.110.46.118` |
| `kunuch` | `macOS/Terminal` | `pts/1` | 2026-12-22 23:58 | `100.110.46.118` |
| `thinnakorn` | `Window/CMD` | `pts/2` | 2026-12-22 23:59 | `100.93.202.45` |

ตรวจสอบผู้ใช้งานที่กำลัง Login อยู่ด้วยคำสั่ง `who` โดย `root`

![เช็ค who](public/lets-collab-check-who.png)

## 2. ขั้นตอนการทำ

### ขั้นตอนที่ 1: สร้าง User และกำหนดรหัสผ่าน

เข้าสู่ระบบด้วยสิทธิ์ `root` จากนั้นสร้างผู้ใช้งาน `kunuch` และ `thinnakorn` พร้อมกำหนดรหัสผ่านให้แต่ละ User

```bash
useradd kunuch
passwd kunuch

useradd thinnakorn
passwd thinnakorn
```

เมื่อใช้คำสั่ง `passwd` ระบบจะให้กรอกรหัสผ่านใหม่และกรอกซ้ำเพื่อยืนยัน โดยขณะพิมพ์รหัสผ่านจะไม่มีตัวอักษรแสดงบนหน้าจอ

ภาพตัวอย่างการสร้าง User และกำหนดรหัสผ่าน:

![การสร้าง User และกำหนดรหัสผ่าน](public/lets-collab-create-user.png)

### ขั้นตอนที่ 2: SSH เข้าสู่ระบบและตรวจสอบ User

ให้ผู้ใช้งานแต่ละคนเปิด Terminal จากเครื่องของตนเอง แล้วเชื่อมต่อมายัง Ubuntu Server ด้วยชื่อ User และรหัสผ่านที่ได้รับ

```bash
ssh kunuch@<SERVER_IP>
```

และ

```bash
ssh thinnakorn@<SERVER_IP>
```

เมื่อล็อกอินสำเร็จ ให้ทดลองใช้คำสั่งต่อไปนี้

```bash
who
whoami
```

- `who` ใช้ตรวจสอบว่ามี User ใดกำลัง Login อยู่บ้าง พร้อมแสดง Terminal และข้อมูลการเชื่อมต่อ
- `whoami` ใช้ตรวจสอบชื่อ User ปัจจุบันที่กำลังใช้งานอยู่

ภาพตัวอย่างผลลัพธ์จากการตรวจสอบการ Login ด้วยคำสั่ง `who`:

ภาพตัวอย่างผลลัพธ์จาก kunuch (SSH ด้วย macOS/Terminal):
![ผลลัพธ์คำสั่ง who ของ kunuch](public/lets-collab-kunuch-who.png)

ภาพตัวอย่างผลลัพธ์จาก thinnakorn (SSH ด้วย Window/CMD):
![ผลลัพธ์คำสั่ง who ของ thinnakorn](public/lets-collab-thinnakorn-who.png)

## 3. ผลลัพธ์

จากการทดสอบ พบว่าผู้ใช้งานทั้ง 2 คนสามารถ Login เข้าสู่ Ubuntu Server ได้ โดยตรวจสอบชื่อ User ปัจจุบันด้วย `whoami` ได้ดังนี้

| User | ผลลัพธ์จาก `whoami` |
|---|---|
| `kunuch` | `kunuch` |
| `thinnakorn` | `thinnakorn` |

ส่วนคำสั่ง `who` จะแสดงรายการ Session ที่กำลัง Login อยู่ เช่น `kunuch` และ `thinnakorn` ตามภาพตัวอย่างในขั้นตอนที่ 2

## 4. สมาชิกในกลุ่ม ง๊องแง๊ง เงอะงะ

[Kunuch Sitthinet 6630200071](https://zChuckyX.github.io/Lets-Collab) <br>
[Thinnakorn Jintakawes 6630200225](https://thinnakorn99.github.io/Lets-Collab)
