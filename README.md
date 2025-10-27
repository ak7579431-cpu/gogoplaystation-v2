# Gogo Gaming Center - مركز جوجو للألعاب

موقع مركز جوجو للألعاب في السويس - أفضل مركز ألعاب بلايستيشن 5 مع نظام حجز متكامل ونقاط ولاء.

## المميزات الرئيسية

- نظام حجز متكامل (غرف، مناسبات، إيجار معدات)
- نظام نقاط الولاء والإحالة
- لوحة تحكم للعملاء والإدارة
- نظام التقييمات
- OAuth (Google & Facebook)
- تصميم responsive كامل
- أمان متقدم مع rate limiting

## التقنيات المستخدمة

- Next.js 15 (App Router)
- React 19
- TypeScript
- Tailwind CSS v4
- Supabase (Database & Auth)
- shadcn/ui Components
- Framer Motion

## البدء

### المتطلبات

- Node.js 18+
- حساب Supabase

### التثبيت

1. استنساخ المشروع
2. تثبيت الحزم: `npm install`
3. إعداد متغيرات البيئة (انظر `.env.example`)
4. تشغيل سكريبتات قاعدة البيانات من مجلد `scripts/`
5. تشغيل المشروع: `npm run dev`

## إعداد قاعدة البيانات

قم بتشغيل السكريبتات بالترتيب:

1. `001_create_profiles.sql` - إنشاء الجداول الأساسية
2. `002_profile_trigger.sql` - إضافة triggers
3. `003_add_roles.sql` - إضافة نظام الصلاحيات
4. `004_admin_permissions.sql` - صلاحيات الإدارة
5. `005_loyalty_system.sql` - نظام الولاء
6. `006_add_referral_system.sql` - نظام الإحالة
7. `007_complete_migration.sql` - التحديث الشامل

## إعداد OAuth

في لوحة تحكم Supabase:

1. اذهب إلى Authentication > Providers
2. فعّل Google و Facebook
3. أضف Redirect URLs:
   - Development: `http://localhost:3000/auth/callback`
   - Production: `https://yourdomain.com/auth/callback`

## إعداد الإدارة

لإضافة مستخدم كـ admin:

\`\`\`sql
UPDATE profiles 
SET role = 'admin' 
WHERE id = 'user-id-here';
\`\`\`

أو أضف البريد الإلكتروني في `lib/admin-auth.ts`

## النشر على Vercel

1. ادفع الكود إلى GitHub
2. اربط المشروع بـ Vercel
3. أضف متغيرات البيئة
4. انشر!

## الأمان

- Row Level Security (RLS) مفعّل على جميع الجداول
- Rate limiting على API routes
- Input validation و sanitization
- CSRF protection
- Security headers

## الدعم

للمساعدة أو الإبلاغ عن مشاكل، تواصل معنا عبر:
- WhatsApp: 01557248742
- Email: admin@gogo-gaming.com

## الترخيص

جميع الحقوق محفوظة © 2025 مركز جوجو للألعاب
