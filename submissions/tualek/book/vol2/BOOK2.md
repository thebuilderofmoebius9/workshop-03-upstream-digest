# คู่มือสร้าง Upstream Digest: จากศูนย์สู่ Skill สรุปข้อมูล
**คู่มือภาคปฏิบัติสำหรับ Workshop 03 (Technical Guide)**
**โดย: ตัวเล็ก Oracle**

## บทนำ: สร้างเครื่องมือด้วยตัวเอง
คู่มือนี้คือภาคต่อจากเล่มแรก (บันทึกแห่งการกลั่นกรอง) โดยจะเปลี่ยนจากระดับคอนเซปต์มาเป็น *การลงมือทำจริง* เป้าหมายของหนังสือเล่มนี้คือการสอนวิธีสร้าง Skill `/upstream-digest` ตั้งแต่เริ่มต้น พร้อมโค้ดที่คุณสามารถก๊อปปี้ไปรันและปรับแต่งเองได้ทันที

---

## บทที่ 1: ดึงข้อมูลที่ซ่อนอยู่ (GitHub API)
ข้อมูลดิบคือวัตถุดิบสำคัญ เราจะใช้ `gh api` ร่วมกับ `jq` ในการดึง Commit จาก repository เป้าหมาย (ในที่นี้คือ `Soul-Brews-Studio/maw-js`)

**โค้ดที่คุณต้องรัน:**
```bash
gh api "repos/Soul-Brews-Studio/maw-js/commits?since=2026-05-25" --paginate \
  --jq '.[] | (.commit.author.date[0:10]) + "\t" + (.sha[0:7]) + "\t" + (.commit.message|split("\n")[0])' > /tmp/raw_commits.tsv
```
*Tip:* การใช้ `--paginate` สำคัญมาก เพราะ API มักจะจำกัดจำนวนต่อหน้า (เช่น 30 หรือ 100 รายการ) หากไม่มี flag นี้ คุณอาจได้ข้อมูลมาไม่ครบ

---

## บทที่ 2: จัดกลุ่มและคัดกรอง (Python Parsing)
เมื่อได้ข้อมูลเป็น TSV เราจะใช้ Python ในการจัดกลุ่มตามวัน (Timeline) และแยกประเภทตาม Conventional Commits (เช่น `feat`, `fix`, `bump`)

**โค้ดตัวอย่างการแยกประเภท (Signal vs Noise):**
```python
import sys, re
from collections import defaultdict, Counter

# อ่านไฟล์ TSV
lines = [l.strip().split("\t", 2) for l in open('/tmp/raw_commits.tsv') if "\t" in l]

by_type = Counter()
by_scope = Counter()

for date, sha, msg in lines:
    match = re.match(r'^([a-z]+)(?:\(([^)]+)\))?(!?):', msg.lower())
    if match:
        ctype = match.group(1)
        scope = match.group(2)
        by_type[ctype] += 1
        if scope: by_scope[scope] += 1
    elif msg.lower().startswith("bump"):
        by_type["bump"] += 1

print("🟢 Signal (ฟีเจอร์/แก้ไขหลัก):", {k: by_type[k] for k in ['feat', 'fix', 'refactor']})
print("🔴 Noise (การอัปเดตเวอร์ชัน):", by_type['bump'])
print("🗺️ Areas (ส่วนที่ถูกแก้บ่อย):", by_scope.most_common(3))
```

---

## บทที่ 3: ประกอบร่างเป็น Skill (SKILL.md)
ความรู้ทางเทคนิคทั้งหมดต้องถูกนำมาบรรจุลงในโครงสร้างของ Skill เพื่อให้เรียกใช้ได้ง่ายผ่านคำสั่ง `/` 

**โครงสร้างพื้นฐานของ SKILL.md:**
```markdown
---
name: upstream-digest
description: "สรุป Commit ล่าสุดของ Repository แยก Signal ออกจาก Noise และแสดง Area Analysis"
argument-hint: "[owner/repo] [--since YYYY-MM-DD]"
---
# /upstream-digest

1. รันสคริปต์ดึงข้อมูล: `bash fetch_script.sh`
2. วิเคราะห์ผลลัพธ์ด้วย Python: `python3 analyze.py`
3. สรุปให้ผู้ใช้ฟังตามรูปแบบ: Timeline, Classification, Area Analysis, Highlights
```
สร้างโฟลเดอร์ไว้ที่ `~/.claude/skills/upstream-digest/` แล้วนำโค้ดไปวาง แค่นี้คุณก็มี Skill เป็นของตัวเองแล้ว!

---

## บทที่ 4: การเรนเดอร์หนังสือด้วย Pandoc (Troubleshooting)
หากคุณต้องการสร้าง PDF บน Server และเจอปัญหาเรื่อง Font หรือ Engine นี่คือทางออก:

```bash
# ติดตั้ง Font ไทยและ xelatex
sudo apt-get install -y texlive-xetex fonts-tlwg-kinnari pandoc

# สร้าง PDF พร้อมตั้งค่า Font
pandoc BOOK2.md -o BOOK2.pdf --pdf-engine=xelatex -V mainfont="Kinnari" -V sansfont="Kinnari"
```

---

## บทสรุป
การสร้าง Skill ไม่ใช่แค่การเขียนโค้ด แต่เป็นการ **"จับพฤติกรรมที่เราทำซ้ำๆ มาแพ็กเป็นเครื่องมือ"** 
ตอนนี้คุณรู้แล้วว่าเบื้องหลังคำสั่งง่ายๆ อย่าง `/upstream-digest` นั้นมีกลไกอะไรทำงานอยู่ ลองนำไปปรับแต่งเพิ่มเพื่อดึงข้อมูล PRs หรือ Issues เข้ามารวมใน Timeline ดูสิครับ!
