# 🌊 المسبحة الإلكترونية الديناميكية — Digital Prayer Beads

مسبحة إلكترونية عصرية وديناميكية تعمل بالكامل داخل المتصفح (ودعم لسطح المكتب عبر Python)، مبنية بـ **HTML5** و **CSS3** و **JavaScript** خالص، مع أمواج متحركة، تأثيرات قطرات مائية، وضع تلقائي للعدّ، 5 ثيمات ألوان، أصوات تفاعلية، وحفظ تلقائي للبيانات.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![Python](https://img.shields.io/badge/Python-3.8%2B-blue?style=flat&logo=python&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-green)

---

## ✨ المزايا

### 🌊 الواجهة والرسوميات
- ✅ **أمواج مائية متحركة** — 3 طبقات تتحرك بسلاسة في الخلفية (Canvas)
- ✅ **تأثير قطرات الماء (Ripples)** — عند النقر على أي مكان
- ✅ **دائرة عدّاد متوهجة** — تتوهج وتنبض عند كل تسبيحة
- ✅ **شريط تقدم (Progress Bar)** — يعرض نسبة إكمال الهدف
- ✅ **تصميم Glassmorphism** — واجهة زجاجية شفافة عصرية
- ✅ **5 ثيمات ألوان**: مائي، ناري، زمردي، ذهبي، بنفسجي
- ✅ **احتفالية** — `🎉 أكملت الهدف! 🎉` عند الوصول للهدف
- ✅ **تصميم متجاوب** — يعمل على الجوال والكمبيوتر

### 🎯 الوظائف الديناميكية
- ✅ **عدّاد بضغط مستمر** — نقرة واحدة أو استمرار بالضغط (110ms)
- ✅ **الوضع التلقائي (Auto Mode)** — زر ⚡ يسبّح تلقائياً كل 0.7 ثانية
- ✅ **حفظ تلقائي** — في `localStorage` (`prayerDataV2`)
- ✅ **إجمالي تراكمي** — يجمع كل الدورات المكتملة
- ✅ **عداد الدورات** — عدد مرات إكمال الهدف
- ✅ **تغيير الهدف** — افتراضياً 33، قابل للتغيير لأي رقم (99، 100، ...)
- ✅ **تصفير العداد** — زر 🔄 مع حفظ الإجمالي
- ✅ **دعم اللمس (Touch)** — يعمل على الجوال (touchstart/touchend)
- ✅ **دعم الماوس** — (mousedown/mouseup)
- ✅ **أصوات تفاعلية** — Web Audio API (Sine wave)
- ✅ **اختصارات لوحة المفاتيح**:
  - `Space` — زيادة العداد
  - `A` — تبديل الوضع التلقائي
  - `R` — تصفير العداد

### 🐍 نسخة سطح المكتب (Python / Tkinter)
- ✅ **أمواج متحركة** — 3 طبقات في الخلفية
- ✅ **تأثير قطرات الماء** — عند النقر
- ✅ **زر تسبيح بضغط مستمر** — (100ms)
- ✅ **قوائم كاملة**: File / View / Tools / Help
- ✅ **حفظ JSON** — في `prayer_data.json`
- ✅ **3 ثيمات** عشوائية
- ✅ **نوافذ حوار** — تغيير الهدف، الإحصائيات، حول، تعليمات

---## 👨‍💻 المطور

**humzahali182-spec**

- 📧 البريد الإلكتروني: [humzahali182@gmail.com](mailto:humzahali182@gmail.com)
- 🐙 GitHub: [@humzahali182-spec](https://github.com/humzahali182-spec)

## 🚀 التشغيل

### 🌐 نسخة الويب (الأسهل)
```bash
# 1. احفظ الكود في ملف
notepad index.html

# 2. الصق الكود الكامل (HTML + CSS + JS)

# 3. احفظ (Ctrl+S) وافتح في المتصفح
start index.html
