# Boss Scout

**[ภาษาไทย](#th)** | **[English](#en)**

เครื่องมือค้นหานักเตะและสตาฟสำหรับเกม **Boss 01/02** ใช้ในเบราว์เซอร์ ไม่ต้องติดตั้ง มีปุ่มสลับภาษาไทยและอังกฤษ

An unofficial scouting tool for the football manager game **Boss 01/02**. Runs in the browser, nothing to install. Thai and English interface.

### เปิดใช้งาน / Open the tool

## https://mongsmartmong.github.io/boss-scout/

---

<a name="th"></a>

# ภาษาไทย

## สารบัญ

- [Boss Scout คืออะไร](#th-what)
- [เริ่มใช้ใน 4 ขั้น](#th-start)
- [ทำอะไรได้](#th-features)
- [คะแนนตำแหน่งคืออะไร](#th-score)
- [อ่านค่าพลังอย่างไร](#th-attr)
- [ค่าซ่อนและบุคลิก](#th-hidden)
- [แท็บสตาฟ](#th-staff)
- [ความเป็นส่วนตัว](#th-privacy)
- [อุปกรณ์และรุ่นของเกมที่รองรับ](#th-compat)
- [แก้ปัญหาเบื้องต้น](#th-trouble)
- [ข้อจำกัดและข้อควรรู้](#th-limits)
- [แจ้งปัญหาหรือเสนอแนะ](#th-report)
- [เครดิต](#th-credit)

<a name="th-what"></a>

## Boss Scout คืออะไร

Boss Scout อ่านไฟล์เซฟของเกม Boss 01/02 แล้วแสดงนักเตะและสตาฟทุกคนในเกม พร้อมค่าพลังจริงทั้งหมด รวมถึงค่าที่เกมไม่แสดง เช่น CA (ความสามารถปัจจุบัน), PA (ศักยภาพสูงสุด), ความสม่ำเสมอ และบุคลิก

ใช้สำหรับหานักเตะที่เหมาะกับตำแหน่งที่ต้องการ หาดาวรุ่ง หานักเตะที่สัญญาใกล้หมด และหาสตาฟฝีมือดี

<a name="th-start"></a>

## เริ่มใช้ใน 4 ขั้น

1. เซฟเกมใน Boss 01/02 ตามปกติ
2. เปิด https://mongsmartmong.github.io/boss-scout/ ใน Safari หรือ Chrome
3. กดปุ่มสีแดง **โหลดไฟล์เซฟ** แล้วเลือกไฟล์ที่ลงท้ายด้วย `.boss0102` ที่มีวันและเวลาล่าสุด
4. รอให้ตัวเลขเปอร์เซ็นต์ขึ้นถึง 100 แถบบนสุดจะแสดงชื่อเซฟ วันที่ในเกม และจำนวนนักเตะ

**ไฟล์เซฟอยู่ที่ไหน:** บน iPad และ iPhone เปิดแอป Files เข้า On My iPad (หรือ On My iPhone) แล้วเปิดโฟลเดอร์ Boss 01/02 และโฟลเดอร์ saves ไฟล์ `index.json` ไม่ใช่ไฟล์เซฟ

ทุกครั้งที่เล่นต่อแล้วเซฟใหม่ ต้องกดโหลดไฟล์เซฟอีกครั้งเพื่อดูข้อมูลล่าสุด

ในหน้าเว็บมีปุ่ม **คู่มือ** ที่อธิบายทุกส่วนแบบละเอียด

<a name="th-features"></a>

## ทำอะไรได้

| ความสามารถ | รายละเอียด |
| --- | --- |
| ค้นหานักเตะ | ชื่อ สโมสร ตำแหน่ง ฝั่ง อายุ มูลค่า ค่าเหนื่อย สัญญา สัญชาติ |
| ดูค่าที่เกมซ่อน | CA, PA, ค่าซ่อน 7 ค่า และบุคลิก 8 ค่า |
| คะแนนตำแหน่ง | จัดอันดับนักเตะด้วยคะแนน 7 ตำแหน่ง: GK, CB, FB, DM, MC, AMC, ST |
| กรองตามค่าพลัง | ตั้งค่าขั้นต่ำได้พร้อมกันสูงสุด 8 เงื่อนไข จากค่าพลัง 42 ค่าและบุคลิก 8 ค่า |
| ปุ่มลัด | ดาวรุ่ง (อายุไม่เกิน 21 และ PA 150 ขึ้นไป), สัญญาหมดใน 1 ปี, ซ่อนทีมของฉัน |
| หน้านักเตะ | ค่าพลังครบทุกตัว คะแนนทั้ง 7 ตำแหน่ง ค่าฉีกสัญญา และสถิติลีกย้อนหลัง |
| ค้นหาสตาฟ | ผู้จัดการทีม ผู้ช่วย โค้ช แมวมอง นักกายภาพ ผู้อำนวยการฟุตบอล และผู้บริหาร |
| รายการโปรด | กดรูปดาวเพื่อเก็บรายชื่อไว้ดูภายหลัง |
| ส่งออก CSV | ส่งออกผลการค้นหาได้สูงสุด 2,000 คนต่อครั้ง เปิดต่อใน Excel หรือ Google Sheets |

<a name="th-score"></a>

## คะแนนตำแหน่งคืออะไร

คะแนนตำแหน่งคือค่าเฉลี่ยของค่าพลังที่สำคัญสำหรับตำแหน่งนั้น เต็ม 20 เพราะค่าพลังแต่ละตัวมีค่า 1 ถึง 20 ทุกค่ามีน้ำหนักเท่ากัน คะแนนนี้ Boss Scout คำนวณขึ้นเอง ไม่ใช่ค่าจากเกม

| คะแนน | ค่าพลังที่นำมาเฉลี่ย |
| --- | --- |
| GK | การรับบอล, ปฏิกิริยา, การยืนตำแหน่ง, ดวลตัวต่อตัว, ความคล่องตัว, การกระโดด, การตัดสินใจ, การอ่านเกม, ความสม่ำเสมอ |
| CB | การเข้าสกัด, การประกบตัว, การยืนตำแหน่ง, การโหม่ง, การกระโดด, ความแข็งแกร่ง, ความเร็ว, การอ่านเกม, การตัดสินใจ, ความสม่ำเสมอ |
| FB | การเข้าสกัด, การประกบตัว, การยืนตำแหน่ง, ความเร็ว, อัตราเร่ง, ความอึด, การเปิดบอล, ความขยัน, การตัดสินใจ, ความสม่ำเสมอ |
| DM | การเข้าสกัด, การยืนตำแหน่ง, การประกบตัว, ความแข็งแกร่ง, ความอึด, ความขยัน, การจ่ายบอล, การตัดสินใจ, การอ่านเกม, การเล่นเป็นทีม, ความสม่ำเสมอ |
| MC | การจ่ายบอล, เทคนิค, ความคิดสร้างสรรค์, การตัดสินใจ, การเข้าสกัด, ความอึด, ความขยัน, การเล่นเป็นทีม, การหาช่อง, ความเร็ว, ความสม่ำเสมอ |
| AMC | การจ่ายบอล, เทคนิค, ความคิดสร้างสรรค์, การเลี้ยงบอล, การหาช่อง, การจบสกอร์, การยิงไกล, ลีลา, ความเร็ว, อัตราเร่ง, การตัดสินใจ, ความสม่ำเสมอ |
| ST | การจบสกอร์, การหาช่อง, ความเร็ว, อัตราเร่ง, การเลี้ยงบอล, เทคนิค, การโหม่ง, ความแข็งแกร่ง, การอ่านเกม, การตัดสินใจ, ความสม่ำเสมอ |

**วิธีใช้ให้ถูก:** ตั้งช่อง **ตำแหน่ง** และช่อง **คะแนนตำแหน่งที่ใช้จัดอันดับ** ให้เป็นตำแหน่งเดียวกัน เช่น หากองหน้าให้ตั้งเป็น ST ทั้งสองช่อง ถ้าตั้งไม่ตรงกัน คะแนนจะไม่มีความหมาย

| คะแนน | ระดับโดยประมาณ |
| --- | --- |
| 17 ขึ้นไป | ระดับโลก |
| 16 ถึง 17 | ตัวจริงของทีมลุ้นแชมป์ลีกใหญ่ |
| 15 ถึง 16 | ตัวหมุนเวียนของทีมใหญ่ หรือตัวหลักของทีมกลางตาราง |
| 13 ถึง 15 | ตัวสำรองของทีมใหญ่ หรือตัวจริงของทีมเล็ก |
| ต่ำกว่า 13 | ไม่ถนัดตำแหน่งนี้ หรือยังเป็นเยาวชน |

ระดับในตารางเป็นเกณฑ์คร่าว ๆ จากฐานข้อมูลปี 2026 ไม่ใช่เกณฑ์ของเกม คะแนนดูจากค่าพลังเท่านั้น ไม่ได้ดูฟอร์ม สภาพร่างกาย หรือแท็กติก จึงควรใช้คัดกรองรอบแรก แล้วเปิดดูค่าพลังรายตัวก่อนตัดสินใจ

<a name="th-attr"></a>

## อ่านค่าพลังอย่างไร

| ค่า | สีในหน้านักเตะ | ความหมาย |
| --- | --- | --- |
| 16 ถึง 20 | เขียว | จุดเด่น |
| 10 ถึง 15 | ดำ | ระดับปกติ |
| 1 ถึง 9 | เทา | จุดอ่อน |

- **CA** คือความสามารถรวม ณ วันที่ในเซฟ เต็ม 200
- **PA** คือเพดานสูงสุดที่ CA จะขึ้นไปถึงได้ เต็ม 200 นักเตะอายุน้อยที่ CA ต่ำกว่า PA มากคือดาวรุ่งที่ยังพัฒนาได้อีก
- ชื่อค่าพลังที่เป็นตัวหนาคือค่าที่ใช้คำนวณคะแนนตำแหน่งที่เลือกอยู่

<a name="th-hidden"></a>

## ค่าซ่อนและบุคลิก

**ค่าซ่อน** คือค่าที่เกมใช้คำนวณแต่ไม่แสดงในหน้านักเตะ

| ค่าซ่อน | ความหมาย | ค่าที่ดี |
| --- | --- | --- |
| ความสม่ำเสมอ | เล่นได้ตามค่าพลังของตัวเองบ่อยแค่ไหน | สูง |
| แมตช์ใหญ่ | ผลงานในนัดสำคัญ | สูง |
| บาดเจ็บง่าย | โอกาสบาดเจ็บ | **ต่ำ** |
| การเล่นสกปรก | แนวโน้มทำฟาวล์และโดนใบเหลืองใบแดง | **ต่ำ** |
| ความหลากหลาย | เล่นตำแหน่งที่ไม่ถนัดได้ดีแค่ไหน | สูง |
| เท้าซ้าย และ เท้าขวา | ความถนัดของแต่ละเท้า | สูงทั้งสองข้างคือใช้ได้สองเท้า |

**บุคลิก 8 ค่า:** การปรับตัว, ความทะเยอทะยาน, ความมุ่งมั่น, ความภักดี, การรับแรงกดดัน, ความเป็นมืออาชีพ, น้ำใจนักกีฬา, การคุมอารมณ์

- ซื้อดาวรุ่ง ให้ดูความเป็นมืออาชีพและความมุ่งมั่น
- ดึงตัวจากทีมอื่น ถ้าความภักดีของเขาสูงมาก อาจปฏิเสธแม้สโมสรยอมขาย
- ซื้อตัวหลัก ให้ดูการรับแรงกดดันคู่กับแมตช์ใหญ่

ผู้พัฒนาเกมไม่ได้เปิดเผยสูตรคำนวณ คำแนะนำในหัวข้อนี้มาจากแนวทางของเกมตระกูล CM 01/02 ผลจริงใน Boss 01/02 อาจต่างไปบ้าง

<a name="th-staff"></a>

## แท็บสตาฟ

กดปุ่ม **สตาฟ** ใต้แถบบนสุด เลือกตำแหน่งงาน แล้วตารางจะเรียงด้วยค่าหลักของงานนั้นให้เอง เลือกสถานะสัญญาเป็น "ว่างงาน" เพื่อหาคนที่เซ็นได้ทันที

| งาน | ค่าที่ควรดู |
| --- | --- |
| โค้ช | การโค้ชผู้เล่นสนาม, การโค้ชเทคนิค, การกระตุ้นผู้เล่น, ระเบียบวินัย |
| โค้ชผู้รักษาประตู | การโค้ชผู้รักษาประตู |
| แมวมอง | การประเมินความสามารถ, การประเมินศักยภาพ |
| นักกายภาพ | กายภาพบำบัด |
| ผู้จัดการทีมและผู้ช่วย | แท็กติก, การบริหารคน, การกระตุ้นผู้เล่น |

<a name="th-privacy"></a>

## ความเป็นส่วนตัว

- ไฟล์เซฟถูกอ่านในเบราว์เซอร์บนเครื่องของคุณเท่านั้น ไม่ถูกอัปโหลดหรือส่งไปที่ใด
- เครื่องมือนี้อ่านอย่างเดียว ไม่แก้ไขไฟล์เซฟ
- รายการโปรดเก็บอยู่ในเบราว์เซอร์ของคุณ ไม่ตามไปเครื่องอื่น
- ไม่มีการสมัครสมาชิก หน้าเว็บนับจำนวนผู้เข้าชมและการใช้งานพื้นฐาน (เลือกไฟล์เซฟ โหลดสำเร็จหรือไม่สำเร็จ เปิดคู่มือ เปลี่ยนภาษา) แบบไม่ระบุตัวตนด้วย [GoatCounter](https://www.goatcounter.com/) โดยไม่ใช้คุกกี้ เนื้อหาในไฟล์เซฟไม่ถูกนับหรือส่งออกไป

<a name="th-compat"></a>

## อุปกรณ์และรุ่นของเกมที่รองรับ

| รายการ | สถานะ |
| --- | --- |
| iPad (Safari) | ทดสอบแล้ว |
| คอมพิวเตอร์ (Chrome) | ทดสอบแล้ว |
| iPhone | มีหน้าจอแบบมือถือ ยังไม่ได้ทดสอบบนเครื่องจริง |
| Android (Chrome) | มีหน้าจอแบบมือถือ ยังไม่ได้ทดสอบบนเครื่องจริง ตำแหน่งไฟล์เซฟขึ้นกับเกม |
| เกมเวอร์ชัน 0.1.19 และ 0.1.20 | ทดสอบแล้ว |
| ฐานข้อมูลปี 2026 | ทดสอบแล้ว |
| ฐานข้อมูลอื่น เช่น 2001/02 | ยังไม่ได้ทดสอบ |

<a name="th-trouble"></a>

## แก้ปัญหาเบื้องต้น

| อาการ | วิธีแก้ |
| --- | --- |
| เห็นนักเตะแค่ 42 คน | ยังเป็นข้อมูลตัวอย่าง ให้กดโหลดไฟล์เซฟ |
| ขึ้นกรอบสีส้ม "อ่านไฟล์นี้ไม่ได้" | ตรวจว่าเลือกไฟล์ `.boss0102` ไม่ใช่ `index.json` แล้วลองใหม่ |
| กดโหลดไฟล์เซฟแล้วไม่มีอะไรเกิดขึ้น | ถ้าเปิดจากแอป Facebook หรือ LINE ให้เลือก "เปิดใน Safari" หรือ "เปิดในเบราว์เซอร์" |
| ผลการค้นหาเป็น 0 คน | เงื่อนไขเข้มเกินไป กดล้างตัวกรองแล้วเพิ่มทีละเงื่อนไข |
| ข้อมูลไม่ตรงกับในเกม | ข้อมูลเป็นภาพ ณ วันที่เซฟ ให้เซฟเกมใหม่แล้วโหลดอีกครั้ง |
| ชื่อสัญชาติเป็นตัวเลข | เกิดกับประเทศที่ยังไม่มีในตารางชื่อ แจ้งได้ที่แท็บ Issues |

<a name="th-limits"></a>

## ข้อจำกัดและข้อควรรู้

- **ไม่ใช่เครื่องมือทางการ** ไม่เกี่ยวข้องกับผู้พัฒนาเกม Boss 01/02 และแสดงค่าที่เกมตั้งใจซ่อนไว้ บางกลุ่มผู้เล่นถือว่าเป็นการโกง ควรดูกติกาของกลุ่มก่อนใช้กับการแข่งขันหรือเซฟที่เล่นร่วมกับคนอื่น
- ถ้าเกมอัปเดตแล้วเปลี่ยนรูปแบบไฟล์เซฟ เครื่องมืออาจโหลดไม่ได้จนกว่าจะมีรุ่นแก้ไข
- ค่าพลังของนักเตะเทียบกับหน้าจอในเกมแล้วตรงกัน 3,280 ค่าจากนักเตะ 80 คน
- ค่าของสตาฟ: ค่าหลัก 8 ค่าตรวจกับข้อมูลในเซฟแล้ว ส่วนอีก 13 ค่าและค่าจ้างยังไม่ได้เทียบกับหน้าจอในเกม
- มูลค่าในเครื่องมือคือราคาประเมินในเกม ราคาที่สโมสรยอมขายจริงอาจต่างจากนี้
- ใช้งานได้ฟรี และมีให้ตามสภาพที่เป็นอยู่ ไม่มีการรับประกัน

<a name="th-report"></a>

## แจ้งปัญหาหรือเสนอแนะ

เปิดหัวข้อใหม่ที่แท็บ **Issues** ของหน้านี้ พร้อมข้อมูลต่อไปนี้:

1. อุปกรณ์และเบราว์เซอร์ที่ใช้
2. เวอร์ชันของเกมและฐานข้อมูล
3. ภาพหน้าจอที่เห็นบรรทัด "รายละเอียดสำหรับแจ้งปัญหา" (ถ้าโหลดเซฟไม่ได้)

<a name="th-credit"></a>

## เครดิต

- ใช้ไลบรารี [fflate](https://github.com/101arrowz/fflate) (สัญญาอนุญาต MIT) สำหรับคลายไฟล์เซฟ
- Boss 01/02 เป็นผลงานของผู้พัฒนาเกม เครื่องมือนี้ไม่มีส่วนเกี่ยวข้องและไม่ได้รับการรับรองจากผู้พัฒนา

---

<a name="en"></a>

# English

The tool has a **ไทย / EN** button in the top bar that switches the whole interface and the built-in guide between Thai and English.

## Contents

- [What Boss Scout is](#en-what)
- [Quick start](#en-start)
- [Features](#en-features)
- [Position scores](#en-score)
- [Reading attributes](#en-attr)
- [Hidden attributes and personality](#en-hidden)
- [Staff tab](#en-staff)
- [Privacy](#en-privacy)
- [Supported devices and game versions](#en-compat)
- [Troubleshooting](#en-trouble)
- [Limitations and notes](#en-limits)
- [Reporting problems](#en-report)
- [Credits](#en-credit)

<a name="en-what"></a>

## What Boss Scout is

Boss Scout reads a Boss 01/02 save file and lists every player and staff member in the game with their real attributes, including values the game does not show: CA (current ability), PA (potential ability), consistency and personality.

Use it to find players who fit a position, young prospects, players whose contracts are running out, and good staff.

<a name="en-start"></a>

## Quick start

1. Save your game in Boss 01/02 as usual.
2. Open https://mongsmartmong.github.io/boss-scout/ in Safari or Chrome.
3. Tap **EN** in the top bar for English, then tap the red **Load save** button and choose the most recent file ending in `.boss0102`.
4. Wait for the percentage to reach 100. The top bar then shows the save name, the in-game date and the number of players.

**Where the save file is:** on iPad and iPhone, open the Files app, go to On My iPad (or On My iPhone), then the Boss 01/02 folder, then `saves`. The file `index.json` is not a save.

Load the save again each time you play on and save, to see current data.

<a name="en-features"></a>

## Features

| Feature | Details |
| --- | --- |
| Player search | Name, club, position, side, age, value, wage, contract, nationality |
| Hidden values | CA, PA, 7 hidden attributes and 8 personality values |
| Position scores | Rank players by a score for 7 positions: GK, CB, FB, DM, MC, AMC, ST |
| Attribute filters | Up to 8 minimum-value conditions at once, from 42 attributes and 8 personality values |
| Shortcuts | Prospects (age 21 or under and PA 150 or more), contract ending within a year, hide my club |
| Player card | All attributes, all 7 position scores, release clause and league history |
| Staff search | Managers, assistants, coaches, scouts, physios, directors of football and board members |
| Shortlist | Tap the star to keep a list for later |
| CSV export | Export up to 2,000 results at a time for Excel or Google Sheets |

<a name="en-score"></a>

## Position scores

A position score is the plain average of the attributes that matter for that position. It is out of 20 because each attribute runs from 1 to 20. All attributes carry equal weight. Boss Scout calculates this score itself. It is not a value from the game.

| Score | Attributes averaged |
| --- | --- |
| GK | Handling, Reflexes, Positioning, One on Ones, Agility, Jumping, Decisions, Anticipation, Consistency |
| CB | Tackling, Marking, Positioning, Heading, Jumping, Strength, Pace, Anticipation, Decisions, Consistency |
| FB | Tackling, Marking, Positioning, Pace, Acceleration, Stamina, Crossing, Work Rate, Decisions, Consistency |
| DM | Tackling, Positioning, Marking, Strength, Stamina, Work Rate, Passing, Decisions, Anticipation, Teamwork, Consistency |
| MC | Passing, Technique, Creativity, Decisions, Tackling, Stamina, Work Rate, Teamwork, Off the Ball, Pace, Consistency |
| AMC | Passing, Technique, Creativity, Dribbling, Off the Ball, Finishing, Long Shots, Flair, Pace, Acceleration, Decisions, Consistency |
| ST | Finishing, Off the Ball, Pace, Acceleration, Dribbling, Technique, Heading, Strength, Anticipation, Decisions, Consistency |

**Use it correctly:** set the **Position** filter and the **Score used for ranking** selector to the same position. To find strikers, set both to ST. If they differ, the score means nothing.

| Score | Rough level |
| --- | --- |
| 17 or more | World class |
| 16 to 17 | Starter for a title contender in a top league |
| 15 to 16 | Rotation player at a big club, or key player at a mid-table club |
| 13 to 15 | Backup at a big club, or starter at a small club |
| Below 13 | Not suited to this position, or still a youth player |

These levels are rough guides from the 2026 database, not thresholds from the game. The score looks only at attributes. It ignores form, fitness and tactics, so use it as a first filter and open the player card before deciding.

<a name="en-attr"></a>

## Reading attributes

| Value | Colour on the player card | Meaning |
| --- | --- | --- |
| 16 to 20 | Green | Strength |
| 10 to 15 | Black | Normal |
| 1 to 9 | Grey | Weakness |

- **CA** is overall ability on the save date, out of 200.
- **PA** is the highest CA the player can reach, out of 200. A young player whose CA is well below his PA still has room to develop.
- Attribute names in bold are the ones used for the position score currently selected.

<a name="en-hidden"></a>

## Hidden attributes and personality

**Hidden attributes** are values the game uses but does not show on the player screen.

| Hidden attribute | Meaning | Good value |
| --- | --- | --- |
| Consistency | How often the player performs to his attributes | High |
| Big Matches | Performance in important games | High |
| Injury Proneness | Chance of injury | **Low** |
| Dirtiness | Tendency to foul and collect cards | **Low** |
| Versatility | How well he plays out of position | High |
| Left Foot and Right Foot | Ability with each foot | High on both means two-footed |

**Eight personality values:** Adaptability, Ambition, Determination, Loyalty, Pressure, Professionalism, Sportsmanship, Temperament.

- Buying a prospect: check Professionalism and Determination.
- Signing from another club: a player with very high Loyalty may refuse even when his club accepts the bid.
- Buying a key player: check Pressure together with Big Matches.

The developer has not published the match formulas. This advice follows the conventions of CM 01/02-style games, and the real effect in Boss 01/02 may differ.

<a name="en-staff"></a>

## Staff tab

Tap **Staff** under the top bar and choose a job. The table sorts by the main attribute for that job. Set the contract status to Unemployed to find staff you can sign immediately.

| Job | Attributes to check |
| --- | --- |
| Coach | Coaching Outfield Players, Coaching Technique, Motivating, Discipline |
| Goalkeeping coach | Coaching Goalkeepers |
| Scout | Judging Ability, Judging Potential |
| Physio | Physiotherapy |
| Manager and assistant | Tactics, Man Management, Motivating |

<a name="en-privacy"></a>

## Privacy

- The save file is read in the browser on your own device. It is not uploaded or sent anywhere.
- The tool is read-only. It never changes the save file.
- The shortlist is stored in your browser and does not follow you to other devices.
- There is no sign-up. The page counts visits and basic usage (save chosen, loaded or failed, guide opened, language switched) anonymously with [GoatCounter](https://www.goatcounter.com/), with no cookies. Nothing from inside your save file is counted or sent.

<a name="en-compat"></a>

## Supported devices and game versions

| Item | Status |
| --- | --- |
| iPad (Safari) | Tested |
| Desktop (Chrome) | Tested |
| iPhone | Has a phone layout. Not yet tested on a real device |
| Android (Chrome) | Has a phone layout. Not yet tested on a real device. Where the save file lives depends on the game |
| Game versions 0.1.19 and 0.1.20 | Tested |
| 2026 database | Tested |
| Other databases such as 2001/02 | Not tested |

<a name="en-trouble"></a>

## Troubleshooting

| Problem | Fix |
| --- | --- |
| Only 42 players are shown | That is the sample data. Load your save file |
| Orange box saying the file cannot be read | Check that you chose a `.boss0102` file, not `index.json`, then try again |
| Nothing happens when you tap the load button | If you opened the link inside the Facebook or LINE app, choose "Open in Safari" or "Open in browser" |
| Search returns 0 results | The filters are too strict. Clear them and add one condition at a time |
| Data differs from the game | The data is a snapshot from the save date. Save the game again and reload |
| A nationality shows as a number | That country is missing from the name table. Report it in Issues |

<a name="en-limits"></a>

## Limitations and notes

- **Unofficial.** Boss Scout is not affiliated with the developer of Boss 01/02, and it shows values the game hides on purpose. Some player communities treat this as cheating. Check your group's rules before using it in competitions or shared saves.
- If a game update changes the save format, the tool may stop loading saves until it is updated.
- Player attributes were compared with the in-game screens: 3,280 values from 80 players matched.
- Staff attributes: the 8 main ones were checked against data inside the save. The other 13 and staff wages have not been compared with the in-game screens.
- Value is the game's own estimate. The price a club will accept may differ.
- Free to use and provided as is, with no warranty.

<a name="en-report"></a>

## Reporting problems

Open a new issue in the **Issues** tab of this repository and include:

1. Your device and browser
2. The game version and database
3. A screenshot showing the "Details for reporting" line, if a save would not load

<a name="en-credit"></a>

## Credits

- Uses [fflate](https://github.com/101arrowz/fflate) (MIT licence) to decompress save files.
- Boss 01/02 belongs to its developer. This tool is not affiliated with or endorsed by the developer.
