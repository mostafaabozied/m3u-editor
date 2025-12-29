# 💻 IPTV Turbo Master - Source Code

هذا هو المستودع الخاص بالكود المصدري لمشروع محرر قوائم IPTV.

## 🏗️ التقنيات المستخدمة (Tech Stack)
- **Vue 3 (Composition API)**
- **Tailwind CSS** (التصميم)
- **Vue Virtual Scroller** (للتعامل مع 290k عنصر)
- **IndexedDB** (للحفظ التلقائي للبيانات الضخمة)
- **Hls.js** (لمشغل القنوات المباشرة)
- **IPTV Playlist Parser** (لتحليل ملفات M3U)

## 🚀 أوامر التشغيل (Development)
```bash
# تثبيت المكتبات
npm install

# تشغيل المشروع في وضع التطوير
npm run dev

# عمل البناء النهائي (Build)
npm run build