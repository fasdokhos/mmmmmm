# دليل رفع المشروع (Deployment Guide)

للحصول على رابط حقيقي (Public Link) وتشيغل المشروع على الإنترنت، أفضل خيار مجاني يدعم Socket.io (المحادثة) هو **Render**.

## الخطوة 1: رفع المشروع على GitHub
1. تأكد من تثبيت Git (إذا لم يكن مثبتاً).
2. شغل ملف `git_setup.bat` الذي قمت بإنشائه لك.
3. سيطلب منك إدخال رابط المستودع الجديد (Repo URL) إذا لم تكن قد أدخلته.
   - اذهب إلى [GitHub New Repository](https://github.com/new).
   - أنشئ مستودعاً جديداً (Public).
   - انسخ الرابط وضعه في السكربت عند الحاجة أو عدل `git_setup.bat`.

## الخطوة 2: الرفع على Render (موصى به)
هذه الطريقة أفضل لأنها تدعم المحادثة الفورية (Socket.io).

1. اذهب إلى [Render.com](https://render.com) وسجل حساباً.
2. اضغط على **New +** واختر **Web Service**.
3. اربط حساب GitHub واختر المستودع الذي رفعته (StudyPro).
4. في إعدادات الخدمة (Configure):
   - **Name**: اسم المشروع (مثلاً `studypro-app`).
   - **Region**: Frankfurt أو أي منطقة قريبة.
   - **Branch**: `main`.
   - **Root Directory**: اتركها فارغة (أو ضع `backend` إذا واجهت مشاكل).
   - **Environment**: `Node`.
   - **Build Command**: `cd frontend && npm install && npm run build && cd ../backend && npm install`.
     - *شرح*: هذا الأمر يقوم بتنصيب وبناء الواجهة ثم تنصيب الخلفية.
   - **Start Command**: `cd backend && node server_final.js`.
5. اختر الخطة **Free**.
6. اضغط **Create Web Service**.

## ملاحظات مهمة جداً (Warning)
### 1. قاعدة البيانات (Database)
المشروع يستخدم `SQLite` وهي قاعدة بيانات ملفات. في الاستضافات المجانية (مثل Render/Vercel):
- **البيانات ستختفي** عند إعادة تشغيل السيرفر أو عمل Deploy جديد.
- لحل هذه المشكلة في المستقبل، يجب استخدام قاعدة بيانات سحابية مثل **PostgreSQL** (Render يوفر واحدة مجانية) أو **MongoDB Atlas**.

### 2. الملفات المرفوعة (Uploads)
الصور والملفات التي يرفعها الطلاب يتم حفظها في مجلد `uploads/`.
- نفس المشكلة: **ستختفي الملفات** عند إعادة التشغيل.
- الحل المستقبلي: استخدام خدمة تخزين مثل **Cloudinary** أو **AWS S3**.

## الخطوة 3: رابط التطبيق
بعد اكتمال الرفع (Deploy Success)، سيظهر لك رابط في أعلى صفحة Render (مثلاً: `https://studypro.onrender.com`).
هذا هو الرابط الذي يمكنك إرساله للجميع.
