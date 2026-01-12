# نظام إدارة معهد دارين للتعليم والتدريب

نظام إدارة شامل لمعاهد التعليم والتدريب، مبني بـ React + TypeScript + Vite

## 🚀 البدء السريع

### المتطلبات
- Node.js 18+
- npm أو yarn

### التثبيت المحلي
```bash
# تثبيت الاعتماديات
npm install

# تشغيل Backend (Terminal 1)
npm run server

# تشغيل Frontend (Terminal 2)
npm run dev
```

الآن افتح: `http://localhost:5173`

**بيانات الدخول الافتراضية:**
- Admin: `admin` / `admin123`
- معلم: `teacher1` / `teacher123`

---

## 📁 هيكل المشروع

```
src/
├── features/          # Feature-based modules
│   ├── dashboard/     # لوحة التحكم
│   ├── finance/       # المالية والفواتير
│   ├── students/      # إدارة الطلاب
│   ├── teachers/      # إدارة المعلمين
│   ├── parents/       # أولياء الأمور
│   ├── attendance/    # الحضور والغياب
│   ├── reports/       # التقارير
│   └── settings/      # الإعدادات
├── shared/            # مكونات مشتركة
├── lib/              # مكتبات وأدوات
└── pages/            # الصفحات الرئيسية
```

---

## 🎨 المميزات

### ✅ إدارة شاملة
- 👥 إدارة الطلاب والمعلمين وأولياء الأمور
- 📅 جدولة الحصص والمواعيد
- 💰 نظام الفواتير والمدفوعات
- 📊 تقارير مفصلة وإحصائيات

### ✅ واجهة احترافية
- 🎨 تصميم عصري باللغة العربية
- 🌙 وضع ليلي كامل
- 📱 متجاوب مع جميع الشاشات
- ⚡ أداء عالي وسرعة فائقة

### ✅ أمان متقدم
- 🔐 نظام صلاحيات متعدد المستويات
- 🔒 حماية البيانات الحساسة
- 👤 إدارة المستخدمين والأدوار

---

## 🛠️ البناء للإنتاج

```bash
# بناء التطبيق
npm run build

# الملفات الجاهزة في مجلد: dist/
```

---

## 🌐 النشر

راجع ملف [DEPLOYMENT.md](./DEPLOYMENT.md) للتعليمات الكاملة.

**ملخص سريع:**
1. Frontend: Vercel أو Netlify
2. Backend: Railway أو Render
3. قاعدة البيانات: PostgreSQL (Railway)

---

## 📦 التقنيات المستخدمة

- **Frontend:** React 19 + TypeScript + Vite
- **Styling:** Tailwind CSS
- **Charts:** Recharts
- **Icons:** Lucide React
- **Backend:** Node.js + Express + JSON Server
- **Database:** SQLite/JSON (قابل للتحويل لـ PostgreSQL)

---

## 📝 السكريبتات المتاحة

```bash
npm run dev        # تشغيل Frontend
npm run server     # تشغيل Backend
npm start          # تشغيل Frontend + Backend معاً
npm run build      # بناء للإنتاج
npm run preview    # معاينة البناء
```

---

## 🤝 المساهمة

نرحب بالمساهمات! يرجى:
1. Fork المشروع
2. إنشاء Branch جديد
3. Commit التعديلات
4. Push إلى Branch
5. فتح Pull Request

---

## 📄 الترخيص

هذا المشروع مفتوح المصدر ومتاح للاستخدام الحر.

---

## 🆘 الدعم

للمشاكل أو الأسئلة، افتح Issue في GitHub.

---

**صُنع بـ ❤️ لمعهد دارين للتعليم والتدريب**
