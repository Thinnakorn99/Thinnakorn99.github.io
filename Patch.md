# Patch
> การอัปเดตและแก้ไขเพื่อความมั่นคงปลอดภัยของระบบ (Security Update & Patch Management)  
> **จัดทำโดย:** Thinnakorn Jintakawes

### คำนิยามจาก CISSP
*"Patch: An update/fix for an IT asset."*

**คำแปลและอธิบาย:** การอัปเดตหรือชุดคำสั่งแก้ไขสำหรับสินทรัพย์ทางสารสนเทศ (IT Asset) เพื่อซ่อมแซมจุดบกพร่อง อุดช่องโหว่ความปลอดภัย และเพิ่มประสิทธิภาพของระบบ

อ้างอิง: [ISC2 CISSP Student Glossary](https://www.isc2.org/certifications/cissp/cissp-student-glossary)

---

### นิยามจากแหล่งอื่นที่น่าเชื่อถือ

#### CompTIA Security+ Courseware Glossary
*"A piece of software designed to update, fix, or improve a computer program or its supporting data. This includes fixing security vulnerabilities, resolving bugs, or adding new features."*

**คำแปลและอธิบาย:** ซอฟต์แวร์ที่พัฒนาขึ้นเพื่อปรับปรุง ซ่อมแซม หรือเพิ่มความสามารถของโปรแกรมคอมพิวเตอร์ รวมถึงการแก้ไขช่องโหว่ความปลอดภัย และแก้บั๊กข้อผิดพลาด

#### National Institute of Standards and Technology (NIST CSRC Glossary)
*"A “repair job” for a piece of programming; also known as a “fix.” A patch is the immediate solution to an identified problem that is provided to users; it can sometimes be downloaded from the software maker's Web site."*

**คำแปลและอธิบาย:** งานซ่อมแซมโปรแกรมหรือชุดคำสั่งแก้ไข (Fix) ที่ผู้พัฒนาจัดทำขึ้นเพื่อเป็นทางออกเร่งด่วนในการแก้ปัญหาหรือช่องโหว่ที่ตรวจพบ โดยผู้ใช้งานสามารถดาวน์โหลดจากเว็บไซต์ของผู้ผลิตซอฟต์แวร์มาติดตั้งได้

อ้างอิง: [NIST Computer Security Resource Center (CSRC) Glossary](https://csrc.nist.gov/glossary/term/patch)

---

### คำแปลด้วย GenAI (2 เครื่องมือ)

#### เครื่องมือที่ 1: Google Gemini
*Prompt: แปลคำว่า "Patch" ในบริบทของ Cybersecurity ตามนิยาม CISSP "An update/fix for an IT asset" ให้เข้าใจง่ายและถูกต้องตามหลักวิชาการ*

> "แพตช์ (Patch) ในบริบทความมั่นคงปลอดภัยไซเบอร์ หมายถึง โค้ดหรือซอฟต์แวร์ส่วนเพิ่มเติมที่สร้างขึ้นเพื่อซ่อมแซมและอุดช่องโหว่ของระบบ เพื่อไม่ให้ผู้ไม่หวังดีใช้เป็นช่องทางเจาะระบบได้ เปรียบเสมือนการนำแผ่นปะมาซ่อมรอยรั่วเพื่อความปลอดภัย"

#### เครื่องมือที่ 2: ChatGPT (OpenAI)
*Prompt: แปลและสรุปความหมายของ "Patch" ในทาง Computer Security พร้อมอธิบายความสำคัญสั้นๆ*

> "แพตช์ คือชุดคำสั่งปรับปรุงซอฟต์แวร์ที่ผู้พัฒนาปล่อยออกมาเพื่อแก้ไขจุดบกพร่อง (Bugs) หรือช่องโหว่ความปลอดภัย (Security Flaws) การติดตั้งแพตช์อย่างสม่ำเสมอเป็นมาตรการป้องกันพื้นฐานที่สำคัญที่สุดในการลดความเสี่ยงจากการถูกโจมตีทางไซเบอร์"

---

### ตัวอย่างในโลกความเป็นจริง

#### 1. ตัวอย่างในชีวิตประจำวัน (Daily Life)
- **การอัปเดตความปลอดภัยบนสมาร์ตโฟน (iOS / Android Security Updates):** การที่โทรศัพท์แจ้งเตือนให้อัปเดตย่อยเพื่อปิดช่องโหว่ Zero-Day ป้องกันไม่ให้มัลแวร์ขโมยรหัสผ่านหรือข้อมูลแอปธนาคาร
- **การอัปเดตเว็บเบราว์เซอร์ (Google Chrome):** ผู้พัฒนาจะปล่อย Patch มาให้อัปเดตทันทีที่พบช่องโหว่ร้ายแรง เพื่อป้องกันเว็บไซต์อันตรายฝังโค้ดโจมตีเครื่องผู้ใช้

#### 2. ตัวอย่างในชีวิตการทำงาน (Workplace & Enterprise IT)
- **Patch Tuesday และระบบ Patch Management:** ฝ่าย IT ในองค์กรต้องมีรอบการทดสอบและปล่อยอัปเดตความปลอดภัยให้กับระบบปฏิบัติการ Windows และเซิร์ฟเวอร์ในทุกวันอังคารที่ 2 ของเดือน
- **กรณีศึกษา WannaCry Ransomware (2017):** ไวรัสเรียกค่าไถ่ที่โจมตีระบบโรงพยาบาลและบริษัททั่วโลกผ่านช่องโหว่ EternalBlue ซึ่ง Microsoft ได้ออกแพตช์ `MS17-010` มาก่อนแล้วถึง 2 เดือน แต่องค์กรที่ถูกโจมตีไม่ได้ทำการอัปเดตแพตช์ จึงทำให้เกิดความเสียหายมหาศาล
