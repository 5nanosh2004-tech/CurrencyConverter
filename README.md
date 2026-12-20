# CurrencyConverter

تطبيق سطح مكتب بلغة **C# (Windows Forms)** لتحويل العملات، عرض أسعار الصرف التاريخية، إدارة التحويلات المفضلة، وتحليل الاتجاهات السعرية.

**إعداد:** نور عيسى

## المعمارية والملفات الرئيسية
- `CurrencyConverter.sln`: ملف الحل الرئيسي.
- `CurrencyConverter/Services/CurrencyService.cs`: منطق التحويل، التحقق من المدخلات، إدارة المفضلة، وحساب السلاسل الزمنية.
- `CurrencyConverter/Services/BaseCalculator.cs`: الصنف الأساسي لحساب التحويل.
- `CurrencyConverter/Services/IRateRepository.cs`: واجهة تحميل ملفات الأسعار.
- `CurrencyConverter/Forms/`: واجهات التطبيق (`LoginForm`، `MainForm`، `FavoritesForm`، `AnalysisForm`).
- `CurrencyConverter/Data/`: ملفات JSON اليومية لأسعار الصرف (`Build Action: Content`، `Copy to Output Directory: Copy always`).

## تراكيب البيانات المستخدمة
- `SortedList<DateTime, ExchangeRate>`: أرشفة أسعار الصرف مرتبة زمنياً.
- `Dictionary<string, string>` و`Dictionary<string, decimal>`: ربط رموز العملات بالأسماء العربية والوصول السريع للأسعار.
- `List<Tuple<string, string>>`: حفظ أزواج العملات المفضلة مع منع التكرار ومقارنة غير حساسة لحالة الأحرف.

## أبرز الاختبارات المنفذة
- تسجيل الدخول مع إخفاء كلمة المرور (`UseSystemPasswordChar = true`).
- التحقق من قسمة الصفر والمفاتيح المفقودة في `CurrencyService`.
- إضافة زوج إلى المفضلة من شاشة التحويل، منع التكرار، استخدام الزوج، وحذف المحدد.
- بناء المشروع (Rebuild Solution) بدون أخطاء والتحقق من نسخ ملفات Data إلى مجلد الإخراج.