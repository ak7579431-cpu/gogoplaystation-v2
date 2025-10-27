# دليل النشر - Deployment Guide

## قبل النشر

### 1. تشغيل سكريبتات قاعدة البيانات

قم بتشغيل جميع السكريبتات في مجلد `scripts/` بالترتيب على قاعدة بيانات Supabase الخاصة بك.

### 2. إعداد OAuth

في Supabase Dashboard:
- اذهب إلى Authentication > URL Configuration
- أضف Production URL في Site URL
- أضف Redirect URLs:
  - `https://yourdomain.com/auth/callback`
  - `https://yourdomain.com/admin/callback`

### 3. متغيرات البيئة المطلوبة

\`\`\`env
# Supabase
NEXT_PUBLIC_SUPABASE_URL=your-project-url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
SUPABASE_SERVICE_ROLE_KEY=your-service-role-key

# Admin
ADMIN_EMAIL=your-admin-email@example.com

# Optional: Email Service (Resend/SendGrid)
RESEND_API_KEY=your-resend-key
\`\`\`

### 4. إنشاء أول مستخدم admin

بعد التسجيل، قم بتشغيل:

\`\`\`sql
UPDATE profiles 
SET role = 'admin' 
WHERE id = 'your-user-id';
\`\`\`

## النشر على Vercel

### الخطوات

1. ادفع الكود إلى GitHub
2. اذهب إلى [vercel.com](https://vercel.com)
3. انقر "New Project"
4. اختر المستودع
5. أضف متغيرات البيئة
6. انقر "Deploy"

### بعد النشر

1. تحقق من عمل OAuth
2. اختبر نظام الحجز
3. تحقق من نقاط الولاء
4. اختبر لوحة التحكم الإدارية

## المراقبة

### Vercel Analytics

مفعّل تلقائياً في المشروع.

### Error Tracking (اختياري)

لإضافة Sentry:

\`\`\`bash
npm install @sentry/nextjs
npx @sentry/wizard@latest -i nextjs
\`\`\`

## النسخ الاحتياطي

### قاعدة البيانات

في Supabase Dashboard:
- اذهب إلى Database > Backups
- فعّل Automatic Backups
- قم بعمل Manual Backup قبل التحديثات الكبيرة

## الأداء

### تحسينات تلقائية

- Image optimization مع Next.js Image
- Code splitting تلقائي
- Compression مفعّل
- Security headers مضافة

### مراقبة الأداء

استخدم Vercel Speed Insights (مفعّل بالفعل) لمراقبة:
- Page load times
- Core Web Vitals
- User experience metrics

## الأمان

### Checklist

- [ ] RLS مفعّل على جميع الجداول
- [ ] OAuth redirect URLs صحيحة
- [ ] Environment variables آمنة
- [ ] Rate limiting مفعّل
- [ ] Security headers مضافة
- [ ] Admin emails محددة

## استكشاف الأخطاء

### OAuth لا يعمل

1. تحقق من Redirect URLs في Supabase
2. تحقق من Site URL
3. امسح الكاش والكوكيز

### قاعدة البيانات

1. تحقق من تشغيل جميع السكريبتات
2. تحقق من RLS policies
3. راجع Supabase logs

### الأداء البطيء

1. تحقق من Vercel Analytics
2. راجع Database indexes
3. تحقق من Image optimization

## الدعم

للمساعدة:
- Vercel Support: vercel.com/help
- Supabase Support: supabase.com/support
