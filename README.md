# LO-CARB Website

เว็บไซต์ LO-CARB — Green that grows.

ทั้งเว็บอยู่ในไฟล์เดียว `index.html` (รูป ฟอนต์ และวิดีโอฝังอยู่ในไฟล์แล้ว) ไม่ต้อง build

## วิธีเปิดใช้งานด้วย GitHub Pages
1. อัปโหลด `index.html`, `.nojekyll` และ `README.md` ไว้ที่ root ของ repository
2. ไปที่ **Settings → Pages**
3. ที่ **Source** เลือก **Deploy from a branch** → branch `main` → โฟลเดอร์ `/ (root)` → **Save**
4. รอประมาณ 1–2 นาที เว็บจะออนไลน์ที่ `https://<username>.github.io/<repository>/`

## หมายเหตุ
- ไฟล์ `index.html` มีขนาดประมาณ 15 MB ซึ่งอัปโหลดผ่านหน้าเว็บ GitHub ได้ (จำกัด 25 MB ต่อไฟล์)
- หน้าต่าง ๆ ใช้ลิงก์แบบ `#` เช่น `#contact-us`, `#articles`, `#portfolio`
- `.nojekyll` ทำให้ GitHub Pages แสดงไฟล์ตามที่อัปโหลดโดยไม่ประมวลผลเพิ่ม
