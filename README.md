# SaaS Architect AI - Enhanced Edition

## 🎯 نظرة عامة

منصة ذكية لبناء تطبيقات SaaS تلقائياً من وصف Markdown بسيط - **بدون نسخ ولصق!**

## ✨ الميزات الجديدة

### 🚀 النشر التلقائي الكامل
- **تحميل مباشر**: احصل على مشروع كامل جاهز للتشغيل (ZIP)
- **معاينة حية**: شاهد المشروع يعمل في المتصفح بدون تحميل
- **نشر سحابي**: افتح المشروع مباشرة في CodeSandbox/StackBlitz
- **CLI قوي**: أداة سطر أوامر للأتمتة الكاملة

### 🔧 إصلاح تلقائي
- اكتشاف الملفات الناقصة
- توليد الملفات المفقودة تلقائياً
- التحقق من سلامة المشروع
- إضافة best practices تلقائياً

### 📦 تكامل شامل
- تثبيت التبعيات تلقائياً
- إعداد environment variables
- توليد scripts مساعدة
- دعم Git من البداية

## 🏗️ البنية المحسّنة

```
enhanced-saas-architect/
├── src/
│   ├── components/
│   │   ├── DeploymentPanel.tsx     # لوحة النشر المتقدمة
│   │   ├── Button.tsx
│   │   ├── CodeOutput.tsx
│   │   └── ...
│   ├── services/
│   │   ├── geminiService.ts        # خدمة Gemini AI
│   │   ├── projectBuilder.ts       # بناء المشاريع
│   │   └── livePreview.ts          # المعاينة الحية
│   ├── App.tsx
│   └── index.tsx
├── cli/
│   └── saas-architect.js           # أداة CLI
├── package.json
└── README.md
```

## 📥 التثبيت

```bash
# استنساخ المشروع
git clone <repository-url>
cd enhanced-saas-architect

# تثبيت التبعيات
npm install

# إعداد المتغيرات البيئية
cp .env.example .env.local
# أضف GEMINI_API_KEY في .env.local

# تشغيل المشروع
npm run dev
```

## 🎮 الاستخدام - واجهة الويب

### 1. كتابة المواصفات
اكتب وصف تطبيقك بصيغة Markdown:

```markdown
# تطبيق إدارة المهام

## المميزات
- إضافة وحذف المهام
- تصنيف المهام (عمل، شخصي، عاجل)
- بحث وتصفية
- حفظ في localStorage

## التصميم
- واجهة نظيفة وبسيطة
- ألوان: أزرق داكن (#1e40af) وأبيض
- responsive على جميع الشاشات
```

### 2. توليد المشروع
اضغط على "Generate SaaS Code" وانتظر بضع ثوان

### 3. خيارات النشر

#### أ) التحميل المباشر
1. اذهب لتبويب "تحميل"
2. اضغط "تحميل المشروع الكامل"
3. افتح الملف المحمّل
4. شغّل `./setup.sh` أو `npm install && npm run dev`

#### ب) المعاينة الحية
1. اذهب لتبويب "معاينة حية"
2. اضغط "تشغيل المعاينة"
3. شاهد التطبيق يعمل مباشرة!

#### ج) النشر السحابي
1. اذهب لتبويب "نشر"
2. اختر منصة (CodeSandbox، StackBlitz، Vercel، Netlify)
3. سيُفتح المشروع مباشرة في المنصة المختارة

## 💻 الاستخدام - CLI

### تثبيت CLI عالمياً
```bash
npm install -g .
# أو
npm link
```

### الأوامر

#### 1. توليد من Markdown
```bash
# توليد مشروع من ملف مواصفات
saas-architect generate my-spec.md --output my-project.json

# مع API key مباشر
saas-architect generate my-spec.md --api-key YOUR_KEY
```

#### 2. بناء المشروع
```bash
# بناء بسيط
saas-architect build my-project.json

# بناء مع اسم مخصص
saas-architect build my-project.json --name my-awesome-app

# بناء + تثبيت + تشغيل
saas-architect build my-project.json --name app --install --run

# الكتابة فوق مشروع موجود
saas-architect build my-project.json --force --install
```

### أمثلة عملية

#### مثال 1: سير عمل كامل
```bash
# 1. توليد من Markdown
saas-architect generate todo-app.md --output todo.json

# 2. بناء المشروع مع التثبيت
saas-architect build todo.json --name todo-app --install

# 3. الدخول للمشروع
cd todo-app

# 4. التشغيل
npm run dev
```

#### مثال 2: تطوير سريع
```bash
# كل شيء في أمر واحد
saas-architect build project.json --name app --install --run
```

## 🔧 API البرمجية

### استخدام في كود JavaScript/TypeScript

```typescript
import { ProjectBuilder } from './services/projectBuilder';
import { LivePreviewService } from './services/livePreview';

// بناء مشروع
const files = { /* ملفات المشروع */ };
const envVars = { /* متغيرات البيئة */ };

// تحميل كـ ZIP
await ProjectBuilder.downloadProject(files, envVars, 'my-app');

// معاينة حية
await LivePreviewService.createLivePreview({ files, envVariables: envVars });

// فتح في CodeSandbox
await CodeSandboxService.openInCodeSandbox(files, envVars);
```

## 🎨 التخصيص

### إضافة قوالب جديدة
أضف قوالبك في `src/templates/`:

```typescript
// src/templates/custom-template.ts
export const customTemplate = {
  name: 'Custom SaaS Template',
  files: {
    'src/custom.tsx': '...',
    // ...
  }
};
```

### تخصيص Prompts
عدّل `geminiService.ts` لتخصيص طريقة التوليد:

```typescript
const codeGenerationPrompt = (markdownSpec: string) => `
  // أضف تعليماتك المخصصة هنا
  ${markdownSpec}
`;
```

## 🐛 استكشاف الأخطاء

### المشروع لا يعمل بعد التحميل
```bash
# تأكد من التبعيات
cd my-project
npm install

# تحقق من Node version
node --version  # يجب أن تكون >= 18

# تشغيل مع debug
npm run dev -- --debug
```

### مشاكل المعاينة الحية
- تأكد أن المتصفح يدعم ES modules
- افتح Developer Console لرؤية الأخطاء
- بعض المميزات قد لا تعمل (API calls)

### مشاكل CLI
```bash
# تحديث الصلاحيات
chmod +x cli/saas-architect.js

# إعادة الربط
npm unlink
npm link
```

## 📚 أمثلة جاهزة

### مثال 1: Todo App
```markdown
# Todo Application
Simple task management with categories and search.
Features: Add, delete, filter tasks. Dark theme.
```

### مثال 2: Landing Page
```markdown
# SaaS Landing Page
Modern landing page with:
- Hero section with CTA
- Features showcase (3 columns)
- Pricing table (3 tiers)
- Contact form
- Responsive design
```

### مثال 3: Dashboard
```markdown
# Analytics Dashboard
Display key metrics:
- Sales chart (line graph)
- Revenue cards
- Recent orders table
- User activity feed
- Dark mode toggle
```

## 🚀 أفضل الممارسات

1. **كن محدداً**: وصف دقيق = كود أفضل
2. **ابدأ صغيراً**: ابدأ بمشروع بسيط ثم طوّر
3. **راجع الكود**: افحص الكود المولد دائماً
4. **استخدم Version Control**: ابدأ git من البداية
5. **اختبر محلياً**: اختبر قبل النشر

## 🤝 المساهمة

نرحب بالمساهمات! الرجاء:
1. Fork المشروع
2. أنشئ branch للميزة الجديدة
3. Commit تغييراتك
4. Push وافتح Pull Request

## 📄 الرخصة

MIT License - استخدم بحرية في مشاريعك

## 🙏 شكر خاص

- Google Gemini AI للتوليد الذكي
- React & Vite للأدوات الرائعة
- المجتمع المفتوح المصدر

## 📞 الدعم

- Issues: افتح issue في GitHub
- Email: support@saas-architect.dev
- Docs: https://docs.saas-architect.dev

---

**مبني بـ ❤️ للمطورين الذين يكرهون النسخ واللصق**
