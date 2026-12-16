# MT5-HUMAN-NEXT — Engineering Constitution 2026

**وضعیت:** نسخه 0.6.1؛ شامل مدیریت خودکار ابزارهای ترسیمی و اندیکاتورهای بومی MT5 بر پایه مشاهده بصری، و نقشه مرحله‌ای توسعه قابلیت معامله خودکار فقط پس از تکمیل و ارزیابی مستقل پروژه؛ هیچ معامله‌ای در نسخه فعلی اجرا نمی‌شود. ممیزی و اثبات runtime همچنان الزامی است  
**نسخه سند:** 0.6.1  
**تاریخ:** 2026-12-16  
**مخزن:** `Mohammad8917/MT5-HUMAN-NEXT`  
**شاخه:** `docs/python-policy-reconciliation-20261216`  
**دامنه:** تعریف محصول، مرزبندی ایمنی، معماری مبتنی بر قابلیت‌های واقعی مبدأ، کیفیت کد، سازگاری Python، آزمون، امنیت، قابلیت اطمینان و حاکمیت تغییرات.

> این سند قرارداد مهندسی پیشنهادی برای ساخت MT5-HUMAN-NEXT است؛ گزارش ادعایی از پیاده‌سازی کامل نیست. درخت زیر «ساختار هدف» است، نه ادعای وجود این فایل‌ها. یافته‌های مربوط به مخزن مبدأ فقط در حد فایل‌هایی معتبرند که در ممیزی اولیه مشاهده شده‌اند. هیچ قابلیت یا تستی با این سند تأییدشده تلقی نمی‌شود.

---

## 1. اصول غیرقابل مذاکره

1. **Correctness over green CI:** سبزشدن CI فقط وقتی معتبر است که تست‌ها رفتار واقعی و قراردادهای ایمنی را بررسی کنند. حذف، غیرفعال‌کردن، تضعیف، skip یا xfail کردن تست برای سبزشدن ممنوع است؛ استثنا فقط با مستندات، مالک، تاریخ انقضا و تأیید صریح است.
2. **Fail closed:** هر وضعیت نامعلوم در هویت پنجره، مجوز تعامل، تشخیص وضعیت، اعتبار شواهد یا خطای وابستگی باید به عدم انجام عمل منجر شود.
3. **No silent failure:** خطا نباید بدون ثبت ساختاریافته، طبقه‌بندی و سیاست روشن ناپدید شود.
4. **No unverified claims:** ادعای سازگاری، پوشش، امنیت، کارایی یا تکمیل فقط با خروجی قابل تکرار و ثبت‌شده پذیرفته است.
5. **مرزبندی فاز فعلی و آینده:** در نسخه فعلی هیچ تصمیم‌گیری یا اجرای سفارش معاملاتی خودکار مجاز نیست و `automated_order_execution = false` باقی می‌ماند. قابلیت معامله خودکار فقط می‌تواند پس از تکمیل، ارزیابی و پذیرش رسمی کل پروژه، در فاز مستقل و با سند ایمنی، threat model، مجوزها و آزمون‌های جداگانه بررسی شود؛ این بند مجوز پیاده‌سازی یا فعال‌سازی آن در فاز فعلی نیست. تأیید انسانی برای تمام تغییرات حساس فاز فعلی الزامی است.
6. **Small, reviewable changes:** هر تغییر یک هدف روشن، دامنه محدود، تست مرتبط و شواهد مستقل دارد.
7. **No debt transfer:** مورد قرمز حل‌نشده نباید با برچسب «بعداً» به مرحله بعد منتقل شود، مگر اینکه صریحاً به‌عنوان ریسک پذیرفته‌شده توسط مالک ثبت شود؛ موارد ایمنی قابل پذیرش نیستند.

## 2. محدوده و ممنوعیت‌های MT5

این فاز از پروژه، سامانه مشاهده، تحلیل توصیفی و مدیریت بصری ابزارهای رابط کاربری MetaTrader 5 است؛ موتور اجرای معامله نیست. معماری باید امکان بررسی یک فاز مستقل معامله خودکار در آینده را بدون فعال‌کردن یا واردکردن قابلیت سفارش‌گذاری به فاز فعلی حفظ کند.

### مجاز
- مشاهده پنجره و نمودار از طریق تصویر صفحه و اطلاعات پنجره.
- فوکوس پنجره، حرکت ماوس و صفحه‌کلید برای ناوبری بصری.
- تغییر نماد و تایم‌فریم، زوم و پیمایش نمودار، در صورت مجاز بودن و قابل‌راستی‌آزمایی بودن وضعیت.
- انتخاب، افزودن، پیکربندی، پایش، اصلاح و حذف اندیکاتورهای بومی MT5 و اشیای ترسیمی؛ هر عمل رابط کاربری باید در policy مجاز باشد و پس از اجرا با capture تازه راستی‌آزمایی شود.
- رسم یا اصلاح اشیای بصری فقط در محدوده‌ای که در طراحی و مجوزهای انسانی تصویب شده است.

### ممنوع
- MT5 Python API، اتصال مستقیم به داده‌های معاملاتی از API، و MQL5 bridge.
- ارسال یا اجرای سفارش و هر نوع اقدام معاملاتی: buy، sell، close، modify، new order، one-click یا معادل آن.
- توصیه خرید/فروش یا تصمیم‌گیری معاملاتی به‌جای انسان.
- تبدیل تشخیص OCR یا تصویر به مجوز ضمنی برای اقدام حساس.

**ثابت‌های ایمنی نسخه فعلی:** `automated_order_execution = false` و `human_confirmation_required = true`. این مقادیر باید در لایه سیاست و تست‌های مستقل enforce شوند؛ صرف وجود مقدار در تنظیمات کافی نیست. قابلیت‌های آینده نباید بتوانند از طریق feature flag، config، UI یا adapter این ممنوعیت نسخه فعلی را دور بزنند.

## 3. ساختار درختی اولیه (پیشنهاد 0.1.0؛ دیگر مبنای انتقال نیست)

**این درخت منسوخ‌شده و صرفاً سابقه پیشنهاد اولیه است.** بخش‌های 16 و 22 تا 35 سند، معماری انتقال‌پذیر، درخت هدف، نگاشت فایل‌به‌فایل، کاتالوگ ابزارهای MT5 و قواعد انتخاب خودکار بصری را تعریف می‌کنند؛ بخش 22 مرجع درخت هدف و بخش‌های 31 تا 35 مرجع رفتار ابزارها هستند. تا تکمیل inventory و import graph، ساخت packageهای جدید بر اساس این درخت ممنوع است.

### پیشنهاد اولیه (برای سابقه)

درخت پیشنهادی برای شروع پروژه؛ نام‌ها قابل بازبینی‌اند، اما مرزهای وابستگی الزام‌آورند:

```text
MT5-HUMAN-NEXT/
├── pyproject.toml
├── uv.lock
├── README.md
├── LICENSE
├── .gitignore
├── .python-version
├── .pre-commit-config.yaml
├── .github/
│   ├── workflows/
│   │   ├── ci.yml
│   │   ├── security.yml
│   │   └── release.yml
│   ├── dependabot.yml
│   └── CODEOWNERS
├── docs/
│   ├── ENGINEERING_CONSTITUTION_2026.md
│   ├── ARCHITECTURE.md
│   ├── THREAT_MODEL.md
│   ├── SAFETY_MODEL.md
│   ├── ADR/
│   └── audits/
├── src/
│   └── mt5_human/
│       ├── __init__.py
│       ├── bootstrap/          # composition root و راه‌اندازی
│       ├── domain/             # مدل‌ها و قواعد مستقل از زیرساخت
│       ├── application/        # use caseها و orchestration
│       ├── contracts/          # Protocolها، DTOها و مرزهای تایپ‌شده
│       ├── ports/              # درگاه‌های ورودی/خروجی
│       ├── adapters/
│       │   ├── desktop/        # پنجره، تصویر صفحه، ورودی انسانی
│       │   ├── vision/         # OCR، پردازش تصویر و تشخیص
│       │   ├── persistence/    # ذخیره‌سازی و تراکنش‌ها
│       │   └── system/         # ساعت، فایل‌سیستم و فرایندها
│       ├── safety/             # مجوز، سیاست و منع اقدامات معاملاتی
│       ├── observability/      # logging، metrics و tracing
│       └── config/             # پیکربندی اعتبارسنجی‌شده
├── tests/
│   ├── unit/
│   ├── property/
│   ├── contract/
│   ├── integration/
│   ├── end_to_end/
│   ├── safety/
│   ├── security/
│   └── fixtures/
├── scripts/                    # ابزارهای توسعه؛ نه منطق محصول
└── .secrets.baseline           # فقط در صورت استفاده از ابزار متناظر
```

### قواعد وابستگی معماری
- `domain` فقط به کتابخانه استاندارد و اجزای domain وابسته است؛ واردکردن desktop، OCR، SQLite، شبکه یا UI در آن ممنوع است.
- `application` می‌تواند domain و قراردادها/portها را مصرف کند؛ نباید مستقیماً به پیاده‌سازی adapter وابسته شود.
- `ports` و `contracts` مرزهای صریح و تایپ‌شده‌اند؛ adapterها آن‌ها را پیاده‌سازی می‌کنند.
- `adapters` محل وابستگی به سیستم‌عامل، پنجره، OCR، پایگاه‌داده و کتابخانه‌های بیرونی است.
- `bootstrap` تنها محل اتصال پیاده‌سازی‌ها به portها و ساخت گراف وابستگی است.
- `safety` باید مستقل، deny-first و قابل‌آزمون باشد؛ هیچ adapter حق دورزدن آن را ندارد.
- وابستگی دوری ممنوع است. تست معماری باید importهای ممنوع و جهت وابستگی را کنترل کند.
- این ساختار مجوز ساخت abstraction بی‌مصرف نیست؛ هر interface باید مصرف‌کننده واقعی، دلیل تغییرپذیری یا نیاز تستی مستند داشته باشد.

## 4. نسخه Python و سازگاری

### خط پایه
- خط پایه پشتیبانی پیشنهادی: **Python 3.12 تا 3.14**؛ metadata پیشنهادی `requires-python = ">=3.12,<3.15"` است. این بازه تا زمان تصویب نهایی و عبور از ماتریس کامل، ادعای پشتیبانی اجرایی محسوب نمی‌شود.
- Python 3.11 فقط در دامنه ارزیابی سازگاری قرار دارد و نسخه پشتیبانی‌شده یا هدف انتشار اعلام نمی‌شود.
- ماتریس اجباری CI برای خط پشتیبانی پیشنهادی: Python 3.12، 3.13 و 3.14؛ در شاخه 3.14، نسخه 3.14.5 و آخرین patch پایدار زمان ارزیابی جداگانه آزموده شوند.
- Python 3.15 مسیر آزمایشی جداگانه است و تا تصمیم رسمی و عبور مستقل از ماتریس کامل نباید در metadata پشتیبانی اعلام شود.
- هر تغییر `requires-python`، نسخه‌های CI یا dependency باید با شواهد نصب، build و اجرای تست در هر سیستم‌عامل پشتیبانی‌شده همراه باشد.

### قاعده زبان
- کد مشترک باید با کمترین نسخه اعلام‌شده سازگار باشد؛ استفاده از syntax یا API مختص 3.14/3.15 در مسیر 3.12 ممنوع است، مگر با guard و تست اختصاصی.
- قابلیت‌های جدید زبان (از جمله t-strings یا ویژگی‌های 3.15) به‌خاطر تازگی وارد کد نشوند؛ فقط با نیاز روشن، ارزیابی امنیت/سازگاری و ADR.
- از `from __future__ import annotations` فقط با دلیل سازگاری/معنایی استفاده شود؛ رفتار annotationها بین نسخه‌ها باید در نظر گرفته شود.
- وابستگی‌ها باید نسخه و دامنه سازگاری روشن داشته باشند؛ نصب موفق روی یک نسخه Python اثبات سازگاری کل ماتریس نیست.

## 5. استاندارد کدنویسی و تایپ

- Ruff برای lint و format با نسخه قفل‌شده و پیکربندی صریح؛ انتخاب ruleها باید در سند کیفیت ثبت شود. اجرای `ruff check` و `ruff format --check` الزامی است.
- یک type checker اصلی در CI با حالت strict برای کد محصول؛ پیشنهاد اولیه mypy strict. Pyright/ty/Zuban می‌توانند به‌عنوان بررسی ثانویه افزوده شوند، نه اینکه اختلاف‌ها با ignore پنهان شوند.
- `Any` در مرزهای محصول ممنوع است مگر در مرز خارجیِ محدود، با تبدیل فوری به نوع معتبر و توضیح. `cast`، `type: ignore` و suppression باید حداقلی، دارای کد خطا و دلیل باشند.
- برای dependency injection و callbackها از `Protocol` یا نوع تابع دقیق استفاده شود؛ fakeها باید قرارداد واقعی را پیاده کنند.
- داده‌های ورودی خارجی در مرز adapter اعتبارسنجی و به مدل دامنه تبدیل شوند؛ مدل دامنه نباید حامل دیکشنری آزاد و بدون schema باشد.
- از dataclassهای frozen به‌تنهایی به‌عنوان تضمین immutability یاد نشود؛ اعضای تو‌در‌تو نیز باید immutable یا defensive-copied باشند.
- timestampهای دامنه باید timezone-aware باشند؛ ذخیره‌سازی canonical در UTC و تبدیل timezone فقط در لایه نمایش انجام شود.
- exceptionها باید مشخص و قابل‌طبقه‌بندی باشند؛ `except Exception` فقط در مرزهای کنترل‌شده، همراه با logging و سیاست fail-closed مجاز است.
- global mutable state، تغییر تنظیمات ماژول‌های ثالث در زمان اجرا و singletonهای پنهان ممنوع‌اند؛ state باید از طریق وابستگی صریح تزریق شود.

## 6. تست و اثبات کیفیت

هر قابلیت باید متناسب با ریسک، مجموعه تست لایه‌ای داشته باشد:

| لایه | هدف اجباری |
|---|---|
| Unit | قواعد domain، مرزها، خطاها و حالت‌های مرزی |
| Property-based | invariantها و ورودی‌های گسترده با Hypothesis |
| Contract | انطباق adapter/fake با Protocolها و schemaها |
| Integration | تعامل واقعی اجزای ذخیره‌سازی، OCR و سیستم‌عامل در محیط کنترل‌شده |
| End-to-end | مسیرهای کلیدی از مشاهده تا گزارش، بدون اجرای معامله |
| Safety | تمام اقدام‌های ممنوع، ورودی ناشناخته و وضعیت نامعلوم |
| Security | ورودی مخرب، مسیر فایل، command/process، serialization و افشای داده |

الزامات:
- تست‌های منفی باید ثابت کنند اقدام ممنوع واقعاً غیرممکن است؛ تست صرفاً بررسی مقدار config کافی نیست.
- برای هر باگ اصلاح‌شده، تست بازتولیدکننده قبل/بعد لازم است.
- تست flaky باید ریشه‌یابی شود؛ retry پنهان یا افزایش بی‌دلیل timeout درمان محسوب نمی‌شود.
- پوشش خط و branch گزارش شود؛ عدد coverage به‌تنهایی معیار کیفیت نیست. برای کد safety-critical، پوشش branch و مسیرهای خطا باید بازبینی شود.
- mutation testing برای بخش‌های safety، authorization و validation به‌تدریج اجباری شود؛ mutant زنده در این بخش‌ها مانع پذیرش است.
- هیچ تستی فقط برای رسیدن به درصد پوشش نوشته نشود؛ هر assertion باید رفتار یا invariant مشخصی را اثبات کند.

## 7. امنیت و حریم خصوصی

- Threat Model باید دارایی‌ها، مرز اعتماد، مهاجم، مسیر حمله، کنترل و residual risk را ثبت کند.
- اجرای process با آرگومان‌های ساختاریافته و بدون shell؛ ورودی کاربر نباید به command string الحاق شود.
- مسیرها باید resolve و containment آن‌ها بررسی شود؛ symlink، race condition و دسترسی خارج از دایرکتوری مجاز آزموده شوند.
- داده OCR و تصویر، ورودی غیرقابل‌اعتماد است؛ نباید به‌عنوان دستور یا مجوز تلقی شود.
- اسرار، credential، نام حساب و اطلاعات شخصی نباید در log، screenshot artifact یا گزارش CI افشا شوند.
- SQLite باید از query پارامتری، تراکنش روشن، محدودیت timeout و سیاست backup/recovery استفاده کند.
- dependencyها باید lock شوند؛ به‌روزرسانی با بازبینی تغییرات، تست ماتریس و ثبت منشأ انجام شود.
- GitHub Actions باید حداقل permission لازم، actionهای pin‌شده به commit SHA، و عدم افشای secrets در pull requestهای غیرقابل‌اعتماد را رعایت کند.
- اسکن dependency، secret و کد باید در CI اجرا شود؛ یافته‌ها باید triage شوند، نه اینکه بی‌صدا suppress شوند.

## 8. هم‌زمانی، منابع و کارایی

- هیچ تضمین thread-safety از روی رفتار ظاهری built-inها فرض نشود؛ مالکیت داده، lock و lifecycle باید روشن باشد.
- free-threaded Python مسیر آزمایشی جداگانه است؛ فقط پس از اعتبارسنجی تمام extensionها و dependencyهای native می‌تواند به ماتریس پشتیبانی اضافه شود.
- تغییر global config کتابخانه‌هایی مانند OCR engine در مسیر هم‌زمانی ممنوع است؛ پیکربندی باید instance-scoped یا process-isolated باشد.
- هر capture، process، thread، connection و subscription باید مالک و lifecycle مشخص داشته باشد و در shutdown آزاد شود.
- بافرهای تصویر باید سقف حافظه، سیاست حذف، backpressure و معیار تشخیص فریم تکراری داشته باشند.
- بهینه‌سازی باید با benchmark قابل‌تکرار و داده نماینده انجام شود؛ حدس یا benchmark مصنوعی معیار پذیرش نیست.

## 9. CI، بسته‌بندی و انتشار

حداقل pipeline:
1. نصب قابل‌بازتولید از lockfile.
2. Ruff lint و format check.
3. type checking strict.
4. unit/property/contract tests.
5. integration و safety/security tests در runner مناسب.
6. ماتریس سیستم‌عامل و Python اعلام‌شده.
7. coverage و گزارش branch.
8. dependency/secret/security scanning.
9. build wheel و sdist و نصب و smoke test بسته‌های ساخته‌شده.

قواعد:
- شکست هر gate اجباری یعنی وضعیت قرمز؛ workflow نباید با `continue-on-error` یا شرطی‌کردن ناموجه دور زده شود.
- تست‌های وابسته به MT5 واقعی باید جداگانه برچسب محیطی داشته باشند؛ نبود MT5 نباید به‌عنوان موفقیت تست end-to-end گزارش شود.
- artifactهای CI باید نسخه، commit SHA، نسخه Python و خلاصه تست را ثبت کنند.
- release فقط از commit بازبینی‌شده و pipeline سبز انجام می‌شود؛ provenance و امضای artifact در برنامه بلوغ زنجیره تأمین قرار گیرد.

## 10. قرارداد شواهد و ممیزی

هر ادعای پذیرش باید شامل این موارد باشد:
- شناسه الزام؛
- فایل/ماژول و commit SHA؛
- روش بررسی یا دستور دقیق؛
- خروجی واقعی و تاریخ اجرا؛
- نتیجه Pass/Fail/Not Proven؛
- محدودیت محیطی و مسئول رفع مورد.

تعریف وضعیت:
- **PASS:** الزام با تست/شواهد معتبر اثبات شده است.
- **FAIL:** نقض الزام مشاهده شده است.
- **NOT PROVEN:** شواهد کافی وجود ندارد؛ این وضعیت سبز محسوب نمی‌شود.
- **ACCEPTED RISK:** فقط با مالک، دلیل، اثر، کنترل جبرانی و تاریخ انقضا؛ برای کنترل‌های ایمنی ممنوع.

## 11. یافته‌های اولیه از نمونه‌برداری مخزن مبدأ

این موارد یافته‌های اولیه از فایل‌های نمونه‌برداری‌شده‌اند، نه ممیزی جامع کل مخزن:

| موضوع | مشاهده اولیه | اقدام لازم برای پذیرش |
|---|---|---|
| نسخه Python | `requires-python` در نمونه بررسی‌شده از 3.13 شروع می‌شد و CI نمونه فقط 3.13 را اجرا می‌کرد | تصمیم نسخه هدف و ماتریس واقعی 3.12/3.13/3.14 |
| تایپ | در چند مرز `Any` دیده شد | تعیین schema/Protocol و کاهش Any با تست type |
| تراکنش | repositoryهای pipeline در نمونه مسیرهای ذخیره‌سازی جداگانه داشتند | اثبات atomicity یا طراحی Unit of Work |
| immutability | یک مدل frozen حاوی dict mutable بود | deep immutability و تست mutation |
| زمان | timestamp پیش‌فرض naive در نمونه مشاهده شد | timezone-aware UTC و تست DST |
| OCR | تنظیم مسیر executable به متغیر global کتابخانه انجام می‌شد | حذف تداخل instanceها و تست concurrency |
| event handling | در نمونه EventBus خطای subscriber ثبت و جذب می‌شد | سیاست صریح dispatch و گزارش خطای قابل مشاهده |
| آزمون | تست‌های واحد/یکپارچه و safety مشاهده شد | ممیزی کامل تست‌ها، branch، property و mutation |
| CI | Windows/Ubuntu و actionهای pin‌شده مشاهده شد | گسترش ماتریس نسخه‌ها و ارزیابی کل workflow |

**مهم:** این جدول نباید به‌عنوان فهرست کامل بدهی فنی یا اثبات کیفیت همه فایل‌ها تلقی شود. قبل از انتقال هر قابلیت به NEXT، ممیزی کامل فایل و تست همان قابلیت لازم است.

## 12. معیار پذیرش هر قابلیت و هر PR

PR فقط زمانی قابل پذیرش است که همه موارد زیر برقرار باشد:
- scope و فایل‌های مجاز از قبل مشخص باشند.
- هیچ قابلیت موجودی حذف یا تضعیف نشده باشد.
- تست بازتولیدکننده و تست‌های منفی مرتبط اضافه/به‌روزرسانی شده باشند.
- lint، format، type check، تست‌های مربوط و ماتریس لازم سبز باشند.
- هیچ suppression، skip، xfail یا شرط CI برای پنهان‌کردن شکست افزوده نشده باشد.
- مستندات و threat/safety model در صورت اثرگذاری به‌روزرسانی شده باشند.
- diff از نظر امنیت، concurrency، منابع و backward compatibility بازبینی شده باشد.
- شواهد و commit SHA در گزارش PR ثبت شده باشند.
- PR به‌صورت پیش‌فرض Draft و بدون merge باقی بماند تا تأیید صریح مالک صادر شود.

## 13. تصمیم‌های باز قبل از تثبیت نسخه 1.0

1. تأیید درخت هدف و نام‌گذاری packageها.
2. تأیید حداقل Python 3.12 و سیاست پشتیبانی 3.15.
3. تعیین سیستم‌عامل‌های پشتیبانی‌شده (Windows-only برای runtime یا پشتیبانی توسعه روی Linux نیز).
4. تعیین دیتابیس و سیاست تراکنش/backup.
5. تعیین مدل دقیق مجوز انسانی برای عملیات بصری و جلوگیری از هر مسیر سفارش.
6. تعیین آستانه‌های coverage/branch و دامنه mutation testing بر اساس ریسک.
7. تعیین سیاست نگهداری screenshot و حذف داده حساس.

تا بسته‌شدن این تصمیم‌ها، این سند با نسخه فعلی 0.6.1 همچنان پیش‌نویس مهندسی است و نباید استاندارد نهایی تصویب‌شده معرفی شود.

---

## 14. مراجع رسمی

- [Python documentation by version](https://www.python.org/doc/versions/) — نسخه‌های پایدار و patchها.
- [Python 3.15.3 release](https://www.python.org/downloads/release/python-3153/) — وضعیت نسخه پایدار جدید در تاریخ سند.
- [Python typing specification](https://typing.python.org/en/latest/spec/) — قراردادهای سیستم type.
- [Python Packaging User Guide](https://packaging.python.org/) — بسته‌بندی و metadata.
- [Ruff configuration](https://docs.astral.sh/ruff/configuration/) — پیکربندی lint/format.
- [Hypothesis](https://hypothesis.readthedocs.io/) — property-based testing.
- [Coverage.py](https://coverage.readthedocs.io/) — line/branch coverage.
- [OpenSSF Secure Coding Guide](https://best.openssf.org/Secure-Coding-Guide-for-Python/) — قواعد کدنویسی امن Python.
- [SLSA](https://slsa.dev/) — سطح بلوغ provenance زنجیره تأمین.

## 15. تاریخچه سند

- 0.1.0 — ایجاد پیش‌نویس اولیه، شامل اصول، درخت هدف، قواعد کیفیت و یافته‌های اولیه نمونه‌برداری.


---

## 16. معماری بازنگری‌شده بر مبنای مخزن واقعی

### 16.1 اصل تصمیم معماری

ساختار واقعی مخزن مبدأ در commit ممیزی‌شده `907ca71f9e5cb9f0e6e0c404340952b17351e2b5` زیر است:

```text
src/mt5_human/
├── charts/
├── contracts/
├── core/
├── desktop/
├── intelligence/reasoning/
├── interaction/permissions/
├── interface/
├── manual_trading/
├── storage/
└── vision/
```

این ساختار واقعاً وجود دارد؛ درخت `domain/application/adapters` در نسخه 0.1.0 وجود نداشت و از روی ممیزی کامل import graph استخراج نشده بود. بنابراین هیچ انتقال یک‌به‌یک یا کپی کورکورانه‌ای مجاز نیست.

**تصمیم فعلی:** در شروع NEXT، نام‌ها و مرزهای packageهای موجود حفظ می‌شوند تا قابلیت‌ها و importها قابل ردیابی بمانند. هر جابه‌جایی به لایه‌های domain/application/adapters فقط پس از اثبات وابستگی‌ها، تعیین مالکیت مسئولیت و داشتن تست برابری رفتار در یک ADR جداگانه مجاز است. این تصمیم مانع refactor آینده نیست؛ جلوی بازآرایی حدسی را می‌گیرد.

### 16.2 نگاشت اولیه مبدأ به NEXT

| مبدأ واقعی | مسئولیت قابل مشاهده از نام/فایل‌های بررسی‌شده | مقصد اولیه در NEXT | تصمیم انتقال |
|---|---|---|---|
| `charts/` | خواندن/تفسیر نمودار و داده بصری نمودار | `charts/` | حفظ؛ الگوریتم‌ها و قراردادهای تشخیص باید جداگانه ممیزی شوند |
| `contracts/` | مدل‌های evidence و observations | `contracts/` | حفظ مفاهیم؛ schema، immutability و نسخه‌بندی قراردادها بازبینی شود |
| `core/` | application، configuration، event bus، lifecycle، pipeline و state manager | `core/` در گام اول | حفظ مسیرها؛ سپس تفکیک use-case و orchestration فقط با import graph و ADR |
| `desktop/` | کشف/هویت پنجره، focus، capture، launcher و desktop state | `desktop/` | حفظ؛ مرز سیستم‌عامل و lifecycle منابع صریح شود |
| `intelligence/reasoning/` | گزارش تحلیل/استدلال | `intelligence/reasoning/` | حفظ نام؛ فقط تحلیل توصیفی و annotationهای کاربر، نه توصیه معامله |
| `interaction/permissions/` | فهرست مجازها و guard تعامل | `interaction/permissions/` | حفظ و تقویت؛ تنها دروازه مجوز قبل از هر ورودی UI |
| `interface/` | dashboard، panel تحلیل و terminal panel | `interface/` | حفظ؛ UI هرگز مرجع اختیار یا مجوز عمل نیست |
| `manual_trading/` | سیاست مرتبط با معامله دستی | `manual_trading/` | حفظ فقط برای سیاست/مرزبندی انسانی؛ هر مسیر ارسال سفارش ممنوع و باید با تست معماری مسدود شود |
| `storage/` | database و repositoryهای evidence/observation/report | `storage/` | حفظ؛ atomicity، migration، backup و recovery باید اثبات شوند |
| `vision/` | coordinate mapping، preprocessing و OCR | `vision/` | حفظ؛ confidence، مختصات، DPI و کیفیت تصویر با قراردادهای روشن |

این جدول نگاشت اولیه package-level است، نه مجوز انتقال فایل. پیش از هر انتقال باید برای هر فایل: SHA مبدأ، مسئولیت، importهای داخلی/خارجی، مصرف‌کنندگان، تست‌های متناظر، منابع و رفتار خطا ثبت شود. فایل بدون ردیابی تست یا مصرف‌کننده نباید حذف شود.

### 16.3 مرزهای منطقی محصول (بدون تحمیل نام package)

قابلیت‌ها باید در این مرزهای مفهومی تفکیک شوند؛ این‌ها الزام رفتاری‌اند و الزاماً به معنی ساخت پوشه جدید نیستند:

1. **Runtime و اتصال به دسکتاپ:** تشخیص process و پنجره MT5، تأیید هویت executable/window، focus، capture و shutdown امن.
2. **Perception:** کیفیت‌سنجی screenshot، OCR، استخراج نماد/تایم‌فریم/وضعیت پنجره و ناحیه نمودار، confidence و ابهام.
3. **Chart understanding:** تبدیل مختصات تصویر به مختصات نمودار فقط با کالیبراسیون معتبر؛ تشخیص اشیای بصری و وضعیت viewport.
4. **State and evidence:** ثبت observation، screenshot evidence، hash، timestamp UTC، provenance و ارتباط هر گزارش با شواهد مبنا.
5. **Reasoning and annotation:** تحلیل توصیفی وضعیت قابل مشاهده و ایجاد/اصلاح نشانه‌گذاری‌های بصری بر اساس دستور و معیارهای از پیش تعیین‌شده کاربر؛ نه توصیه خرید/فروش.
6. **Interaction planning:** تبدیل درخواست مجاز به گام‌های UI محدود، قابل بازبینی و قابل توقف.
7. **Safety authorization:** allowlist محدود، deny-by-default، کنترل هویت پنجره، کنترل focus، اعتبار شواهد و human confirmation.
8. **UI execution and verification:** فقط ماوس/کیبورد/رابط گرافیکی؛ بعد از هر عمل، مشاهده مجدد و اثبات اثر یا اعلام عدم قطعیت.
9. **Monitoring and lifecycle:** پایش تغییر فریم، تشخیص فریم تکراری، backpressure، توقف امن و آزادسازی منابع.
10. **Presentation:** نمایش وضعیت، شواهد، خطا و درخواست تأیید؛ UI نمی‌تواند guard را دور بزند.

### 16.4 چرخه الزامی مشاهده تا تعامل

```text
Capture
  -> Validate window/process identity
  -> Assess image quality
  -> Perceive chart/UI state
  -> Attach confidence + evidence
  -> Decide whether state is sufficiently known
  -> Build an allowlisted UI-only plan
  -> Human authorization where required
  -> Execute one bounded UI action
  -> Capture again and verify expected postcondition
  -> Persist evidence and outcome
```

اگر هویت پنجره، focus، نماد، تایم‌فریم، مختصات، confidence یا نتیجه عمل نامعلوم باشد، زنجیره باید متوقف شود؛ حدس‌زدن مختصات یا ادامه دادن با state قدیمی ممنوع است. عمل‌های چندمرحله‌ای باید بعد از هر گام وضعیت را دوباره بررسی کنند.

### 16.5 محدوده ابزارهای نمودار

هدف قابلیت بصری می‌تواند شامل انتخاب ابزار رسم، رسم خطوط/ناحیه‌ها/اشکال، تغییر ویژگی‌ها، جابه‌جایی، حذف و اصلاح اشیای نامعتبر باشد. اما فهرست دقیق ابزارها، میانبرها، پارامترها و روش تشخیص موفقیت باید از رفتار واقعی MT5 و تست UI استخراج شود؛ هیچ ابزار یا کلید میانبری از پیش مفروض نیست.

رنگ/سبک رسم بر اساس تایم‌فریم فقط یک قاعده پیکربندی‌شده و قابل ممیزی است؛ باید مالکیت شیء، تایم‌فریم مبنا و شرایط حذف/بازرسم روشن باشد. تغییر نماد یا تایم‌فریم باید باعث اعتبارسنجی مجدد اشیاء و مختصات شود.

سطوحی مانند entry/exit/stop/target صرفاً می‌توانند annotationهای بصری مبتنی بر دستور و معیارهای صریح کاربر باشند؛ سامانه نباید آن‌ها را به توصیه معاملاتی، سیگنال یا مجوز ارسال سفارش تبدیل کند.

### 16.6 مرز مطلق تعامل

Allowlist باید دقیق و محدود باشد؛ نمونه‌های مجاز شامل focus، switch_symbol، switch_timeframe، zoom_in، zoom_out، scroll و ابزارهای بصری مصوب است. هر فرمان باید به عملیات مشخص UI نگاشت شود، نه به API معاملاتی.

موارد ممنوع شامل buy، sell، close، modify order، new order، one-click trading و هر مسیر معادل است. این ممنوعیت باید در چند لایه مستقل enforce شود: مدل فرمان، interaction guard، adapter ورودی، تست‌های منفی، تست معماری و بررسی UI. یک denylist متنی یا یک Boolean در config کافی نیست.

---

## 17. تعریف محصول و معیارهای قابلیت

### 17.1 مأموریت

ساخت یک دستیار بصری MT5 که محیط واقعی ترمینال را مانند اپراتور انسانی مشاهده کند، وضعیت نمودار را با شواهد و confidence استخراج کند، ابزارهای بصری MT5 را از طریق UI به‌کار گیرد، نتیجه هر عمل را دوباره مشاهده و تأیید کند و در تمام مراحل اختیار نهایی را نزد انسان نگه دارد.

### 17.2 قابلیت‌های اصلی مورد انتظار

| شناسه | قابلیت | معیار اثبات |
|---|---|---|
| CAP-01 | تشخیص ترمینال و پنجره صحیح | تطبیق process، executable، PID/HWND و وضعیت پنجره؛ رد پنجره مشابه/نامعتبر |
| CAP-02 | capture پایدار | تصویر معتبر با ابعاد/رنگ/زمان/هویت پنجره ثبت‌شده؛ خطای capture صریح |
| CAP-03 | مشاهده مداوم | چرخه capture قابل توقف، کنترل نرخ، محدودیت حافظه و shutdown قطعی |
| CAP-04 | حذف فریم تکراری | hash/معیار تغییر تعریف‌شده؛ عدم حذف تغییر واقعی و عدم نگهداری بی‌حد فریم تکراری |
| CAP-05 | استخراج وضعیت نمودار | نماد، تایم‌فریم، viewport و نواحی مرتبط همراه confidence و منبع شواهد |
| CAP-06 | مختصات نمودار | نگاشت با لحاظ DPI، scaling، zoom، scroll و حدود chart area؛ invalidation پس از تغییر viewport |
| CAP-07 | ناوبری UI | تغییر نماد/تایم‌فریم، zoom و scroll از طریق UI و راستی‌آزمایی postcondition |
| CAP-08 | ابزارهای ترسیمی | انتخاب، ایجاد، ویرایش و حذف اشیای بصری با نتیجه قابل مشاهده؛ دامنه ابزارها باید فهرست و تست شود |
| CAP-09 | مدیریت annotation | رنگ/سبک بر اساس قواعد مصوب timeframe؛ تشخیص annotation نامعتبر و اصلاح کنترل‌شده |
| CAP-10 | تحلیل توصیفی | گزارش مبتنی بر داده قابل مشاهده و شواهد؛ بدون توصیه معاملاتی یا ادعای قطعیت |
| CAP-11 | ثبت و بازپخش شواهد | ارتباط screenshot، observation، report، hash، timestamp و نتیجه تعامل |
| CAP-12 | ایمنی | اثبات عدم امکان ارسال سفارش از تمام مسیرهای محصول |
| CAP-13 | کنترل انسانی | توقف/لغو و تأیید صریح در عملیات حساس بصری؛ عدم استنتاج رضایت از سکوت |
| CAP-14 | بازیابی و lifecycle | رفتار روشن در minimize، focus loss، crash، timeout، disconnect و shutdown |

هیچ CAP با ایجاد فایل یا نوشتن تست ساده PASS نمی‌شود؛ معیار پذیرش باید شامل رفتار واقعی، حالت‌های خطا و شواهد باشد. CAPهای وابسته به MT5 واقعی باید روی محیط کنترل‌شده MT5 اجرا شوند و تست mock به‌تنهایی فقط unit/contract را اثبات می‌کند.

### 17.3 موارد خارج از مأموریت

- اجرای خودکار سفارش یا مدیریت سفارش.
- توصیه سرمایه‌گذاری، سیگنال خرید/فروش یا تصمیم مالی.
- دسترسی مستقیم به feed یا account از MT5 Python API یا MQL5 bridge.
- جعل موفقیت UI بدون مشاهده پس از عمل.
- ادعای تحلیل کامل بازار از روی screenshot ناقص یا OCR کم‌اطمینان.

---

## 18. وضعیت واقعی ممیزی مبدأ و محدودیت شواهد

### 18.1 داده‌های قطعی مشاهده‌شده

- مخزن: `Mohammad8917/mt5-human`، شاخه `main`.
- commit درختی که برای inventory اولیه خوانده شد: `907ca71f9e5cb9f0e6e0c404340952b17351e2b5`.
- درخت GitHub در پاسخ API دارای `truncated=false` بود.
- `pyproject.toml` در آن نسخه `requires-python = ">=3.13"` دارد.
- dependencyهای runtime اعلام‌شده: PyYAML، PyGetWindow، MSS، pytesseract و Pillow.
- ابزارهای dev اعلام‌شده: pytest، pytest-cov، Ruff، mypy و types-PyYAML.
- فایل CI بررسی‌شده، Python `3.13.17` را روی Windows و Ubuntu اجرا می‌کند؛ workflow timezone نیز UTC و America/Los_Angeles را آزمایش می‌کند.
- CI بررسی‌شده Ruff check و mypy را اجرا می‌کند؛ در فایل خوانده‌شده فرمان صریح `ruff format --check`، ماتریس نسخه Python یا threshold coverage دیده نشد.
- actionهای checkout، setup-python و setup-uv در فایل خوانده‌شده با commit SHA pin شده‌اند و permission کلی `contents: read` است.

### 18.2 وضعیت ممیزی

این شواهد هنوز ممیزی خط‌به‌خط همه 42 فایل Python در درخت محصول (شامل __init__.py؛ 41 فایل غیر از آن) و همه تست‌ها نیستند. بنابراین موارد زیر **NOT PROVEN** هستند:
- کامل بودن رفتار واقعی تمام قابلیت‌ها؛
- نبود مسیر غیرمستقیم سفارش در کل import/runtime graph؛
- atomicity کل عملیات pipeline؛
- پوشش واقعی branch و mutation؛
- سازگاری Python 3.11، 3.12 و 3.14.5؛
- صحت کامل DPI، OCR، coordinate mapping و رفتار ابزارهای ترسیمی؛
- مقاومت کامل در برابر race، resource leak و crash recovery.

### 18.3 قاعده انتقال قابلیت از مبدأ

هیچ فایل صرفاً به دلیل مفید به‌نظر رسیدن کپی نمی‌شود. برای هر قابلیت، بسته انتقال باید شامل این موارد باشد:
1. inventory تمام فایل‌های درگیر و SHA مبدأ؛
2. import graph و dependencyهای runtime/dev؛
3. فهرست تست‌های مرتبط و شواهد اجرای آن‌ها؛
4. قرارداد ورودی/خروجی و invariantهای ایمنی؛
5. تصمیم copy/adapt/refactor/reject با دلیل؛
6. تست‌های برابری رفتار در NEXT؛
7. بررسی مستقل اینکه هیچ تست یا قابلیتی حذف، skip، xfail یا ضعیف نشده باشد.

### 18.4 وضعیت درخت مقصد

در حال حاضر ساختار package نهایی NEXT تصویب نشده است. درخت نسخه 0.1.0 فقط پیشنهاد اولیه بوده و بخش 16 جایگزین تصمیم معماری آن شده است. قبل از شروع انتقال باید inventory کامل فایل‌به‌فایل و import graph منتشر و بازبینی شود.

---

## 19. نسخه Python: سیاست تصمیم‌گیری به‌روز

دامنه ارزیابی سازگاری شامل Python 3.11، 3.12، 3.13 و 3.14.5 است؛ این دامنه با خط پشتیبانی پیشنهادی یکسان نیست. Python 3.11 صرفاً evaluation-only است؛ خط پشتیبانی پیشنهادی از Python 3.12 آغاز می‌شود و تا 3.14 محدود است.

سیاست:
- نسخه‌های مورد ارزیابی: Python 3.11، 3.12، 3.13 و 3.14.5.
- خط پشتیبانی پیشنهادی و metadata: `>=3.12,<3.15`؛ هیچ نسخه‌ای پیش از عبور از نصب dependencyها، build، تست کامل و تست‌های platform در همه محیط‌های اعلام‌شده، supported تلقی نمی‌شود.
- Python 3.11 فقط یک هدف ارزیابی سازگاری است؛ نتیجه آن جداگانه ثبت می‌شود و شکست آن نباید با ادعای پشتیبانی یا تغییر پنهانی metadata پوشانده شود.
- Python 3.15 مسیر آزمایشی جداگانه است و از خط پشتیبانی پیشنهادی خارج می‌ماند؛ ورود آن به metadata نیازمند تصمیم رسمی و شواهد مستقل است.
- free-threaded Python مسیر آزمایشی مستقل است، نه ادعای سازگاری خودکار. تمام افزونه‌های native و کتابخانه‌های ثالث باید در همان build آزمایش شوند؛ وجود lock در کد خود پروژه به‌تنهایی کافی نیست.

---

## 20. تاریخچه بازنگری

- 0.1.0 — پیش‌نویس اولیه؛ درخت معماری آن صرفاً فرضیه بود.
- 0.2.0 — تعریف مأموریت محصول دقیق‌تر شد؛ درخت حدسی به‌عنوان مبنای انتقال کنار گذاشته شد؛ packageهای واقعی مبدأ نگاشت شدند؛ چرخه مشاهده تا تعامل، CAPها، ممنوعیت‌های ایمنی، وضعیت شواهد و خط سازگاری Python 3.11–3.14.5 صریح شدند.
- 0.3.0 — وضعیت نسخه‌های پایدار Python، شمارش فایل‌ها و خروجی CI ثبت شد؛ محدودیت‌های SKIP صریح شدند.
- 0.4.0 — درخت هدف جامع، نگاشت فایل‌های مبدأ، CAPها، امنیت، تست، عملیات و governance اضافه شد.
- 0.5.0 — کاتالوگ دسته‌بندی‌شده ابزارهای ترسیمی و تحلیلی MT5، اولویت‌بندی ابزارهای مفید، موتور انتخاب خودکار بر اساس regime قابل مشاهده، سیاست استفاده صرفاً از داده/تصویر داخل خود MT5، محدودیت‌های OCR/تصویر، قواعد abstain و تست‌های اثبات رسم/اصلاح/حذف اضافه شد.
- 0.6.1 — تناقض metadata Python با وضعیت آزمایشی 3.15 رفع شد؛ دامنه ارزیابی 3.11 از خط پشتیبانی پیشنهادی 3.12–3.14 تفکیک و وضعیت همه نسخه‌ها مشروط به شواهد نصب، build، تست و platform تصریح شد.
- 0.6.2 — ارجاع باقی‌مانده به نسخه 0.1.0 در وضعیت پیش‌نویس با نسخه واقعی سند هم‌راستا شد؛ بازبودن تصمیم‌های بخش 13 و غیرنهایی‌بودن سند حفظ شد.

---

## 21. به‌روزرسانی وضعیت قابل‌اثبات — 2026-12-16

این بخش وضعیت مشاهده‌شده را از الزامات آینده و موارد هنوز اثبات‌نشده جدا می‌کند. این snapshot جایگزین ممیزی عمیق فایل‌به‌فایل نیست.

### 21.1 وضعیت نسخه‌های Python در تاریخ سند

بر اساس فهرست رسمی نسخه‌های Python در تاریخ 2026-12-16:

| شاخه | آخرین نسخه پایدار منتشرشده | وضعیت تصمیم برای NEXT |
|---|---:|---|
| 3.11 | 3.11.18 | فقط پس از build/install/test کامل قابل پشتیبانی اعلام شود |
| 3.12 | 3.12.16 | فقط پس از build/install/test کامل قابل پشتیبانی اعلام شود |
| 3.13 | 3.13.18 | CI مبدأ روی 3.13.17 اجرا شده؛ نسخه جدیدتر هنوز در این snapshot اثبات نشده |
| 3.14 | 3.14.11 | نسخه 3.14.5 خواسته قبلی کاربر است؛ آخرین patch نیز باید در ماتریس آزموده شود |
| 3.15 | 3.15.3 | آخرین شاخه پایدار؛ مسیر ارزیابی جداگانه تا اثبات سازگاری |
| 3.16 | 3.16.0 alpha 3 | پیش‌انتشار؛ خارج از ماتریس پشتیبانی پایدار |

منابع نسخه‌ها: Python.org release index و release notes رسمی Python 3.14.11 و 3.15.3. ویژگی‌های جدید 3.14/3.15 مانند free-threading رسمی، t-strings، تغییرات typing و ABI فقط در صورت نیاز و پس از بررسی سازگاری dependencyها وارد طراحی می‌شوند. جدید بودن قابلیت به‌تنهایی دلیل استفاده نیست.

### 21.2 شمارش دقیق فایل‌های Python مبدأ

مبنای شمارش: درخت کامل مخزن Mohammad8917/mt5-human روی commit زیر:

907ca71f9e5cb9f0e6e0c404340952b17351e2b5

| بخش | فایل Python | توضیح |
|---|---:|---|
| src/mt5_human/ | 42 | شامل یک __init__.py |
| فایل‌های محصول غیر از __init__.py | 41 | فایل‌های کد محصول |
| tests/ | 17 | شامل یک tests/__init__.py |
| فایل‌های تست test_*.py | 16 | ماژول‌های تست |
| مجموع فایل‌های Python در این دو بخش | 59 | 42 + 17 |
| کل blobهای درخت در snapshot شمارش | 67 | همه پسوندها، نه فقط Python |

این شمارش تعداد فایل است، نه تعداد test case. تعداد تست‌های اجراشده در بخش بعد جداگانه ثبت می‌شود. در نتیجه هر اشاره قبلی به 43 فایل محصول اشتباه شمارشی بوده و این نسخه آن را به 42 فایل Python (41 فایل غیر از __init__.py) تصحیح می‌کند.

### 21.3 اجرای CI قابل‌ردیابی روی commit مبدأ

اجرای GitHub Actions مرتبط با همان commit:

- Workflow: CI
- Run number: 154
- Run ID: 49657937600
- Event: push
- Commit: 907ca71f9e5cb9f0e6e0c404340952b17351e2b5
- نتیجه workflow: success
- چهار job کامل‌شده: Linux/UTC، Linux/America-Los_Angeles، Windows و Ubuntu.

نتیجه تست هر محیط:

| Job | نتیجه pytest | محدودیت/Skip ثبت‌شده |
|---|---:|---|
| Windows / Python 3.13.17 | 392 passed, 3 skipped | سه تست نیازمند Tesseract نصب‌شده |
| Ubuntu / Python 3.13.17 | 385 passed, 10 skipped | هفت تست نیازمند API بومی DPI ویندوز و سه تست Tesseract |
| Linux / UTC | 385 passed, 10 skipped | همان محدودیت‌های محیط Linux |
| Linux / America-Los_Angeles | 385 passed, 10 skipped | همان محدودیت‌های محیط Linux |

در هر اجرا 395 مورد تست جمع‌آوری شده است. این اعداد شمارش موردهای pytest در اجرای CI هستند؛ تعداد تابع‌ها یا فایل‌های تست نیستند. jobهای Linux با timezone متفاوت، اجرای مجدد مستقل‌اند و نباید با یکدیگر جمع زده شوند.

در job ویندوز همان run، Ruff با نسخه 0.17.7 و mypy با نسخه 2.4.1 اجرا شدند و هر دو گام موفق گزارش شدند. این نتیجه به معنی اثبات strict typing یا پوشش کامل قواعد مدرن نیست؛ پیکربندی و دامنه واقعی آن‌ها باید در ممیزی عمیق بررسی شود.

لینک مستقیم اجرا:

https://github.com/Mohammad8917/mt5-human/actions/runs/49657937600

### 21.4 تفسیر صحیح وضعیت تست‌ها

- PASS در اجرای مشخص‌شده یعنی همان test case در همان محیط موفق بوده است.
- SKIP به معنی PASS نیست و نباید به‌عنوان موفقیت گزارش شود.
- تست‌های native DPI در Linux به دلیل وابستگی به API ویندوز اجرا نشده‌اند؛ باید در Windows اثبات شوند.
- تست‌های OCR که به Tesseract نیاز دارند در run ثبت‌شده اجرا نشده‌اند؛ نصب Tesseract و اجرای مجدد آن‌ها برای اثبات end-to-end لازم است.
- موفقیت CI روی Python 3.13.17 هیچ ادعایی درباره سازگاری 3.11، 3.12، 3.14 یا 3.15 ایجاد نمی‌کند.
- workflow سبز، جایگزین بازبینی کیفیت assertionها، پوشش branch، mutation testing، کیفیت تست‌های منفی یا تست واقعی MT5 نیست.

### 21.5 وضعیت سند پس از نسخه 0.3.0

| موضوع | وضعیت |
|---|---|
| مأموریت و مرزهای ممنوعیت معامله | تعریف‌شده در سند؛ پیاده‌سازی کامل اثبات نشده |
| packageهای واقعی مبدأ و نگاشت اولیه | بر اساس snapshot مشخص ثبت شده |
| تعداد فایل‌های محصول و تست | شمارش‌شده در commit مشخص |
| تعداد test caseهای CI | از logهای run مشخص استخراج شده |
| آخرین نسخه‌های پایدار Python | از منابع رسمی به‌روز شده |
| ممیزی خط‌به‌خط همه ماژول‌ها و تست‌ها | NOT PROVEN؛ مرحله بعد |
| import/dependency graph کامل | NOT PROVEN؛ مرحله بعد |
| سازگاری ماتریس Python و سیستم‌عامل | NOT PROVEN؛ مرحله بعد |
| Threat model و ارزیابی امنیتی جامع | NOT PROVEN؛ مرحله بعد |
| پوشش branch و mutation در سطح کل پروژه | NOT PROVEN؛ مرحله بعد |
| رفتار واقعی MT5 و تمام ابزارهای ترسیمی | NOT PROVEN؛ مرحله بعد |
| بازبینی مستقل و تصویب نهایی سند | انجام نشده |

**قاعده انتشار:** نسخه 0.3.0 یک baseline مستند و کنترل‌شده است؛ نه تأیید نهایی معماری، نه تضمین کیفیت 100 درصد و نه مجوز انتقال کد. ممیزی عمیق باید در بازنگری بعدی، با snapshot تازه مخزن، import graph، همه تست‌ها و شواهد قابل تکرار انجام شود.

---

## 22. درخت معماری هدف جامع MT5-HUMAN-NEXT

این بخش مرجع نهایی درخت مقصد است. معماری پایه یک Modular Monolith است: یک برنامه و چرخه انتشار واحد با مرزهای ماژولی روشن، قراردادهای تایپ‌شده و جهت وابستگی enforce‌شده. Microservices و توزیع فرایندها بدون نیاز اثبات‌شده وارد طرح پایه نمی‌شوند.

### 22.1 درخت مخزن مقصد

علامت BASE یعنی پایه مخزن؛ CORE یعنی مرز اصلی محصول؛ GROWTH یعنی محل توسعه مشروط؛ GATE یعنی کنترل کیفیت. وجود مسیر در طرح، مجوز ساخت فایل خالی یا placeholder نیست.

~~~text
MT5-HUMAN-NEXT/
├── .github/
│   ├── workflows/                  # CI, compatibility, quality, security, release
│   ├── dependabot.yml
│   └── CODEOWNERS
├── docs/
│   ├── ENGINEERING_CONSTITUTION_2026.md
│   ├── architecture/               # context, runtime, package map, dependency rules, ADRs
│   ├── product/                    # scope, capability catalog, interaction catalog
│   ├── safety/                     # safety case, prohibited actions, human authorization
│   ├── security/                   # threat model, data classification, vulnerability response
│   ├── quality/                    # test strategy, compatibility, coverage/mutation
│   ├── operations/                 # installation, configuration, backup, recovery, rollback
│   └── audits/
├── src/
│   └── mt5_human/
│       ├── domain/                 # CORE: platform-independent business concepts and rules
│       │   ├── models/
│       │   ├── services/
│       │   └── policies/
│       ├── contracts/              # CORE: typed DTOs, protocols, events, errors, schemas
│       │   ├── models/
│       │   ├── protocols/
│       │   ├── events/
│       │   └── errors/
│       ├── ports/                  # CORE: explicit inbound/outbound capability boundaries
│       │   ├── desktop.py
│       │   ├── vision.py
│       │   ├── storage.py
│       │   └── notifications.py
│       ├── application/            # CORE: use cases, orchestration, lifecycle, state
│       │   ├── bootstrap.py
│       │   ├── lifecycle.py
│       │   ├── orchestration.py
│       │   ├── state/
│       │   └── events/
│       ├── adapters/               # CORE/FUTURE: implementations of ports; one-way dependency
│       │   ├── desktop/            # Windows MT5 process/window/capture/input
│       │   ├── vision/             # OCR and computer-vision engines
│       │   ├── persistence/        # database and evidence repositories
│       │   └── integrations/       # FUTURE: Telegram, Email
│       ├── charts/                 # CORE: chart recognition, viewport, coordinates, drawing
│       │   ├── recognition/
│       │   ├── coordinates/
│       │   ├── viewport/
│       │   ├── objects/
│       │   ├── drawing/
│       │   ├── tool_catalog/
│       │   ├── object_lifecycle/
│       │   └── verification/
│       ├── indicators/             # CORE: native MT5 indicator catalog and lifecycle
│       │   ├── catalog/
│       │   ├── selection/
│       │   ├── configuration/
│       │   ├── lifecycle/
│       │   └── verification/
│       ├── intelligence/           # CORE: visual perception and descriptive reasoning
│       │   ├── perception/
│       │   ├── market_state/
│       │   ├── reasoning/
│       │   ├── tool_selection/
│       │   ├── planning/
│       │   ├── confidence/
│       │   └── verification/
│       ├── interaction/            # CORE: bounded UI actions and authorization workflow
│       │   ├── authorization/
│       │   ├── policies/
│       │   └── actions/
│       ├── safety/                 # CORE: deny-first policy, prohibited actions, invariants
│       ├── storage/                # CORE: schema, migrations, transactions, retention
│       │   ├── database/
│       │   ├── repositories/
│       │   ├── migrations/
│       │   └── retention/
│       ├── interface/              # CORE: presentation; calls application contracts only
│       │   ├── dashboard/
│       │   ├── panels/
│       │   └── presentation/
│       ├── configuration/          # CORE: validated, immutable settings
│       └── observability/           # CORE: logs, metrics, traces, diagnostics
├── clients/                        # FUTURE: separately deployable client applications
│   ├── desktop/                    # FUTURE: PC user-facing client
│   └── android/                    # FUTURE: Android client
├── services/                       # FUTURE: secure gateway/sync only if required
├── deployment/                     # FUTURE: Windows installer and Android packaging
├── tests/
│   ├── unit/
│   ├── property/
│   ├── contract/
│   ├── integration/
│   ├── end_to_end/
│   ├── architecture/
│   ├── safety/
│   ├── security/
│   ├── regression/
│   ├── platform/
│   ├── performance/
│   └── fixtures/
├── config/
├── data/                           # runtime data; never commit secrets or user evidence by default
├── tools/                          # development, validation, audit, release
├── pyproject.toml
├── uv.lock
├── README.md
├── LICENSE
├── SECURITY.md
├── CONTRIBUTING.md
├── CHANGELOG.md
├── .gitignore
├── .gitattributes
├── .python-version
└── .pre-commit-config.yaml
~~~

پوشه‌های GROWTH و زیرپوشه‌های آینده فقط هنگام وجود نیاز واقعی ایجاد می‌شوند. هر فایل باید مسئولیت یکتا، مصرف‌کننده واقعی و تست داشته باشد. هیچ package توخالی، abstraction تزئینی یا فایل placeholder پذیرفته نیست.

### 22.2 مسئولیت انحصاری هر package

| Package | مالکیت | خارج از مسئولیت |
|---|---|---|
| domain | مدل‌ها و قواعد مستقل از پلتفرم | I/O، UI، شبکه و جزئیات زیرساخت |
| contracts | DTO، Protocol، event، error و schemaهای نسخه‌بندی‌شده | اجرای I/O و orchestration |
| ports | مرزهای صریح قابلیت‌های ورودی/خروجی | پیاده‌سازی concrete و منطق دامنه |
| application | use case، lifecycle، orchestration و state | جزئیات Win32، OCR، SQL و شبکه |
| adapters | پیاده‌سازی portها برای desktop، vision، persistence و integrations | تصمیم‌گیری دامنه و دورزدن safety |
| desktop adapter | هویت process/window، focus، capture و ورودی محلی MT5 | تحلیل نمودار و منطق چندسکویی |
| vision adapter | OCR، preprocessing و موتورهای بینایی | مجوز اقدام و persistence مستقیم |
| charts | chart area، viewport، coordinates، drawing objects و verify | سفارش و تصمیم سرمایه‌گذاری |
| indicators | catalog، انتخاب، پیکربندی، lifecycle و verify اندیکاتورهای بومی MT5 | توصیه معاملاتی و دسترسی به داده پنهان |
| intelligence | perception، reasoning توصیفی، planning و confidence | صدور مجوز یا اجرای مستقیم action |
| interaction | authorization workflow و bounded UI actions | سفارش‌گذاری و دسترسی مستقیم به DB |
| safety | deny-first policy و ممنوعیت‌های قطعی | اعتماد به OCR به‌عنوان مجوز |
| storage | schema، migration، transaction، repository و retention | تصمیم‌گیری و presentation |
| interface | dashboard، panels و presentation | bypass کردن application یا safety |
| configuration | parse، validate و ارائه تنظیمات معتبر و immutable | global mutable configuration |
| observability | logs، metrics، traces و diagnostics | منطق دامنه |
| clients (FUTURE) | رابط‌های مستقل PC/Android از طریق قراردادهای پایدار | مالکیت منطق دامنه و دسترسی مستقیم به MT5 internals |
| integrations (FUTURE) | adapterهای opt-in برای Telegram و Email | دسترسی مستقیم به safety یا اجرای معامله |
| authentication (FUTURE) | identity، sessions و secure recovery در فاز مصوب | ذخیره متن آشکار رمز و bypass مجوزها |

### 22.3 قواعد dependency direction

1. domain فقط به مدل‌ها و قواعد domain و کتابخانه استاندارد مجاز وابسته است؛ هیچ import از adapter، UI، شبکه یا سیستم‌عامل ندارد.
2. contracts به domain یا زیرساخت concrete وابسته نمی‌شود؛ قراردادها باید کوچک، typed، versioned و مستقل باشند.
3. ports قراردادهای ورودی/خروجی‌اند؛ application از آن‌ها استفاده می‌کند و adapterها آن‌ها را پیاده‌سازی می‌کنند.
4. application به domain، contracts و ports وابسته می‌شود؛ هرگز concrete adapter را import نمی‌کند.
5. adapters به سمت داخل (contracts/ports/domain) وابسته‌اند؛ وابستگی adapter به adapter دیگر ممنوع است مگر از طریق port صریح.
6. intelligence فقط داده typed و evidence-bearing دریافت می‌کند؛ مجوز و اجرای action در اختیارش نیست.
7. charts و indicators مسئول تحلیل/مدیریت اشیای بصری MT5 هستند؛ دسترسی مستقیم به database، network و OS فقط از طریق portهای مجاز است.
8. interaction قبل از هر input action، safety و authorization را enforce می‌کند؛ مسیر اجرای سفارش در فاز فعلی وجود ندارد.
9. interface و تمام clientها فقط application API/contract را فراخوانی می‌کنند؛ هیچ‌کدام به adapter داخلی یا storage مستقیم دسترسی ندارند.
10. composition root تنها محل ساخت و اتصال concrete implementationها است.
11. چرخه در import graph، runtime dependency graph یا event dependency ممنوع است.
12. تست معماری این قواعد را در CI enforce می‌کند؛ مستندات به‌تنهایی کافی نیستند.

---

## 23. نگاشت کامل snapshot مبدأ به مقصد

مبنای این نگاشت درخت کامل مخزن Mohammad8917/mt5-human در commit زیر است:
907ca71f9e5cb9f0e6e0c404340952b17351e2b5
درخت API دارای truncated=false بود. نگاشت مسیر، inventory را اثبات می‌کند؛ نه مسئولیت واقعی کد یا صحت رفتار را. پیش از انتقال، محتوا و importها باید بررسی شوند.

### 23.1 تمام فایل‌های Python محصول

| مسیر مبدأ | مقصد پیشنهادی در NEXT |
|---|---|
| src/mt5_human/__init__.py | src/mt5_human/__init__.py |
| src/mt5_human/main.py | src/mt5_human/__main__.py و application/bootstrap.py؛ پس از تفکیک entry point |
| charts/__init__.py | charts/__init__.py |
| charts/chart_reader.py | charts/recognition/chart_reader.py |
| contracts/__init__.py | contracts/__init__.py |
| contracts/evidence.py | contracts/models/evidence.py |
| contracts/observations.py | contracts/models/observations.py |
| core/__init__.py | application/__init__.py |
| core/application.py | application/bootstrap.py |
| core/configuration.py | configuration/settings.py و configuration/validation.py |
| core/event_bus.py | application/events/event_bus.py |
| core/lifecycle.py | application/lifecycle.py |
| core/observation_pipeline.py | application/orchestration.py |
| core/state_manager.py | application/state/state_manager.py |
| desktop/__init__.py | desktop/__init__.py |
| desktop/desktop_state.py | desktop/runtime/desktop_state.py |
| desktop/screen_capture.py | desktop/capture/screen_capture.py |
| desktop/terminal_launcher.py | desktop/runtime/terminal_launcher.py |
| desktop/window_focus.py | desktop/focus/window_focus.py |
| desktop/window_manager.py | desktop/windows/window_manager.py |
| intelligence/__init__.py | intelligence/__init__.py |
| intelligence/reasoning/__init__.py | intelligence/reasoning/__init__.py |
| intelligence/reasoning/analysis_report.py | intelligence/reasoning/analysis_report.py |
| interaction/__init__.py | interaction/__init__.py |
| interaction/permissions/__init__.py | interaction/authorization/__init__.py |
| interaction/permissions/allowed_actions.py | interaction/policies/allowed_actions.py و safety/prohibited_actions.py؛ با تفکیک allow/deny |
| interaction/permissions/interaction_guard.py | interaction/authorization/interaction_guard.py |
| interface/__init__.py | interface/__init__.py |
| interface/analysis_panel.py | interface/panels/analysis_panel.py |
| interface/dashboard.py | interface/dashboard/dashboard.py |
| interface/terminal_panel.py | interface/panels/terminal_panel.py |
| manual_trading/__init__.py | safety/__init__.py؛ پس از انتقال کامل و بررسی imports |
| manual_trading/trading_policy.py | safety/policy.py؛ فقط سیاست محدودکننده، نه معامله |
| storage/__init__.py | storage/__init__.py |
| storage/analysis_repository.py | storage/repositories/analysis_repository.py |
| storage/database.py | storage/database/connection.py |
| storage/observation_repository.py | storage/repositories/observation_repository.py |
| storage/screenshot_repository.py | storage/repositories/screenshot_repository.py |
| vision/__init__.py | vision/__init__.py |
| vision/coordinate_mapper.py | charts/coordinates/coordinate_mapper.py؛ با تأیید مالکیت واقعی |
| vision/image_preprocessor.py | vision/preprocessing/image_preprocessor.py |
| vision/text_recognition.py | vision/ocr/text_recognition.py |

هر فایل باید disposition نهایی COPY، ADAPT، SPLIT، REWRITE یا REJECT داشته باشد. اگر یک فایل چند مسئولیت دارد، انتقال یک‌به‌یک ممنوع است؛ ابتدا مسئولیت‌ها و تست‌های characterization تفکیک می‌شوند. هیچ مسیر مبدأ بدون تصمیم و دلیل ثبت‌شده رها نمی‌شود.

### 23.2 تمام فایل‌های تست مبدأ

| فایل مبدأ | دسته/مقصد اصلی پیشنهادی |
|---|---|
| tests/__init__.py | حفظ؛ حذف فقط با اثبات بی‌اثر بودن package semantics |
| tests/test_application.py | integration/application و unit/bootstrap |
| tests/test_charts.py | unit/charts و contract/charts |
| tests/test_configuration.py | unit/configuration |
| tests/test_contracts.py | contract/models |
| tests/test_desktop.py | unit/desktop و platform/windows |
| tests/test_event_bus.py | unit/application/events |
| tests/test_intelligence.py | unit/intelligence |
| tests/test_interface.py | integration/interface |
| tests/test_lifecycle.py | unit/application/lifecycle و integration shutdown |
| tests/test_main.py | integration/entrypoint |
| tests/test_observation_pipeline.py | integration/pipeline و regression |
| tests/test_safety.py | safety و security |
| tests/test_state_manager.py | unit/application/state |
| tests/test_storage.py | unit/storage و integration/storage |
| tests/test_terminal_launcher.py | platform/desktop و contract |
| tests/test_vision.py | unit/vision و contract/ocr |

تعداد snapshot: 17 فایل Python در tests شامل tests/__init__.py و 16 ماژول test_*. هیچ تستی با انتقال پوشه نباید از collection خارج شود. node IDها و تعداد parameterها قبل/بعد مقایسه می‌شوند. حذف assertion، افزایش tolerance، mock-only کردن تست واقعی یا تغییر معنا برای سبزشدن ممنوع است.

### 23.3 تمام فایل‌های غیر Python snapshot

| مسیر مبدأ | سیاست مقصد |
|---|---|
| .github/workflows/ci.yml | حفظ gateها و بازطراحی کنترل‌شده CI |
| .gitignore | بازبینی؛ runtime data و secrets از Git خارج بمانند |
| README.md | مستندات کاربری و محدوده بدون ادعای اثبات‌نشده |
| config/application.yaml | تبدیل به config/application.example.yaml؛ حذف هر secret یا مسیر شخصی |
| data/screenshots/.gitkeep | فقط نگهداری پوشه خالی؛ تصویر واقعی با سیاست داده |
| docs/ROADMAP.md | ادغام با roadmap جدید با حفظ تاریخچه تصمیم‌ها |
| pyproject.toml | بازطراحی packaging/tool configuration با ماتریس اثبات‌شده |
| uv.lock | بازتولید با نسخه uv قفل‌شده؛ ویرایش دستی ممنوع |

در snapshot، 42 فایل Python محصول، 17 فایل Python تست و 8 blob غیر Python ثبت شده است؛ مجموع 67 blob. شمارش فایل، معادل تعداد test case نیست.

---

## 24. چرخه اجرایی و کاتالوگ قابلیت‌ها

### 24.1 زنجیره end-to-end اجباری

~~~text
Start
 -> Validate configuration and dependencies
 -> Locate MT5 process and target window
 -> Verify executable, PID/HWND, title and state
 -> Acquire focus under policy
 -> Capture screenshot and metadata
 -> Validate integrity, freshness and quality
 -> Deduplicate frames under bounded buffer policy
 -> OCR and visual perception
 -> Resolve symbol, timeframe, chart region and viewport
 -> Attach confidence, provenance and immutable evidence
 -> Build descriptive state and bounded UI-only plan
 -> Enforce allowlist + deny policy + authorization
 -> Obtain explicit human approval when required
 -> Execute exactly one bounded UI action
 -> Capture a fresh frame
 -> Verify expected postcondition
 -> Persist evidence, decision and outcome
 -> Continue monitoring or stop safely
~~~

شکست هر مرحله باید به توقف امن منجر شود. داده stale، مختصات قدیمی، approval منقضی یا هویت پنجره نامعلوم قابل استفاده مجدد نیست. تغییر symbol، timeframe، zoom، scroll، focus، window size یا DPI باید داده وابسته را invalidate کند.

### 24.2 فهرست CAPهای الزامی

| شناسه | قابلیت | معیار اثبات |
|---|---|---|
| CAP-01 | شناسایی ترمینال | تطبیق process، executable، PID/HWND و title؛ رد پنجره مشابه |
| CAP-02 | وضعیت پنجره | visible/minimized/foreground/focus معتبر |
| CAP-03 | بازیابی پنجره | restore/focus و تأیید state جدید |
| CAP-04 | capture | ابعاد، pixel format، timestamp، source identity و خطای صریح |
| CAP-05 | پایش پیوسته | نرخ کنترل‌شده، cancellation، backpressure و shutdown |
| CAP-06 | تشخیص فریم تکراری | hash/معیار مستند؛ عدم حذف تغییر واقعی |
| CAP-07 | پاک‌سازی بافر | سقف حافظه، retention و جلوگیری از leak |
| CAP-08 | کیفیت تصویر | blur، occlusion، crop، DPI، contrast و freshness |
| CAP-09 | OCR | text، bounding box، engine/version، language و confidence |
| CAP-10 | هویت نمودار | symbol/timeframe با شواهد سازگار؛ ابهام => توقف |
| CAP-11 | ناحیه نمودار | chart area، panels، scale و viewport |
| CAP-12 | مختصات | DPI، scaling، zoom، scroll، origin و bounds |
| CAP-13 | تغییر symbol | UI-only و verify پس از تغییر |
| CAP-14 | تغییر timeframe | UI-only، تشخیص مجدد و invalidate مختصات |
| CAP-15 | zoom | zoom محدود و تأیید viewport جدید |
| CAP-16 | scroll/pan | پیمایش کنترل‌شده و تشخیص مجدد viewport |
| CAP-17 | ابزارهای رسم | catalog مصوب، انتخاب/ایجاد و verify |
| CAP-18 | اصلاح رسم | مالکیت، اعتبارسنجی، حذف/بازرسم کنترل‌شده |
| CAP-19 | رنگ/سبک timeframe | policy صریح و قابل ممیزی |
| CAP-20 | تحلیل توصیفی | گزارش مبتنی بر شواهد، بدون توصیه |
| CAP-21 | confidence | confidence هر جزء و threshold مختص action |
| CAP-22 | authorization | approval محدود به action/target/state/time |
| CAP-23 | safety | عدم امکان سفارش از تمام مسیرهای محصول |
| CAP-24 | persistence | ارتباط observation/report/screenshot/action و hash |
| CAP-25 | retrieval | get_by_id، query، ordering، pagination و validation |
| CAP-26 | lifecycle | start/stop/cancel/unsubscribe و cleanup |
| CAP-27 | recovery | focus loss، crash، timeout، disconnect و DB failure |
| CAP-28 | interface | نمایش وضعیت/شواهد و approval بدون bypass |
| CAP-29 | observability | correlation ID، structured logs و diagnostics امن |
| CAP-30 | portability | نصب و تست در OSهای اعلام‌شده |
| CAP-31 | performance | latency، throughput، memory و CPU benchmark |
| CAP-32 | backup/restore | integrity، schema version و recovery test |

این CAPها الزامات هستند، نه ادعای پیاده‌سازی. هر CAP باید به فایل، test ID، commit و evidence متصل شود.

### 24.3 سیاست عملیات بصری

- عملیات پایه مجاز، مشروط به allowlist و verification: focus_window، switch_symbol، switch_timeframe، zoom_in، zoom_out و scroll.
- ابزارهای ترسیمی تنها پس از ثبت catalog، پارامترها، اثر مورد انتظار، محدوده مختصات و تست واقعی MT5 مجاز می‌شوند.
- کلیک، drag، hotkey و context menu باید به intent تایپ‌شده و bounded action تبدیل شوند؛ macro آزاد مجاز نیست.
- پس از هر action، screenshot تازه و بررسی postcondition الزامی است.
- هر تغییر محیطی، approval قبلی را باطل می‌کند.
- approval به یک action و target و state fingerprint و زمان اعتبار محدود است.
- توقف اضطراری باید actionهای در صف را لغو کند.

### 24.4 ممنوعیت مطلق و enforcement

MT5 Python API، MQL5 bridge، ارسال سفارش، مدیریت سفارش، buy، sell، close، modify، new order، one-click و هر مسیر معادل ممنوع است. کنترل چندلایه لازم است:
1. dependency/import inventory بدون API/bridge ممنوع.
2. command model فقط UI actionهای allowlisted.
3. deny-by-default policy مستقل.
4. interaction guard پیش از adapter.
5. adapter ورودی فاقد متد سفارش یا command آزاد.
6. interface بدون مسیر bypass.
7. تست منفی برای alias، hotkey، مسیر غیرمستقیم و UI control.
8. architecture test و static scan در CI.
9. تست runtime روی build و MT5 کنترل‌شده.
10. هر فرمان ناشناخته ممنوع.

ثابت‌های اجباری automated_order_execution=false و human_confirmation_required=true هستند؛ وجود config به‌تنهایی enforcement نیست.

---

## 25. داده، شواهد، storage و زمان

### 25.1 provenance شواهد

زنجیره ردیابی باید به شکل زیر قابل بازسازی باشد:

~~~text
capture_id
 -> frame hash
 -> observation_id
 -> perception result
 -> analysis/report_id
 -> proposed action
 -> authorization_id
 -> action result
 -> verification capture_id
~~~

هر capture شامل hash، timestamp، dimensions، pixel format، source/window identity و نسخه pipeline است. OCR شامل متن، bounding box، زبان، engine/version و confidence است. شواهد پس از ثبت نباید بی‌صدا تغییر کنند؛ redaction یا اصلاح باید نسخه و دلیل داشته باشد. screenshot حاوی داده شخصی فقط با سیاست retention و مجوز روشن ذخیره می‌شود.

### 25.2 storage و integrity

- SQLite با query پارامتری، foreign key enforcement، transaction صریح، timeout و lifecycle مدیریت‌شده.
- migration نسخه‌دار و قابل‌آزمون؛ recovery plan برای migration برگشت‌ناپذیر.
- repository دارای interface typed و خطاهای طبقه‌بندی‌شده.
- consistency فایل تصویر و DB؛ orphan file و dangling reference قابل کشف باشند.
- backup/restore با integrity check و تست واقعی بازیابی.
- runtime database، screenshots و exports در Git track نمی‌شوند؛ فقط fixture مصنوعی/مجوزدار قابل نگهداری است.

### 25.3 زمان

- ذخیره UTC با datetime timezone-aware.
- timezone نمایش explicit و قابل تنظیم؛ تبدیل فقط در presentation.
- DST، ambiguous/nonexistent local time و clock skew تست شوند.
- monotonic clock برای duration/timeout در صورت نیاز.
- timestamp naive بدون policy روشن وارد storage یا authorization expiry نمی‌شود.

---

## 26. کیفیت، تست، امنیت و زنجیره تأمین

### 26.1 استاندارد کد

- Python مشترک با حداقل نسخه اعلام‌شده سازگار؛ هدف ارزیابی کاربر 3.11 تا 3.14.5 و 3.15 در مسیر جداگانه.
- Ruff lint و format با نسخه قفل‌شده و ruleهای مستند.
- type checker اصلی در strict mode برای کل کد محصول؛ suppression محدود، توجیه‌شده و قابل بازبینی.
- Protocol و typed boundary برای dependency injection و adapterها.
- Any، cast و type: ignore بدون دلیل و scope محدود پذیرفته نیست.
- pytest و Hypothesis برای property/invariantهای مناسب.
- coverage.py با line و branch reporting؛ coverage عددی جایگزین کیفیت assertion نیست.
- mutation testing برای safety، authorization، validation، coordinates و integrity.
- pre-commit برای lint، format، typing subset و secret hygiene؛ CI مرجع نهایی.
- uv lock و build قابل‌بازتولید؛ build wheel/sdist و نصب در محیط پاک.

### 26.2 تست‌های الزامی

| دسته | دامنه |
|---|---|
| unit | validation، state transition، mapping، policy و errors |
| property | bounds مختصات، immutability، زمان، deduplication و invariants |
| contract | Protocol، adapter، fake، repository و event schema |
| integration | SQLite، capture pipeline، OCR، window manager و lifecycle |
| end-to-end | مشاهده تا report و verified UI action؛ بدون معامله |
| architecture | import direction، cycle، adapter bypass و prohibited dependencies |
| safety | command ممنوع، unknown action، expired approval و stale state |
| security | path traversal، process injection، secret leakage و malformed input |
| regression | هر باگ تاریخی با تست بازتولیدکننده |
| platform | Windows API، DPI، focus و scaling |
| performance | capture throughput، latency، memory ceiling و backpressure |
| recovery | crash، timeout، disconnect، DB failure و graceful shutdown |

### 26.3 سیاست تست

- حذف، خاموش‌کردن، skip/xfail کردن، کم‌کردن parameter/assertion، افزایش tolerance یا mock-only کردن تست برای سبزشدن ممنوع.
- skip محیطی PASS نیست؛ علت و محیط باید ثبت شود.
- تست OCR نیازمند engine واقعی و fixture معتبر است؛ Win32 فقط روی Windows مناسب.
- نبود MT5 واقعی به معنی PASS تست end-to-end نیست.
- node IDهای قبل/بعد refactor مقایسه و اختلاف‌ها توضیح داده شوند.
- flaky test با رفع علت اصلاح شود؛ retry پنهان، sleep بی‌دلیل و timeout بی‌دلیل ممنوع.

### 26.4 امنیت و حریم خصوصی

- Threat model شامل assets، trust boundaries، misuse cases، attacker capabilities، mitigation و residual risk.
- OCR، screenshot، config و ورودی خارجی untrusted هستند.
- process invocation بدون shell و با argument array؛ executable path و identity اعتبارسنجی شوند.
- path canonicalization، containment، symlink و race آزموده شوند.
- secret/dependency scanning در CI؛ findingها triage شوند نه suppress خاموش.
- log ساختاریافته، redacted و فاقد credential/account identifiers.
- artifactهای CI فاقد screenshot شخصی و secrets.
- GitHub Actions با حداقل permission و actionهای pin‌شده به full commit SHA.
- dependency update با بررسی license، provenance، maintainer، changelog و compatibility.

### 26.5 concurrency و free-threading

- shared mutable state دارای owner و synchronization روشن.
- thread safety کتابخانه‌های native/OCR جداگانه اثبات شود.
- free-threaded Python مسیر آزمایشی مستقل است؛ فعال‌سازی بدون تست تمام dependencyها ممنوع.
- queue/buffer دارای سقف، backpressure، cancellation و shutdown.
- subscription/event listener باید unsubscribe قطعی داشته باشد و leak test شود.
- هر resource دارای acquisition/release path و owner مشخص است.

---

## 27. عملیات و پشتیبانی

- configuration از schema واحد، typed و validated؛ precedence منابع deterministic و مستند.
- secrets در config نمونه قرار نمی‌گیرند.
- config runtime immutable؛ reload فقط با طراحی و lifecycle مشخص.
- state lifecycle شامل start، ready، running، stopping، stopped و failed.
- shutdown تمام capture loop، event subscription، worker، connection و temporary file را آزاد می‌کند.
- پس از crash/timeout، برنامه با approval یا مختصات قدیمی ادامه نمی‌دهد.
- Windows محیط اصلی MT5 UI است؛ تست native در runner واقعی Windows.
- Linux/macOS فقط برای capabilityهایی اعلام می‌شوند که adapter و matrix پشتیبانی را اثبات کند.
- Tesseract و native dependencyها نسخه، مسیر، زبان و health check دارند.
- backup دارای schema version و integrity metadata؛ restore در محیط پاک آزمایش شود.
- retention و حذف داده قابل پیکربندی و ممیزی باشد.
- release rollback باید با schema و migration policy سازگار باشد.

---

## 28. حاکمیت معماری، انتقال و کنترل تغییر

### 28.1 مراحل انتقال

1. تثبیت commit و tree SHA مبدأ.
2. inventory کامل فایل‌ها، config، dependency، تست و workflow.
3. بررسی محتوای فایل‌ها و استخراج import graph.
4. تعیین مسئولیت و coupling واقعی.
5. disposition هر فایل: COPY، ADAPT، SPLIT، REWRITE یا REJECT با دلیل.
6. characterization tests برای رفتار موجود.
7. انتقال یک زنجیره قابلیت کامل در هر تغییر محدود.
8. اجرای تست قبل/بعد و مقایسه node ID و رفتار.
9. اجرای architecture، security، safety و compatibility gates.
10. بازبینی مستقل و ثبت evidence.
11. فقط پس از PASS، انتقال بعدی.

### 28.2 ممنوعیت‌های تغییر

- تغییر main، merge، حذف branch یا فایل بدون اجازه صریح کاربر ممنوع.
- انتقال کورکورانه بر اساس نام فایل ممنوع.
- کپی از پروژه ثالث بدون بررسی license، provenance، امنیت و تناسب معماری ممنوع.
- placeholder/stub/pass/TODO به جای قابلیت لازم ممنوع، مگر وضعیت و دلیل مصوب.
- تغییر تست برای پنهان‌کردن regression ممنوع.
- تغییر scope PR بدون مجوز ممنوع.
- درصد پیشرفت بدون معیار قابل محاسبه و evidence ممنوع.
- ادعای 100 درصد، امنیت کامل، سازگاری یا سطح جهانی بدون معیار و نتیجه آزمون ممنوع.

### 28.3 Definition of Done

یک تغییر فقط وقتی Done است که نیاز و acceptance criteria مشخص، scope مجاز، قراردادها و dependency direction سالم، تست‌های مرتبط PASS، هیچ تستی تضعیف نشده، Ruff/type/build موفق، security و architecture gate سبز، docs/config/migration همگام، evidence CI و SHA ثبت، محدودیت‌ها صریح و review مستقل انجام شده باشد. تغییر safety-critical نیازمند بازبینی مستقل جدی است.

### 28.4 manifest انتقال

هر بسته انتقال باید transfer_id، source_repository، source_commit، source_tree_sha، source_paths، destination_paths، disposition، responsibility، import dependencies، contracts، tests_before، tests_after، evidence، safety_review و unresolved items را ثبت کند. موارد NOT PROVEN نباید پنهان شوند.

---

## 29. ماتریس پذیرش کلان

| حوزه | الزام | وضعیت در نسخه 0.4.0 |
|---|---|---|
| مأموریت GUI-only | تعریف‌شده | پیاده‌سازی NOT PROVEN |
| منع API/bridge/order | enforcement چندلایه | اجرا NOT PROVEN |
| درخت هدف | Modular Monolith | تعریف‌شده |
| فایل‌های محصول مبدأ | 42 فایل Python | همه مسیرها نگاشت شده؛ محتوا NOT PROVEN |
| فایل‌های تست مبدأ | 17 فایل Python | همه مسیرها نگاشت شده؛ assertion quality NOT PROVEN |
| سایر فایل‌های snapshot | 8 blob | سیاست مقصد تعیین شده |
| import graph | جهت وابستگی و منع cycle | قاعده تعریف؛ graph واقعی NOT PROVEN |
| CAPها | CAP-01 تا CAP-32 | معیارها تعریف؛ اجرا NOT PROVEN |
| Python | ارزیابی 3.11 تا 3.14.5؛ 3.15 جدا | سیاست تعریف؛ matrix NOT PROVEN |
| code quality | Ruff، strict typing، format و packaging | الزام تعریف؛ کد کامل NOT PROVEN |
| testing | تمام دسته‌های بخش 26 | استراتژی تعریف؛ پوشش واقعی NOT PROVEN |
| security | threat model و supply chain | الزام تعریف؛ audit NOT PROVEN |
| concurrency | ownership، locks، backpressure | الزام تعریف؛ رفتار runtime NOT PROVEN |
| storage | transaction، migration، integrity، recovery | الزام تعریف؛ اثبات NOT PROVEN |
| observability | logs، metrics، tracing | ساختار تعریف؛ implementation NOT PROVEN |
| operations | config، install، lifecycle، backup، rollback | الزام تعریف؛ اجرای واقعی NOT PROVEN |
| transfer governance | manifest و evidence gate | فرایند تعریف؛ انتقال کد انجام نشده |
| change governance | عدم تغییر main/merge بدون approval | الزام ثبت‌شده |
| independent review | معماری و safety | انجام نشده |

### معیار تأیید نهایی معماری

تأیید نهایی فقط با PASS همه موارد زیر ممکن است:
1. disposition تمام فایل‌های مبدأ.
2. import graph واقعی مطابق قواعد معماری.
3. نبود cycle و safety bypass.
4. مسئولیت روشن و تست مستقل هر package.
5. تعیین تکلیف همه قابلیت‌های مبدأ بدون حذف یا تضعیف.
6. امکان افزودن adapter بدون تغییر بی‌دلیل هسته.
7. architecture و safety tests enforce‌شده در CI.
8. build/install/test موفق در ماتریس اعلام‌شده.
9. lifecycle، recovery و resource cleanup آزموده‌شده.
10. بازبینی مستقل معماری و threat model.

---

## 30. حدود قطعیت نسخه 0.4.0

این نسخه درخت هدف، مسئولیت packageها، جهت وابستگی، نگاشت تمام فایل‌های Python محصول و تست snapshot، سیاست فایل‌های غیر Python، چرخه اجرایی، CAPها، ممنوعیت‌ها، قرارداد داده و evidence، storage، time، quality، testing، security، concurrency، operations، recovery و transfer governance را در یک سند واحد گردآوری می‌کند.

این نسخه بر commit ثبت‌شده مبدأ استوار است. اگر HEAD مبدأ تغییر کرده باشد، پیش از انتقال باید tree تازه گرفته و inventory اختلاف داده شود. نگاشت مسیرها هنوز جایگزین مطالعه محتوای همه فایل‌ها و import graph واقعی نیست. ممیزی رفتاری خط‌به‌خط، کیفیت assertionها، بررسی dependency و تست رفتار MT5 باید جداگانه تکمیل شوند.

**وضعیت درست:** نسخه 0.4.0 نقشه معماری و انتقال جامع برای هدایت کار است؛ نه ادعای انطباق کامل کد، نه PASS قابلیت‌ها و نه تضمین 100 درصد کیفیت اجرا.


---

## 31. دامنه پوشش ابزارهای نمودار MetaTrader 5

### 31.1 اصل پوشش

محصول باید ابزارهای تحلیلی و ترسیمی بومی MT5 را از طریق رابط بصری خود ترمینال به‌کار گیرد. منظور از «پوشش کامل» این نیست که همه ابزارها همیشه استفاده شوند؛ یعنی هر ابزار موجود در نسخه/ساخت MT5 هدف باید در inventory ثبت، قابلیت و محدودیت آن مشخص، و یکی از وضعیت‌های SUPPORTED، DEFERRED یا UNSUPPORTED با دلیل و تست داشته باشد. ابزار ناشناخته نباید به‌صورت حدسی اجرا شود.

مستندات رسمی MT5 گروه‌های Analytical Objects را شامل Lines، Channels، Gann، Fibonacci، Elliott، Shapes، Arrows و Graphical Objects معرفی می‌کند. تعداد گزارش‌شده در صفحات رسمی متفاوت است (از جمله 44 و 46)؛ بنابراین عدد ثابت نباید hard-code شود. در زمان اجرا/راه‌اندازی، نسخه ترمینال و اقلام واقعاً در منو/toolbar هدف inventory می‌شوند و اختلاف با baseline ثبت می‌شود. منبع مرجع: MetaTrader 5 Help — Analytical Objects و Graphical Objects.

### 31.2 کاتالوگ ابزارهای ترسیمی

| گروه | ابزارهای مورد پوشش | اولویت اولیه |
|---|---|---|
| Lines | Horizontal Line، Vertical Line، Trendline، Trend by Angle، Ray، Extended/Arrowed Line، Cycle Lines | P0 |
| Channels | Equidistant Channel، Regression Channel، Standard Deviation Channel، Fibonacci Channel | P1 |
| Shapes | Rectangle، Triangle، Ellipse | P1 |
| Fibonacci | Retracement/Levels، Expansion/Projection، Fan، Arcs، Time Zones، Channel | P1؛ ابزارهای پیشرفته برحسب شواهد |
| Pitchfork | Andrews' Pitchfork و تنظیم نقاط/سطوح آن | P1/P2 |
| Gann | Gann Line، Fan، Grid | P2 |
| Elliott | Motive Wave، Corrective Wave و اجزای موجی موجود در build هدف | P2؛ نیازمند confidence بالاتر |
| Arrows/Markers | Arrow، Up/Down، علامات و نشانه‌های موجود در منوی همان build | P1 |
| Graphical | Text، Text Label و سایر اشیای گرافیکی غیر اجرایی | P2؛ Button/Edit/Graph فقط پس از threat review و در حالت پیش‌فرض ممنوع |

P0 یعنی ابزارهای پایه برای ساختار قیمت و سطوح؛ P1 یعنی ابزارهای تکمیلی رایج؛ P2 یعنی ابزارهای تخصصی یا دارای ابهام تفسیری. اولویت به معنای توصیه معاملاتی نیست.

### 31.3 چرخه عمر هر drawing object

برای هر نوع ابزار، قرارداد typed باید شامل موارد زیر باشد:
- tool_id پایدار و نام منطبق با UI نسخه هدف.
- تعداد anchor point و ترتیب آن‌ها.
- coordinate frame، زمان/قیمت anchor و محدودیت bounds.
- روش انتخاب منو/toolbar و روش تکمیل رسم با mouse/keyboard.
- style، رنگ، عرض، dash، fill و تنظیمات level در صورت پشتیبانی.
- تنظیم visibility بر اساس symbol/timeframe و پس‌زمینه.
- postcondition تصویری قابل آزمون.
- قابلیت select، move، resize، edit properties، lock/hide، duplicate و delete در صورت پشتیبانی.
- خطاهای شناخته‌شده، recovery و وضعیت confidence.

هر object باید شناسه داخلی، fingerprint و evidence قبل/بعد داشته باشد. نام‌گذاری objectها باید یکتا و قابل تشخیص باشد. حذف فقط object متعلق به همین سامانه و با هویت تأییدشده مجاز است؛ حذف دسته‌جمعی یا حذف object ناشناس ممنوع است. Undo فقط وقتی مجاز است که نتیجه و هدف آن قابل تشخیص باشد.

### 31.4 کاتالوگ و چرخه عمر اندیکاتورهای بومی MT5

اندیکاتورها یک خانواده قابلیت مستقل از drawing objects هستند و باید به‌صورت کامل inventory، طبقه‌بندی، انتخاب، افزودن، پیکربندی، پایش، اصلاح، جایگزینی و حذف شوند. هدف، مدیریت خودکار اندیکاتورهای بومی MT5 است؛ نه صرفاً خواندن اندیکاتوری که کاربر از قبل روی نمودار گذاشته است.

کاتالوگ باید در build واقعی ترمینال از Navigator/Insert/Indicators و گروه‌های موجود استخراج و versioned شود؛ حداقل گروه‌ها شامل Trend، Oscillators، Volumes و Bill Williams و هر گروه دیگری است که در build نصب‌شده وجود دارد. فهرست پایه برای inventory و آزمون شامل Moving Average، MACD، RSI، Stochastic Oscillator، ATR، Bollinger Bands، ADX، Ichimoku، Momentum، CCI، OBV و Volume است. این فهرست حداقل نمونه‌های مورد ارزیابی است، نه فهرست بسته یا مجوز افزودن همه اندیکاتورها هم‌زمان.

برای هر اندیکاتور، قرارداد typed باید حداقل این موارد را نگهداری کند: شناسه و نام دقیق UI، گروه، هدف توصیفی، ورودی‌ها و پارامترها با نوع/دامنه/مقدار پیش‌فرض، پنجره نمایش (chart یا separate window)، روش افزودن از UI، روش تغییر properties، روش حذف، وابستگی‌ها، محدودیت build، اثر بر viewport، رنگ/استایل در صورت نیاز، postcondition تصویری، evidence قبل/بعد، خطاهای شناخته‌شده و وضعیت پشتیبانی.

**چرخه مدیریت خودکار:**
1. هویت chart، symbol، timeframe، build ترمینال، کیفیت تصویر و indicatorهای از قبل حاضر را تشخیص و ثبت کند.
2. وضعیت قابل مشاهده نمودار و سؤال توصیفی مورد نیاز را تعیین کند؛ انتخاب indicator نباید بر اساس سیگنال خرید/فروش یا پیش‌بینی قطعی باشد.
3. candidateها را با تناسب، قابلیت مشاهده داده لازم، وضوح تفسیر، هزینه تعامل، تداخل پنجره‌ها، شلوغی بصری و قابلیت راستی‌آزمایی رتبه‌بندی کند.
4. کمترین مجموعه کافی را انتخاب کند؛ از افزودن indicator تکراری یا انباشتن چند ابزار با کارکرد یکسان خودداری کند.
5. پیش از افزودن، وجود نمونه مشابه و تنظیمات فعلی را بررسی کند؛ پارامترها باید صریح، معتبر، reproducible و ثبت‌شده باشند.
6. افزودن/تنظیم/اصلاح/حذف فقط از مسیر مجاز UI و policy انجام شود؛ هیچ اندیکاتور یا تنظیم ناشناخته‌ای حدس زده نشود.
7. پس از هر عمل، capture تازه بگیرد و نام، پارامترها، محل نمایش و وضعیت واقعی اندیکاتور را با postcondition تطبیق دهد.
8. اگر نتیجه قابل اثبات نیست، از retry کور، حذف مبهم یا تغییر زنجیره‌ای خودداری کند؛ توقف امن و ثبت evidence الزامی است.
9. در تغییر symbol/timeframe یا layout، اعتبار مشاهدات و تنظیمات وابسته دوباره بررسی شود؛ هیچ داده پنهان یا خارج از viewport ادعا نشود.

**قواعد انتخاب:** اندیکاتور فقط وقتی اضافه شود که نیاز توصیفی مشخص و داده قابل مشاهده کافی داشته باشد. ممکن است نتیجه درست این باشد که هیچ اندیکاتوری اضافه نشود. انتخاب خودکار به معنی نصب هم‌زمان همه indicatorها نیست. سیستم باید دلیل انتخاب، پارامترها، confidence و محدودیت هر انتخاب را گزارش کند.

در فاز پایه، فقط indicatorهای بومی و قابل مشاهده در build هدف در scope هستند. Custom Indicator/EX5، script، Expert Advisor و افزونه ثالث تا بررسی مستقل امنیت، مجوز، منشأ، سازگاری و تصویب scope پشتیبانی نمی‌شوند؛ ایجاد یا اجرای EA/script در فاز فعلی ممنوع است.

### 31.5 معیار پوشش واقعی

برای هر ابزار در inventory، وضعیت باید یکی از این‌ها باشد:
- SUPPORTED_AND_VERIFIED: رسم/تنظیم/تأیید روی build هدف واقعاً آزموده شده.
- SUPPORTED_WITH_LIMITATION: بخشی از رفتار آزموده شده و محدودیت دقیق ثبت شده.
- DEFERRED: عمداً به مرحله بعد موکول شده، با دلیل و معیار ورود.
- UNSUPPORTED: پشتیبانی نمی‌شود، با دلیل فنی/ایمنی.

عبارت «پوشش کامل ابزارهای MT5» تنها وقتی مجاز است که inventory کامل build هدف، disposition همه اقلام، تست end-to-end و گزارش تفاوت نسخه‌ها موجود باشد. وجود نام ابزار در این سند به معنی پیاده‌سازی یا PASS نیست.

---

## 32. تشخیص خودکار شرایط قابل مشاهده نمودار و انتخاب ابزار

### 32.1 بدون داده بازار خارجی

برای تصمیم‌های chart-analysis، منبع مجاز داده فقط آن چیزی است که از پنجره و نمودار MT5 به‌صورت بصری capture و با provenance ثبت شده است: کندل‌های قابل مشاهده، محور زمان/قیمت، خطوط/اشیای روی نمودار، نام symbol/timeframe قابل خواندن و indicatorهایی که روی همان chart نمایش داده می‌شوند.

در scope پایه هیچ market-data API خارجی، سرویس signal، وب‌سایت، خبر، تقویم اقتصادی، دیتاست آنلاین، feed ثانویه یا MT5 Python API/MQL5 bridge برای تغذیه تحلیل استفاده نمی‌شود. دسترسی بصری به chart با استفاده از UI مجاز است. اگر کاربر بعداً منبع بیرونی بخواهد، آن یک تغییر scope مستقل و نیازمند مجوز صریح است؛ در scope فعلی ممنوع است.

سیستم نباید ادعا کند به کندل‌های خارج از viewport، tick history، عمق بازار یا اطلاعاتی که در تصویر قابل مشاهده نیست دسترسی دارد. اگر zoom یا scroll برای مشاهده لازم باشد، این کار باید به‌عنوان UI action محدود انجام و پس از آن capture تازه گرفته شود.

### 32.2 Market-state descriptors

موتور فقط وضعیت‌های توصیفی و قابل مشاهده را طبقه‌بندی می‌کند:
- directional trend: ساختار قابل مشاهده از swing highs/lows و شیب/پایداری حرکت.
- range/consolidation: نوسان افقی و برگشت‌های تکرارشونده در محدوده.
- breakout attempt / confirmed visual break: خروج ظاهری از محدوده؛ تأیید فقط با کندل‌های قابل مشاهده و قواعد مستند.
- pullback/retracement: حرکت اصلاحی نسبت به موج مرجع قابل مشاهده.
- volatility expansion/contraction: تغییر دامنه کندل‌ها در پنجره قابل مشاهده.
- compression: کاهش دامنه/تراکم قبل از حرکت احتمالی؛ بدون پیش‌بینی قطعی.
- choppy/ambiguous: ساختار ناسازگار، تصویر کم‌کیفیت یا شواهد ناکافی.

این برچسب‌ها توصیف تصویر هستند، نه تشخیص قطعی رژیم بازار و نه توصیه ورود/خروج.

### 32.3 انتخاب ابزار

موتور انتخاب باید مراحل زیر را اجرا کند:
1. اعتبارسنجی هویت chart، symbol، timeframe، viewport، freshness و کیفیت تصویر.
2. استخراج swing points، range boundaries، visible highs/lows و ساختار قابل مشاهده با confidence و provenance.
3. طبقه‌بندی market-state با confidence جداگانه.
4. تولید candidate tools از catalog، همراه با هدف توصیفی و دلیل انتخاب.
5. رتبه‌بندی candidateها با معیار تناسب، وضوح anchorها، هزینه تعامل، قابلیت verify و خطر شلوغی نمودار.
6. انتخاب حداقل ابزار کافی؛ ابزارهای تکراری یا تزئینی انتخاب نشوند.
7. بررسی اینکه رسم روی object موجود تداخل/تکرار ندارد.
8. اجرای action فقط بعد از policy/authorization و در صورت الزام تأیید انسانی.
9. capture مجدد و verify کردن object، anchorها، رنگ، timeframe visibility و نتیجه مورد انتظار.
10. در صورت شکست، توقف، ثبت evidence و عدم retry کورکورانه.

نمونه نگاشت توصیفی (نه قاعده سیگنال):
- روند قابل مشاهده با swingهای روشن: Trendline یا channel مناسب؛
- محدوده افقی روشن: Horizontal Lines و در صورت نیاز Rectangle؛
- موج مرجع روشن با دو/سه anchor معتبر: Fibonacci Retracement یا Expansion؛
- دامنه موازی پایدار: Equidistant Channel؛
- نوسان پراکنده: ممکن است هیچ ابزار رسم لازم نباشد؛
- ساختار نامطمئن: abstain و درخواست تصویر/viewport بهتر، نه حدس.

ابزارهای Gann و Elliott به‌طور پیش‌فرض انتخاب نمی‌شوند؛ فقط وقتی anchorها و ساختار لازم با confidence بالا و قواعد مشخص وجود داشته باشد. سیستم نباید برای پر کردن نمودار، ابزار رسم کند.

### 32.4 Confidence و abstention

Confidence باید جداگانه برای chart identity، image quality، anchor localization، market-state classification، tool suitability و post-draw verification نگهداری شود. confidence کلی میانگین‌گیری ساده این مقادیر نیست. هر نوع ابزار threshold پذیرش خودش را دارد. مقدار زیر threshold، اختلاف بین شواهد، تغییر viewport یا عدم قطعیت anchor به abstain منجر می‌شود.

سیستم باید بتواند پاسخ «ابزار مناسب قابل انتخاب نیست» بدهد. عدم رسم در شرایط مبهم رفتار صحیح است، نه شکست قابلیت.

---

## 33. رنگ، timeframe، پاک‌سازی و نگهداری نمودار

- palette باید deterministic، قابل تنظیم و دارای کنتراست کافی با تم chart باشد.
- رنگ ابزار می‌تواند بر اساس timeframe متفاوت باشد، اما معنا و mapping در policy versioned ثبت می‌شود؛ رنگ به‌تنهایی معنای تحلیل نیست.
- objectهای چند timeframe باید visibility درست داشته باشند؛ قبل از تغییر timeframe، اثر نمایش/پنهان‌شدن آن‌ها بررسی شود.
- قبل از رسم، duplicate detection بر اساس نوع، anchors و chart scope انجام شود.
- objectهای invalid فقط وقتی حذف می‌شوند که مالکیت و invalidity آن‌ها اثبات شده باشد.
- تغییر symbol/timeframe، zoom، scroll، DPI، window size و chart layout تمام مختصات پیکسلی cache شده را invalid می‌کند.
- پس از هر تغییر viewport باید anchorهای زمانی/قیمتی از شواهد تازه محاسبه شوند.
- سیستم باید حد مجاز object count و ازدحام بصری را کنترل کند؛ عدد limit از نسخه/ترمینال هدف خوانده یا با آزمون تعیین می‌شود، نه hard-code بدون evidence.
- objectهای کاربر نباید بدون اجازه و هویت قطعی دستکاری یا حذف شوند.

---

## 34. تست‌های پذیرش ویژه ابزارهای MT5 و انتخاب خودکار

| Test ID | سناریو | معیار PASS |
|---|---|---|
| DRAW-001 | درج Horizontal/Vertical Line | object در anchor مورد انتظار و با هویت صحیح دیده شود |
| DRAW-002 | رسم Trendline چندنقطه‌ای | هر دو anchor در زمان/قیمت صحیح و postcondition معتبر |
| DRAW-003 | رسم Channel | همه anchorها و فاصله/جهت با viewport verify شوند |
| DRAW-004 | Fibonacci | anchorها، levels و style مطابق policy |
| DRAW-005 | Shapes/Arrows/Text | نوع object و محل/متن دقیق تأیید شود |
| DRAW-006 | انتخاب و اصلاح object | فقط object متعلق به سیستم و مختصات تازه |
| DRAW-007 | حذف object | object هدف حذف و اشیای دیگر بدون تغییر بمانند |
| DRAW-008 | duplicate detection | رسم تکراری بدون دلیل جلوگیری شود |
| DRAW-009 | timeframe visibility | نمایش/عدم نمایش مطابق تنظیم و پس از تغییر timeframe تأیید شود |
| DRAW-010 | color policy | رنگ مطابق timeframe و کنتراست قابل قبول |
| DRAW-011 | zoom/scroll/DPI | مختصات stale استفاده نشوند و mapping تازه باشد |
| DRAW-012 | unknown UI/build version | ابزار ناشناخته اجرا نشود |
| AUTO-001 | روند واضح | candidate و ابزار منتخب با شواهد/دلیل ثبت شوند |
| AUTO-002 | range واضح | ابزار مناسب محدوده انتخاب و پس از رسم verify شود |
| AUTO-003 | breakout مبهم | سیستم abstain کند تا شواهد کافی شود |
| AUTO-004 | تصویر تار/پوشیده | هیچ action رسم انجام نشود |
| AUTO-005 | viewport تغییر کرده | state و anchor قدیمی invalidate شوند |
| AUTO-006 | بدون داده خارجی | audit ثابت کند هیچ external market feed/API استفاده نشده |
| AUTO-007 | داده ناکافی خارج viewport | سیستم ادعای مشاهده داده پنهان نکند |
| AUTO-008 | شلوغی/duplicate | ابزار اضافی رسم نشود |
| AUTO-009 | confidence پایین | abstain و ثبت علت |
| AUTO-010 | post-draw mismatch | توقف امن؛ اصلاح فقط با تشخیص قطعی |
| IND-001 | inventory اندیکاتورهای build هدف | همه اقلام منو ثبت و versioned شوند؛ مورد ناشناخته اجرا نشود |
| IND-002 | تشخیص اندیکاتور موجود | نام، پنجره و تنظیمات قابل مشاهده درست شناسایی شوند |
| IND-003 | انتخاب بر اساس وضعیت نمودار | انتخاب با دلیل، confidence و هدف توصیفی ثبت شود |
| IND-004 | افزودن اندیکاتور بومی | اندیکاتور دقیقاً در chart/پنجره مورد انتظار ظاهر شود |
| IND-005 | تنظیم پارامترها | تمام پارامترها با مقادیر مورد انتظار پس از capture تأیید شوند |
| IND-006 | اصلاح تنظیمات | فقط اندیکاتور هدف تغییر کند و سایر موارد بدون تغییر بمانند |
| IND-007 | حذف اندیکاتور متعلق به سامانه | فقط هدف با هویت اثبات‌شده حذف شود؛ مورد کاربر دست‌نخورده بماند |
| IND-008 | duplicate detection | از افزودن نمونه تکراری بدون دلیل جلوگیری شود |
| IND-009 | انتخاب حداقل مجموعه | indicatorهای زائد/هم‌پوشان افزوده نشوند |
| IND-010 | پارامتر یا indicator ناشناخته | abstain؛ هیچ حدس یا اقدام UI انجام نشود |
| IND-011 | separate-window indicator | پنجره و مقیاس‌بندی درست تشخیص و verify شود |
| IND-012 | تغییر symbol/timeframe/layout | اعتبار وضعیت و پارامترهای وابسته مجدداً ارزیابی شود |
| IND-013 | کیفیت تصویر پایین یا ابهام | توقف امن؛ بدون تغییر indicator |
| IND-014 | نبود نیاز تحلیلی مشخص | هیچ indicator اضافه نشود |

این تست‌ها باید در دسته‌های unit، property، integration و Windows end-to-end توزیع شوند. تست تصویری fixture به‌تنهایی جای تست واقعی تعامل UI در build هدف را نمی‌گیرد.

---

## 35. مرزهای محصول و ادعاهای مجاز درباره خودکارسازی

1. «خودکار» یعنی سیستم از تصویر فعلی MT5 وضعیت قابل مشاهده را استخراج و candidate ابزار را بدون نیاز به ورود دستی market data تولید کند؛ اجرای action همچنان تحت safety policy و human authorization است.
2. سیستم برای تشخیص، به feed یا داده بازار خارجی وابسته نیست؛ از نمودار و indicatorهای نمایش‌داده‌شده در خود MT5 استفاده می‌کند.
3. سیستم تضمین نمی‌کند هر شرایط بازار را درست تشخیص دهد؛ در تصویر ناکافی، شرایط متناقض یا confidence پایین باید abstain کند.
4. سیستم قرار نیست همه 44/46 یا هر تعداد ابزار موجود را بی‌هدف روی نمودار فعال کند؛ inventory کامل می‌شود، ابزارهای مفید اولویت‌بندی می‌شوند و استفاده تابع شرایط و شواهد است.
5. هیچ خروجی، drawing یا market-state label توصیه سرمایه‌گذاری یا دستور معامله نیست.
6. در فاز فعلی `automated_order_execution=false` و `human_confirmation_required=true` الزام قطعی‌اند و هیچ مسیر سفارش‌گذاری فعال نیست. تغییر این سیاست فقط در فاز آینده مستقل، پس از تکمیل و ارزیابی پروژه و تصویب صریح دامنه و کنترل‌های ایمنی مجاز به بررسی است؛ این سند اجازه اجرای آن در نسخه فعلی را نمی‌دهد.
7. «بدون داده خارجی» به معنی بدون استفاده از اطلاعات قابل مشاهده در chart خود MT5 است، نه بدون داده قیمت؛ خود chart حاوی داده‌ای است که ترمینال دریافت و نمایش می‌دهد.
8. هر ادعای پشتیبانی از ابزار یا انتخاب خودکار فقط پس از test evidence، terminal build، Windows environment، screenshot evidence و commit SHA مجاز است.


---

## 36. نقشه فاز آینده: بررسی معامله خودکار پس از تکمیل پروژه

### 36.1 ترتیب زمانی و شرط ورود

معامله خودکار بخشی از نسخه فعلی نیست. ترتیب مورد توافق محصول چنین است:
1. تکمیل قابلیت‌های مشاهده بصری، تشخیص نمودار، مدیریت drawingها و مدیریت خودکار اندیکاتورهای بومی MT5.
2. تکمیل آزمون‌های unit، property، contract، integration، Windows end-to-end، safety و security؛ رفع موارد قرمز و ثبت شواهد قابل بازتولید.
3. ارزیابی مستقل کیفیت، قابلیت اطمینان، خطاهای تشخیص، رفتار در شرایط مبهم، بازیابی و مرزهای ایمنی؛ اعلام نتیجه فقط بر پایه شواهد.
4. پس از تکمیل و ارزیابی پروژه، آغاز طراحی فاز جداگانه معامله خودکار فقط با تأیید صریح مالک و سند دامنه/ایمنی مستقل.

هیچ مدت یا تاریخ قطعی برای شروع فاز آینده در این سند فرض نمی‌شود. عبارت «پس از تکمیل پروژه» شرط ورود است، نه وعده زمانی و نه تأیید خودکار آغاز آن.

### 36.2 جداسازی فاز فعلی از فاز معامله

- در فاز فعلی هیچ سفارش خرید، فروش، بستن، اصلاح، ثبت یا اقدام معادل اجرا نمی‌شود؛ تمام مسیرهای سفارش‌گذاری باید deny-by-default و در تست‌ها مسدود باشند.
- هیچ کد اجرایی سفارش، adapter معاملاتی فعال، دکمه سفارش، مسیر one-click یا مجوز معاملاتی نباید به‌صورت پنهان در نسخه فعلی اضافه شود.
- معماری می‌تواند فقط مرزهای توسعه آینده را مستند کند؛ وجود interface یا placeholder به معنی قابلیت اجرایی نیست و نباید مسیر فعلی را تضعیف کند.
- روش فنی فاز آینده (از جمله اینکه تعامل صرفاً از UI باشد یا روش دیگری) هنوز تصمیم‌گیری نشده است. ممنوعیت MT5 Python API و MQL5 bridge در فاز فعلی پابرجاست؛ هر تغییر احتمالی نیازمند تصمیم و تصویب مستقل است.
- فاز آینده باید threat model، تحلیل خطر، مجوزهای محدود، human override/kill switch، محدودیت‌های عملیاتی، ثبت شواهد، آزمون‌های شکست و بازیابی، و معیارهای توقف مستقل داشته باشد.
- فعال‌سازی احتمالی معامله خودکار هرگز نباید از طریق تغییر config ساده، feature flag عمومی یا به‌روزرسانی dependency در فاز فعلی ممکن شود.

### 36.3 دروازه پذیرش فاز آینده

پیش از هر پیاده‌سازی معامله خودکار، همه موارد زیر باید به‌صورت مستقل تصویب و اثبات شوند:
1. تعریف دقیق محدوده، بازیگران، اختیارها و مسئولیت انسان و سامانه.
2. threat model و hazard analysis اختصاصی برای زیان مالی، خطای UI، تشخیص اشتباه chart/account، تأخیر، قطع ارتباط و تکرار ناخواسته.
3. مرزبندی و مجوزدهی deny-first با fail-safe در تمام وضعیت‌های ناشناخته.
4. کنترل‌های مستقل برای توقف فوری، لغو/جلوگیری از اقدام بعدی و بازیابی امن.
5. تست‌های adversarial، fault-injection، replay، idempotency و end-to-end در محیط غیرواقعی و کنترل‌شده.
6. محدودیت‌های عملیاتی و کنترل انسانی که مالک صریحاً تعیین و تأیید کند.
7. بازبینی مستقل کد، امنیت، ایمنی و شواهد پیش از هر انتشار یا فعال‌سازی.
8. تصویب صریح مالک برای هر تغییر از سیاست عدم اجرای سفارش.

تا وقتی همه gateها با شواهد PASS نشده و مجوز صریح ثبت نشده باشد، نتیجه فقط NOT AUTHORIZED است و اجرای معامله ممنوع می‌ماند.



---

## 37. نقشه توسعه‌پذیری چندسکویی و ارتباطات آینده

### 37.1 تصمیم محصول و وضعیت اجرا

قابلیت‌های زیر بنا به تأیید مالک در نقشه راه محصول ثبت می‌شوند، اما خارج از محدوده پیاده‌سازی فعلی هستند و وضعیت همگی باید صریحاً `PLANNED — NOT IMPLEMENTED` باقی بماند:

- ارائه نسخه قابل نصب و به‌روزرسانی‌پذیر برای Windows/PC.
- ارائه برنامه قابل نصب روی Android.
- اتصال اختیاری به Telegram برای اعلان‌ها و تعاملات مجاز.
- اتصال اختیاری به Email برای اعلان‌ها و گردش‌کارهای مجاز.
- احراز هویت امن و بازیابی حساب/رمز عبور.
- ارتباط امن و کنترل‌شده میان کلاینت‌های PC و Android، در صورت نیاز محصول.

در حال حاضر هیچ اپ Android، سرویس Telegram/Email، سامانه حساب کاربری، سرور همگام‌سازی، API عمومی یا جریان بازیابی رمز عبور ساخته یا فعال نمی‌شود. این ثبت صرفاً الزام توسعه‌پذیری معماری و برنامه‌ریزی آینده است.

### 37.2 جداسازی هسته و کلاینت‌ها

- هسته دامنه و منطق تحلیل MT5 نباید به Android، Telegram، Email یا چارچوب رابط کاربری خاص وابسته شود.
- کنترل مستقیم پنجره و تعامل با ترمینال MT5 یک قابلیت desktop/Windows باقی می‌ماند؛ کلاینت Android نباید وانمود کند که کنترل محلی پنجره Windows را مستقیماً انجام می‌دهد. هر کنترل از راه دور احتمالی باید از یک سرویس واسط امن، مجاز و قابل ممیزی عبور کند.
- کلاینت‌ها فقط از قراردادهای نسخه‌بندی‌شده و مرزهای application/API مصوب استفاده می‌کنند؛ منطق محصول نباید در کلاینت‌ها تکثیر شود.
- اتصال‌های خارجی باید adapterهای مستقل، opt-in، دارای حداقل مجوز، ثبت audit و امکان قطع دسترسی داشته باشند. قطع یا خرابی آن‌ها نباید هسته تحلیل و ایمنی را مختل یا دور بزند.
- هیچ credential، token یا رمز عبوری نباید در کلاینت به‌صورت متن آشکار ذخیره شود؛ انتقال باید رمزنگاری‌شده و مدیریت اسرار مبتنی بر پلتفرم باشد.

### 37.3 جایگاه در ساختار درختی هدف — رزرو معماری، بدون ایجاد فایل

این جایگاه‌ها فقط رزرو منطقی برای فاز آینده‌اند؛ تا تصویب فاز مربوطه، پوشه‌ها و packageهای اجرایی آن‌ها ایجاد نمی‌شوند:

```text
MT5-HUMAN-NEXT/
├── src/mt5_human/               # همان هسته canonical بخش 22
│   ├── domain/
│   ├── contracts/
│   ├── ports/
│   ├── application/
│   ├── adapters/
│   │   ├── desktop/             # کنترل محلی MT5 روی Windows/PC
│   │   ├── vision/
│   │   ├── persistence/
│   │   └── integrations/        # FUTURE: Telegram, Email
│   ├── charts/
│   ├── indicators/
│   ├── intelligence/
│   ├── interaction/
│   ├── safety/
│   ├── storage/
│   ├── interface/
│   ├── configuration/
│   └── observability/
├── clients/                     # FUTURE: PC UI و Android app
├── services/                    # FUTURE: secure gateway/sync، فقط در صورت نیاز
├── deployment/                  # FUTURE: Windows installer و Android packaging
└── tests/                       # درخت تست canonical بخش 22
```

این رزرو، جایگزین درخت هدف اصلی بخش 22 نیست و به معنی الزام به ساخت همه این packageها نیست. پیش از ایجاد هر package باید use case واقعی، مالکیت، مرز امنیتی، وابستگی‌ها و تست‌های آن تصویب شود. نام و محل نهایی پوشه‌ها ممکن است در ADR معماری تعیین شود.

### 37.4 دروازه‌های پذیرش فازهای آینده

1. **PC packaging:** نصب/حذف، امضای artifact، به‌روزرسانی امن، rollback، مسیرهای نصب و smoke test روی Windows پشتیبانی‌شده.
2. **Android:** threat model موبایل، چرخه عمر امن، حداقل مجوزها، ذخیره امن اسرار، سازگاری نسخه‌ها و آزمون روی دستگاه/نسخه‌های Android هدف.
3. **Telegram/Email:** opt-in صریح، حداقل scope، مدیریت و چرخش token، جلوگیری از افشای داده نمودار/حساب، audit log، rate limit و قطع اتصال.
4. **Authentication/recovery:** طراحی threat model مستقل، مقاوم در برابر account enumeration، سوءاستفاده از بازیابی، phishing و سرقت session؛ بازیابی نباید صرفاً با ارسال رمز عبور قدیمی انجام شود. از سازوکار امن reset و تأیید مالکیت استفاده شود.
5. **PC–Android connectivity:** احراز هویت متقابل، رمزنگاری انتقال، مجوزدهی per-device، لغو دستگاه، replay protection، نسخه‌بندی پروتکل و رفتار امن هنگام قطع شبکه.
6. هر قابلیت باید با ADR، معیار پذیرش، تست‌های امنیتی و تأیید صریح مالک وارد فاز اجرا شود.

### 37.5 اولویت زمانی و ممنوعیت اجرای زودهنگام

اولویت فعلی تکمیل و ارزیابی هسته هوشمند MT5 روی PC است. قابلیت‌های Android، Telegram، Email، احراز هویت/بازیابی و همگام‌سازی فقط پس از تکمیل و ارزیابی مرحله اصلی و با تصمیم جداگانه وارد برنامه اجرایی می‌شوند. هیچ تاریخ یا مدت قطعی فرض نمی‌شود. ثبت در این سند مجوز ساخت، انتشار، اتصال حساب خارجی یا جمع‌آوری اطلاعات کاربر نیست.

 
---

## 38. تضمین توسعه‌پذیری و جلوگیری از بن‌بست معماری

### 38.1 اصل معماری پایه

- نسخه پایه یک **Modular Monolith** با مرزهای داخلی enforce‌شده است؛ microservice، message broker یا زیرساخت توزیع‌شده صرفاً به‌خاطر توسعه آینده اضافه نمی‌شود.
- هدف، جداسازی منطق دامنه از سیستم‌عامل، UI، پایگاه‌داده، شبکه و ارائه‌دهندگان بیرونی است؛ نه ساخت abstractionهای بی‌مصرف.
- بخش 22 تنها درخت canonical مخزن است. درخت بخش 37 فقط نمای رزرو قابلیت‌های آینده است و نباید با بخش 22 تعارض داشته باشد.
- درخت، تضمین عدم بن‌بست نیست؛ تضمین فقط با پیاده‌سازی واقعی مرزها، آزمون معماری، شواهد مهاجرت و بازبینی تغییرات قابل ادعاست.

### 38.2 قراردادهای توسعه و سازگاری

- هر مرز بین ماژول‌ها باید قرارداد typed و مستند داشته باشد؛ قراردادهای عمومی/بین‌فرایندی versioned و دارای سیاست deprecation هستند.
- تغییر breaking باید نسخه قرارداد را افزایش دهد، migration/compatibility plan داشته باشد و تا پایان پنجره مهاجرت، رفتار سازگاری تعریف‌شده را حفظ کند.
- eventها باید schema version، شناسه correlation، زمان UTC و سیاست retry/idempotency مشخص داشته باشند؛ event bus داخلی به‌خودی‌خود تضمین تحویل یا exactly-once نیست.
- هیچ ماژول نباید به جزئیات خصوصی ماژول دیگر (private class، جدول DB، مسیر فایل یا global state) وابسته شود.
- plugin/extension system عمومی از ابتدا ساخته نمی‌شود؛ قابلیت جدید ابتدا به‌صورت ماژول داخلی و از طریق port/contract افزوده می‌شود. فقط با نیاز واقعی و threat model مستقل، مرز افزونه قابل بررسی است.

### 38.3 جداسازی پلتفرم و کلاینت

- منطق domain، intelligence، drawing/indicator selection و safety باید مستقل از Windows UI و Android UI بماند.
- کنترل مستقیم ترمینال MT5 روی PC در desktop adapter اجرا می‌شود؛ Android فقط client آینده است و کنترل محلی پنجره Windows را مستقیماً انجام نمی‌دهد.
- هر ارتباط Android–PC در آینده از gateway امن، احراز هویت‌شده، مجوزدهی per-device و API/contract نسخه‌بندی‌شده عبور می‌کند؛ اتصال مستقیم client به DB یا desktop internals ممنوع است.
- Telegram و Email فقط adapterهای اختیاری notification/communication هستند؛ نباید مسیر فرمان حساس یا معامله ایجاد کنند.
- نصب‌کننده‌ها و بسته‌بندی هر پلتفرم مستقل از منطق دامنه‌اند و باید release، امضا، rollback و تست سازگاری خود را داشته باشند.

### 38.4 داده، ذخیره‌سازی و مهاجرت

- فقط storage package مالک schema و migration است؛ هیچ ماژول دیگری SQL یا ساختار داخلی جدول‌ها را مصرف نمی‌کند.
- migrationها باید شماره‌گذاری‌شده، قابل آزمون روی نسخه‌های واقعی پشتیبانی‌شده، دارای backup/restore plan و سیاست rollback یا forward-recovery باشند.
- فرمت export و evidence باید schema version و provenance داشته باشد؛ تغییر فرمت بدون مهاجرت/نسخه‌بندی ممنوع است.
- credentialها و tokenها در storage عمومی پروژه یا evidence/log ذخیره نمی‌شوند؛ secret store مخصوص پلتفرم/سرویس آینده لازم است.
- حذف یا تغییر داده باید retention، auditability، privacy و بازیابی را رعایت کند.

### 38.5 آزمون‌های ضدبن‌بست معماری

پیش از پذیرش هر قابلیت جدید، این موارد باید در CI و بازبینی معماری enforce شوند:

1. import-linter/architecture tests برای جهت وابستگی و منع cycle.
2. contract tests برای هر port و adapter و client contract.
3. تست مستقل ثابت‌ماندن domain/application هنگام تعویض adapter یا UI.
4. migration tests از نسخه قبلی پایگاه‌داده به نسخه جدید و سناریوهای خرابی/بازیابی.
5. compatibility tests برای نسخه‌های پشتیبانی‌شده قراردادها و schemaها.
6. security tests برای authentication، gateway، integration tokens و revocation پیش از فعال‌سازی آن قابلیت‌ها.
7. packaging/install/uninstall/upgrade/rollback smoke tests برای هر پلتفرم.
8. end-to-end tests که ثابت کنند افزودن client یا integration محدودیت‌های safety را دور نمی‌زند.
9. dependency graph و تغییرات coupling در هر PR بررسی شوند؛ افزایش coupling باید توجیه و تأیید شود.

### 38.6 شرایطی که تغییر معماری مجاز است

ساختار ثابت و غیرقابل تغییر نیست. اگر نیاز واقعی یا شواهد نشان دهد مرز فعلی مانع است، تغییر فقط از طریق ADR انجام می‌شود: مسئله و شواهد، گزینه‌ها، هزینه مهاجرت، اثر بر سازگاری، ریسک امنیتی، برنامه rollback و تست‌های پذیرش باید ثبت شوند. هدف جلوگیری از بازنویسی گسترده و تغییرات بی‌دلیل است، نه ممنوع‌کردن تکامل معماری.

### 38.7 معیار ادعای توسعه‌پذیری

تا وقتی موارد زیر در کد و CI اثبات نشده‌اند، عبارت «معماری آماده Android/Telegram/Email/Authentication» یا «بدون نیاز به بازنویسی» مجاز نیست:
- مرزهای domain/application/contracts/ports/adapters واقعاً پیاده و import rules enforce شده باشند؛
- یک adapter آزمایشی قابل تعویض بدون تغییر domain/application باشد؛
- contract و schema versioning و migration tests وجود داشته باشد؛
- threat model و security gate برای اتصال‌های بیرونی تصویب شده باشد؛
- تست‌های architecture و compatibility در CI سبز و قابل بازتولید باشند.

تا آن زمان عبارت دقیق فقط این است: «مسیر توسعه‌پذیری در طراحی پیش‌بینی شده؛ هنوز با کد و آزمون اثبات نشده است».

## 39. سیاست دائمی حداقل وابستگی و اجرای بدون فراموشی نقشه پروژه

### 39.1 اصل حاکم

تمام طراحی، انتقال کد، پیاده‌سازی قابلیت، اصلاح، بازآرایی و انتشار MT5-HUMAN-NEXT باید با این سند، درخت معماری بخش 22، نگاشت مبدأ بخش 23، کاتالوگ قابلیت‌ها و مراحل بخش 24 و دروازه‌های پذیرش مرتبط انجام شود. این سند مرجع کنترل پروژه است؛ اما متن سند به‌تنهایی اثبات اجرای قابلیت نیست. وضعیت هر الزام باید با کد، تست و شواهد قابل ردیابی اثبات شود.

اصل وابستگی پروژه «کمترین وابستگی لازم، نه کمترین وابستگی به هر قیمت» است. کیفیت، ایمنی، قابلیت نگهداری، عملکرد و پوشش محصول نباید برای کاهش تعداد packageها تضعیف شوند. هیچ کتابخانه، فریم‌ورک، سرویس، معماری توزیع‌شده یا سامانه افزونه‌ای صرفاً به دلیل محبوبیت، جدیدبودن یا پیش‌بینی نیاز آینده اجباری نمی‌شود.

### 39.2 ترتیب تصمیم‌گیری برای هر نیاز فنی

برای هر قابلیت یا مسئله فنی، ترتیب بررسی زیر الزامی است:

1. آیا نیاز با قابلیت‌های استاندارد نسخه‌های پشتیبانی‌شده Python قابل حل است؟
2. آیا زیرساخت یا API سیستم‌عامل/MT5 که در محدوده مجاز محصول قرار دارد، آن را بدون dependency جدید فراهم می‌کند؟
3. آیا یکی از dependencyهای موجود پروژه، با استفاده محدود و ایمن، نیاز را پوشش می‌دهد؟
4. اگر موارد بالا کافی نیستند، آیا افزودن یک dependency مستقل و کوچک، از پیاده‌سازی داخلی امن‌تر و کم‌هزینه‌تر است؟
5. آیا راه‌حل پیشنهادی در برابر گزینه‌های جایگزین از نظر امنیت، صحت، نگهداری، مجوز، سازگاری، عملکرد و هزینه عملیاتی توجیه دارد؟

استفاده از کتابخانه استاندارد نیز باید از نظر پیچیدگی و تناسب بررسی شود؛ «بدون dependency خارجی» به‌خودی‌خود امتیاز کیفیت محسوب نمی‌شود. بازنویسی داخلی قابلیتی که یک dependency بالغ و امن به‌درستی فراهم می‌کند، بدون دلیل مستند مجاز نیست.

### 39.3 دروازه تصویب dependency جدید یا ارتقای عمده

هر dependency جدید، حذف dependency موجود یا تغییر عمده نسخه باید پیش از ادغام، در PR ثبت و بررسی شود. ثبت حداقل شامل موارد زیر است:

- نیاز و قابلیت/شناسه CAP یا مسئله‌ای که dependency حل می‌کند؛
- دلیل ناکافی‌بودن امکانات استاندارد یا dependencyهای موجود؛
- گزینه‌های بررسی‌شده و علت رد هر جایگزین معقول؛
- محدوده استفاده و ماژول مالک؛ dependency فقط از مرز مجاز معماری وارد شود؛
- نسخه و دامنه سازگاری Python/سیستم‌عامل، وابستگی‌های transitive و نیازمندی‌های native؛
- مجوز، منشأ بسته، وضعیت نگهداری، سابقه آسیب‌پذیری و ریسک زنجیره تأمین؛
- اثر بر اندازه نصب، زمان اجرا، منابع، سطح حمله و پایداری؛
- رفتار سیستم در نبود، خرابی یا ناسازگاری dependency؛
- روش تست، به‌روزرسانی، حذف یا جایگزینی و مالک پیگیری.

dependency باید در گروه درست قرار گیرد: runtime، optional extra، development/test یا tooling. ابزار توسعه و تست نباید بدون ضرورت وارد نصب runtime کاربر شود. قابلیت اختیاری باید تا حد امکان به‌صورت optional extra یا adapter جداگانه ارائه شود و نبود آن نباید هسته را از کار بیندازد، مگر آنکه آن قابلیت صریحاً برای اجرای همان حالت ضروری باشد.

### 39.4 ممنوعیت‌ها و کنترل‌های حداقل‌سازی

- افزودن dependency تکراری برای قابلیتی که dependency موجود به‌طور کافی فراهم می‌کند ممنوع است.
- وابستگی مستقیم ماژول‌های داخلی به جزئیات پیاده‌سازی یکدیگر، دورزدن portها و چرخه وابستگی ممنوع است.
- dependency صرفاً برای احتمال نیاز آینده اضافه نمی‌شود؛ نیاز آینده ابتدا در roadmap ثبت می‌شود و هنگام ورود به فاز اجرا دوباره ارزیابی خواهد شد.
- استفاده از microservice، message broker، container orchestration، plugin framework یا سرویس ابری بدون نیاز عملیاتی اثبات‌شده ممنوع است.
- نصب یا اجرای اختیاری یک قابلیت نباید به‌طور پنهان، کل محصول یا قابلیت‌های نامرتبط را به آن وابسته کند.
- خطای dependency، نبود executable یا قابلیت native نباید با fallback خاموش، گزارش موفقیت کاذب یا نادیده‌گرفتن خطا پنهان شود؛ رفتار باید صریح، قابل مشاهده و متناسب با سطح ایمنی باشد.
- برای کاهش dependency، تست، کنترل امنیتی، صحت داده، قابلیت محصول یا الزام ایمنی حذف، skip یا ضعیف نمی‌شود.
- lockfile باید با metadata پروژه همگام و نصب قابل‌بازتولید باشد؛ به‌روزرسانی dependency بدون شواهد تست ماتریس پشتیبانی پذیرفته نیست.

### 39.5 نقشه اجرایی و جلوگیری از فراموش‌شدن نیازها

هر PR و هر واحد کاری باید پیش از شروع و در زمان تکمیل به موارد زیر متصل شود:

1. شناسه نیاز یا CAP و بخش دقیق این سند؛
2. مرحله نقشه راه و پیش‌نیازهای آن؛
3. فایل‌ها/ماژول‌های مبدأ و مقصد و مالکیت آن‌ها، در صورت انتقال؛
4. قراردادها، portها، رویدادها و جهت وابستگی‌های تحت تأثیر؛
5. dependencyهای موجود/جدید/حذف‌شده و دلیل هر تغییر؛
6. معیار پذیرش قابل آزمون و تست‌های متناظر؛
7. خطرات، محدودیت‌ها، رفتار شکست و اثر بر قابلیت‌های قبلی؛
8. شواهد اجرا، نتیجه CI، commit SHA و وضعیت نهایی.

برای هر CAP یا الزام، وضعیت فقط یکی از این مقادیر است: NOT STARTED، IN PROGRESS، PASS، FAIL، BLOCKED یا DEFERRED. مقدار DEFERRED باید دلیل، مالک تصمیم، وابستگی/پیش‌نیاز و شرط ورود مجدد داشته باشد. مورد FAIL یا BLOCKED نباید PASS گزارش شود. هیچ الزام ثبت‌شده‌ای با حذف از فهرست، خاموش‌کردن تست، کاهش assertion، تغییر نام یا انتقال بی‌صدا از نقشه خارج نمی‌شود.

پیش از شروع هر مرحله باید پیش‌نیازها و خروجی مورد انتظار آن مرحله بررسی شود. پایان مرحله مستلزم تطبیق مجدد با کاتالوگ CAP، تست‌های پذیرش، معماری، امنیت، مستندات و وضعیت dependencyها است. مرحله بعد تا تعیین تکلیف موارد مسدودکننده و الزامات ایمنی شروع نمی‌شود. موارد غیرایمنی فقط با ثبت ریسک و تأیید صریح مالک می‌توانند طبق سیاست بخش 28 به تعویق بیفتند.

### 39.6 چک‌لیست اجباری هر PR

- [ ] نیاز، CAP، بخش سند و مرحله roadmap مشخص‌اند.
- [ ] محدوده تغییر با مالکیت فایل‌ها و معماری مقصد سازگار است.
- [ ] import/dependency graph و جهت وابستگی نقض نشده‌اند.
- [ ] dependency جدید/تغییریافته طبق بخش 39.3 توجیه و بررسی شده است؛ اگر تغییری نیست، همین موضوع صریحاً ثبت شده است.
- [ ] تست‌های جدید رفتار واقعی را می‌سنجند و تست موجود تضعیف یا بی‌صدا غیرفعال نشده است.
- [ ] تست‌های unit، contract، integration، safety، security و platform متناسب با تغییر اجرا شده‌اند.
- [ ] Ruff، type checking، build/package و نصب از lockfile متناسب با ماتریس پشتیبانی موفق‌اند.
- [ ] مستندات، config، schema و migrationهای مرتبط همگام‌اند.
- [ ] خطا، نبود dependency و شرایط عدم قطعیت رفتار fail-closed مناسب دارند.
- [ ] شواهد CI، SHA، محدودیت‌ها و وضعیت CAP ثبت شده‌اند.
- [ ] بازبینی مستقل متناسب با ریسک انجام شده است.

### 39.7 اصل نهایی تصمیم

معیار موفقیت «کمترین تعداد dependency» یا «بیشترین تعداد ابزار مدرن» نیست؛ معیار، تحقق کامل نیازهای مصوب با کمترین پیچیدگی و وابستگی قابل دفاع، مرزهای معماری روشن، امنیت و قابلیت اثبات است. هیچ قابلیت مصوبی برای رسیدن به این هدف حذف نمی‌شود و هیچ dependency غیرضروری به پروژه تحمیل نمی‌شود. هر استثنا باید پیش از اجرا مستند، محدود و قابل بازبینی باشد.

## 40. نقشه جامع، اولویت‌بندی و ترتیب الزام‌آور پیاده‌سازی محصول

### 40.1 هدف و جایگاه این نقشه

این بخش برنامه مرجع اجرای MT5-HUMAN-NEXT از ممیزی مبدأ تا تکمیل و ارزیابی نسخه اصلی است. این نقشه باید در تمام گفت‌وگوها، واحدهای کاری، انتقال کد، issueها و PRها مبنای تعیین «وضعیت فعلی، پیش‌نیازها و گام بعدی» باشد. بخش‌های 22 تا 39 مشخصات معماری، قابلیت، کیفیت، ایمنی و حاکمیت را تعریف می‌کنند؛ بخش 40 ترتیب اجرای آن‌ها را به یک برنامه قابل پیگیری تبدیل می‌کند.

این نقشه یک ترتیب مبتنی بر وابستگی است، نه دستور ساخت کورکورانه همه پوشه‌ها یا فایل‌ها. ابتدا مرزها و پیش‌نیازهای واقعی تثبیت می‌شوند، سپس قابلیت‌ها به‌صورت vertical slice قابل اجرا تکمیل می‌شوند. هر مرحله فقط پس از عبور از دروازه پذیرش خودش بسته می‌شود. در صورت کشف وابستگی واقعی جدید، ترتیب فقط با ثبت شواهد و تصمیم معماری مستند قابل تغییر است؛ هیچ الزام یا قابلیت مصوبی به‌خاطر تغییر ترتیب حذف نمی‌شود.

**اولویت محصول:** تکمیل هسته بصری MT5 روی Windows/PC. Android، Telegram، Email، احراز هویت/بازیابی و معامله خودکار در این برنامه اجرایی فعلی نیستند و طبق بخش‌های 36 و 37 فقط پس از تکمیل و ارزیابی مستقل هسته، با مجوز جداگانه بررسی می‌شوند.

### 40.2 قواعد اولویت و ترتیب

- **P0 — مانع/پایه اجباری:** ایمنی، هویت و اعتبار شواهد، قراردادها، زیرساخت لازم، قابلیت‌های پایه و هر پیش‌نیازی که نبود آن ادامه امن را ناممکن می‌کند.
- **P1 — قابلیت اصلی محصول:** پایش، ادراک نمودار، تشخیص وضعیت، انتخاب ابزار، رسم/اندیکاتور، تعامل مجاز، verification و استمرار عملیاتی.
- **P2 — تکمیل و سخت‌سازی:** پوشش ابزارهای پیشرفته، بهینه‌سازی، بسته‌بندی، پشتیبانی عملیاتی و بهبودهای غیرمسدودکننده پس از تکمیل قابلیت اصلی.
- **FUTURE — خارج از فاز فعلی:** کلاینت Android، ارتباطات Telegram/Email، gateway، هویت و بازیابی، و هر نوع معامله خودکار.

ترتیب اجرای مراحل بر اساس این قواعد است:
1. وابستگی فنی و ایمنی بر سهولت یا جذابیت قابلیت مقدم است.
2. تست، امنیت، observability و مستندسازی از ابتدای کار و همراه هر قابلیت ساخته می‌شوند؛ به انتهای پروژه موکول نمی‌شوند.
3. هر قابلیت باید ابتدا حداقل مسیر عمودی قابل استفاده و قابل آزمون خود را تکمیل کند؛ سپس دامنه آن توسعه می‌یابد.
4. کارهای مستقل فقط وقتی موازی می‌شوند که قرارداد، مالکیت فایل و مرز وابستگی تثبیت شده باشد؛ تغییر هم‌زمان در قرارداد مشترک بدون هماهنگی ممنوع است.
5. ترتیب عددی زیر ترتیب پیش‌فرض عبور از دروازه‌هاست. زیرکارهای مستقل در یک مرحله می‌توانند موازی باشند، اما دروازه‌های ایمنی و پیش‌نیازها قابل دورزدن نیستند.

### 40.3 نقشه مراحل از ابتدا تا انتهای فاز اصلی

| مرحله | اولویت | دامنه و خروجی لازم | پیش‌نیاز/دروازه عبور |
|---|---|---|---|
| PH-00 — تثبیت خط پایه و ممیزی مبدأ | P0 | ثبت commit و tree مبدأ؛ inventory همه فایل‌های محصول، تست، config، workflow و dependency؛ ممیزی محتوای فایل‌ها، import graph، رفتار واقعی، تست‌های فعال/skip و شواهد CI؛ ثبت شکاف‌ها و نگاشت مقصد | خط پایه immutable و قابل بازتولید؛ هیچ فایل یا تست ناشناخته/بی‌تکلیف باقی نماند؛ موارد نامعلوم صریحاً ثبت شوند |
| PH-01 — تعریف نیاز، قرارداد و برنامه تحویل | P0 | تثبیت CAPها، شناسه نیازها، محدودیت‌های محصول، معیارهای پذیرش، threat model اولیه، test strategy، ماتریس پشتیبانی و نقشه PR/مرحله | هر الزام به CAP/بخش سند و معیار قابل آزمون متصل باشد؛ تضادهای سند/مبدأ تعیین تکلیف شوند |
| PH-02 — ابزار ساخت و کیفیت قابل تکرار | P0 | pyproject، uv و lockfile، نسخه Python مصوب، Ruff، type checker، test runner، build/package، CI پایه و گزارش‌های قابل ردیابی | نصب از محیط پاک، lockfile sync، lint/type/test/build موفق؛ تست‌ها واقعاً اجرا شوند و skipها توجیه‌شده باشند |
| PH-03 — هسته معماری و قراردادها | P0 | فقط ماژول‌های موردنیاز: domain models/policies، contracts، ports، error model، event schema، composition root و architecture tests؛ ثبت ADR برای تصمیم‌های اثرگذار | dependency direction و منع cycle در CI enforce شود؛ domain از OS/UI/DB/network مستقل بماند؛ contract tests پایه سبز |
| PH-04 — پیکربندی، ایمنی و lifecycle | P0 | تنظیمات schema-validated و immutable، safety deny-first، allowlist، human approval contract، lifecycle، cancellation، timeout، cleanup و مدیریت خطا | invariantهای automated_order_execution=false و human_confirmation_required=true در تمام مسیرها enforce شوند؛ تست منفی برای مسیر سفارش و action ناشناخته سبز باشد |
| PH-05 — storage و شواهد پایه | P0 | schema نسخه‌دار، migration، transaction، repository contracts، hash/provenance، UTC-aware time، retention، backup/restore و سیاست داده حساس | تست migration از نسخه واقعی قبلی، transaction failure، integrity و recovery؛ ثبت شواهد اتمیک یا سیاست صریح جبران partial failure |
| PH-06 — اتصال desktop و هویت MT5 | P0 | process launcher/identity، executable validation، PID/HWND/title، window state، focus/restore، DPI و مدیریت تفاوت‌های Windows | فقط ترمینال هدف تأیید شود؛ پنجره مشابه/هویت نامعلوم رد شود؛ تست واقعی Windows و سناریوهای focus loss موفق |
| PH-07 — capture و پایش پیوسته | P0/P1 | capture adapter، screenshot metadata، timestamp، bounded frame buffer، duplicate detection، backpressure، rate control، cancellation و shutdown | فریم تازه و معتبر با هویت منبع ثبت شود؛ تغییر واقعی تصویر حذف نشود؛ عدم رشد نامحدود حافظه و توقف تمیز اثبات شود |
| PH-08 — پردازش تصویر و OCR قابل اتکا | P1 | preprocessing، OCR adapter، زبان/engine/version، bounding boxes، confidence، chart region و quality assessment؛ مدیریت نبود یا خرابی OCR engine | تست با fixture واقعی و موارد دشوار؛ کیفیت و confidence قابل سنجش؛ OCR نامطمئن مجوز action ایجاد نکند |
| PH-09 — هویت نمودار، viewport و مختصات | P1 | symbol/timeframe، chart area، axis/scale، viewport، DPI transform، screen-to-chart mapping، invalidation پس از تغییرات و uncertainty model | نگاشت مختصات فقط با anchor و شواهد معتبر؛ تست zoom/scroll/resize/DPI/symbol/timeframe؛ مختصات stale رد شود |
| PH-10 — ادراک و طبقه‌بندی وضعیت نمودار | P1 | استخراج ساختار قابل مشاهده کندل/سویینگ/محدوده، trend/range/breakout/pullback/compression/volatility/choppy/ambiguous، confidence مجزا و abstention | ارزیابی روی مجموعه شواهد برچسب‌خورده و سناریوهای out-of-distribution؛ false confidence کنترل شود؛ خروجی صرفاً توصیفی باشد |
| PH-11 — catalog و انتخاب ابزار/اندیکاتور | P1 | inventory ابزارهای موجود در build واقعی MT5؛ typed catalog، قابلیت/پارامتر/anchor/visibility/limitations، policy انتخاب کمینه ابزار و انتخاب اندیکاتور مناسب | پوشش catalog با UI واقعی build اثبات شود؛ انتخاب با دلیل و confidence ثبت شود؛ انتخاب ابزار ناموجود یا ناسازگار ممنوع |
| PH-12 — geometry، drawing و object lifecycle | P1 | ابزارهای پایه خطوط/محدوده و سپس کانال‌ها، Fibonacci و ابزارهای پیشرفته؛ anchor mapping، create/select/edit/delete، object identity/ownership، style و timeframe visibility | ابتدا ابزارهای P0/P1 و سپس P2؛ هر رسم با screenshot قبل/بعد و postcondition بررسی شود؛ حذف فقط برای اشیای متعلق به سیستم و با هویت معتبر |
| PH-13 — indicator lifecycle | P1 | catalog، انتخاب، افزودن، پارامترگذاری، تشخیص پنجره، تغییر تنظیمات، حذف، visibility و verify اندیکاتورهای بومی MT5 | تست روی build واقعی؛ عدم افزودن خودکار بی‌دلیل؛ تداخل viewport و clutter کنترل شود؛ اندیکاتور نامطمئن انتخاب نشود |
| PH-14 — planning و اجرای تعامل مجاز | P1 | تبدیل intent تایپ‌شده به action محدود، authorization منقضی‌شونده و مقید به target/state، mouse/keyboard adapter، اجرای تک‌عملی و stop control | safety guard قبل از هر input؛ human approval معتبر؛ هیچ macro آزاد یا مسیر سفارش وجود نداشته باشد؛ هر action با capture تازه verify شود |
| PH-15 — زنجیره end-to-end و پایش عملیاتی | P1 | اتصال capture تا perception، plan، authorization، action، verification، persistence، monitoring، recovery، UI/panels و diagnostics | سناریوهای واقعی طولانی، crash، timeout، disconnect، focus loss و DB failure؛ evidence قابل بازسازی؛ هیچ success بدون postcondition معتبر |
| PH-16 — تکمیل پوشش ابزارها و بهبود کیفیت | P2 | توسعه ابزارهای پیشرفته drawing/indicator، پوشش timeframeها و حالت‌های دشوار، کاهش خطا، benchmark و usability بر اساس شواهد | قابلیت پایه پایدار و معیارهای پذیرش P1 سبز؛ اولویت هر ابزار بر اساس نیاز واقعی و catalog build |
| PH-17 — سخت‌سازی نهایی و انتشار PC | P0 release gate | تست کامل، security review، threat model نهایی، dependency/supply-chain scan، performance/resource tests، installer/package، upgrade/rollback، backup/restore، docs و operational readiness | تمام CAPهای فاز اصلی PASS یا استثنای غیرایمنی با تأیید صریح مالک؛ هیچ مورد safety/security بحرانی باز نماند؛ release evidence کامل |
| PH-18 — ارزیابی پس از تکمیل | P0 release gate | ارزیابی مستقل عملکرد در MT5 واقعی، محدودیت‌ها، false positives/negatives، پایداری، قابلیت استفاده، امنیت و تصمیم درباره roadmap بعدی | گزارش ارزیابی مبتنی بر داده و تصمیم صریح مالک؛ تنها پس از این مرحله، بررسی جداگانه فازهای FUTURE مجاز است |

این جدول ترتیب کلان است. هر مرحله باید به taskهای کوچک، PRهای محدود و تست‌های قابل تکرار شکسته شود. یک مرحله ممکن است چند PR داشته باشد؛ یک PR نباید چند مرحله مستقل را بدون دلیل روشن و کنترل ریسک درهم ادغام کند.

### 40.4 ترتیب داخلی طراحی و کدنویسی هر قابلیت

برای هر قابلیت، این ترتیب الزامی است؛ کدنویسی مستقیم پیش از روشن‌شدن قرارداد و معیار پذیرش ممنوع است:

1. **Requirement:** نیاز کاربر، مسئله، دامنه و موارد خارج از دامنه.
2. **Evidence and constraints:** شواهد مبدأ/MT5 واقعی، محدودیت platform/build و unknownها.
3. **Acceptance criteria:** رفتار قابل مشاهده و قابل آزمون، حالت موفق، خطا و عدم قطعیت.
4. **Dependency decision:** امکانات استاندارد، dependency موجود، گزینه جدید و دلیل انتخاب؛ مطابق بخش 39.
5. **Architecture boundary:** مالکیت ماژول، ورودی/خروجی، contract/port، جهت وابستگی و data ownership.
6. **Threat/failure analysis:** misuse cases، خطاهای محیطی، timeout، concurrency، recovery و fail-closed.
7. **Test design:** ابتدا تست‌های قرارداد و رفتار، fixture و تست منفی؛ تست نباید صرفاً پیاده‌سازی را تأیید کند.
8. **Implementation:** کوچک، typed، قابل مشاهده، بدون placeholder و بدون abstraction بی‌مصرف.
9. **Verification:** unit/property/contract/integration/platform/end-to-end متناسب با ریسک.
10. **Review and evidence:** بازبینی مستقل، CI، diff، dependency graph، SHA و مستندات.
11. **Checkpoint decision:** PASS، FAIL، BLOCKED یا DEFERRED با دلیل و مالک؛ سپس تعیین گام بعد.

### 40.5 طراحی سطح کد و تحویل هر ماژول

پیش از شروع کدنویسی یک ماژول، یک design note کوتاه و دقیق باید ثبت شود که حداقل شامل این موارد باشد:

- مسئولیت یکتا و مواردی که صریحاً مسئول آن ماژول نیست؛
- مصرف‌کنندگان و وابستگی‌های مجاز/غیرمجاز؛
- public API و قراردادهای typed؛
- مدل داده، invariants و مالکیت state؛
- خطاهای دامنه‌ای و زیرساختی و نحوه انتقال آن‌ها؛
- lifecycle، thread/process boundary، cancellation و resource ownership در صورت ارتباط؛
- security/privacy و logging بدون افشای secrets؛
- تست‌های لازم و معیارهای پذیرش؛
- dependencyهای runtime/optional/dev و دلیل هرکدام؛
- روش migration و compatibility در صورت تغییر داده یا قرارداد.

نام فایل، کلاس، تابع یا package فقط وقتی ایجاد می‌شود که مسئولیت واقعی و مصرف‌کننده روشن داشته باشد. سند ساختار هدف مجوز ساخت همه مسیرها، کلاس‌های generic، base classهای بی‌مصرف یا plugin framework نیست. امضای API باید از نیاز واقعی و قرارداد مصوب استخراج شود؛ نه از حدس درباره قابلیت‌های آینده.

### 40.6 ماتریس ردیابی الزام تا کد و تست

برای هر الزام مصوب باید یک ردیف قابل ردیابی در manifest پروژه وجود داشته باشد. حداقل ستون‌ها:

| فیلد | معنای الزامی |
|---|---|
| Requirement/CAP ID | شناسه پایدار نیاز |
| Source | بخش سند، تصمیم کاربر یا شاهد مبدأ |
| Priority/Phase | اولویت و مرحله اجرایی |
| Prerequisites | شناسه پیش‌نیازهای واقعی |
| Destination | ماژول و فایل مالک |
| Contract/Port | مرز و قرارداد مرتبط |
| Dependencies | runtime/optional/dev و دلیل |
| Test IDs | تست‌های مثبت، منفی و مرزی |
| Evidence | CI run، log/test artifact و محیط |
| Status | NOT STARTED / IN PROGRESS / PASS / FAIL / BLOCKED / DEFERRED |
| Commit/PR | SHA و PR اثبات‌کننده |
| Residual risk | محدودیت یا ریسک باز، مالک و موعد بازبینی |

یک CAP فقط زمانی PASS است که معیارهای تمام‌شده آن با تست و شواهد محیط مناسب اثبات شده باشند. وجود فایل، کلاس، نام تابع، تست صرفاً mock شده یا CI سبز روی محیط نامرتبط به‌تنهایی اثبات قابلیت runtime نیست. برای قابلیت‌های وابسته به MT5، تست واقعی روی build پشتیبانی‌شده و شواهد تصویری/عملیاتی لازم است.

### 40.7 دروازه‌های عبور و قواعد توقف

هر Checkpoint حداقل این کنترل‌ها را دارد:

- همه تست‌های الزامی همان مرحله اجرا و نتیجه واقعی ثبت شده‌اند؛ تست قرمز با skip، xfail، حذف assertion یا کاهش دامنه سبز نمی‌شود.
- تست‌های مرتبط قبلی regression نداده‌اند.
- Ruff، type checking، build و dependency lock در دامنه تغییر موفق‌اند.
- architecture/import rules و dependency direction سالم‌اند.
- safety/security/privacy و رفتار failure بررسی شده‌اند.
- قراردادها، config، schema، migration و docs همگام‌اند.
- شواهد محیط واقعی برای قابلیت‌های platform-dependent موجود است.
- diff فقط شامل scope مجاز است و commit/PR قابل ردیابی است.

**توقف اجباری:** هر نقص ایمنی، مسیر سفارش، هویت نامعلوم پنجره، شواهد stale، bypass مجوز، فساد داده، dependency compromise یا تست اجباری قرمز، مرحله وابسته را متوقف می‌کند. هیچ مرحله‌ای با فرض «بعداً درست می‌شود» از دروازه عبور نمی‌کند.

### 40.8 موازی‌سازی، تغییر ترتیب و مدیریت پیش‌نیاز

- کارهای مستقل مانند توسعه fixture، مستندات، برخی تست‌های pure-domain و ارزیابی dependency می‌توانند موازی شوند، مشروط به قرارداد پایدار و مالک مشخص.
- کارهایی که یک schema، public contract، migration یا فایل مشترک را تغییر می‌دهند باید مالک واحد یا ترتیب ادغام کنترل‌شده داشته باشند.
- مراحل وابسته به MT5 واقعی، Windows، OCR engine یا build مشخص را نمی‌توان صرفاً با mock سبز اعلام کرد.
- تغییر ترتیب مراحل نیازمند ثبت علت، شواهد dependency، اثر بر ریسک، CAPهای متأثر و تأیید مالک در ADR یا تصمیم تغییر است.
- اگر پیش‌نیاز جدید کشف شود، ابتدا به نقشه اضافه و وضعیت CAPهای وابسته بازبینی می‌شود؛ پیاده‌سازی پنهانی یا دورزدن پیش‌نیاز ممنوع است.

### 40.9 مدیریت موارد P2 و FUTURE

P2 به معنی حذف یا بی‌اهمیت بودن نیست؛ یعنی قابلیت پس از تکمیل پایدار هسته P1 و بر اساس ارزش/ریسک/شواهد اولویت‌بندی می‌شود. هر مورد P2 باید در roadmap باقی بماند و تا زمان اجرا وضعیت DEFERRED با شرط ورود داشته باشد.

FUTUREها وارد backlog اجرایی فاز فعلی نمی‌شوند و dependency یا package صرفاً برای آن‌ها اضافه نمی‌شود. فعال‌سازی هرکدام نیازمند تصمیم جداگانه، threat model، ADR، بودجه تست، معیار پذیرش و مجوز صریح مالک است. معامله خودکار به‌طور ویژه از تعامل بصری فعلی جدا می‌ماند و هرگز با تغییر config یا افزودن dependency فعال نمی‌شود.

### 40.10 معیار تکمیل کل نقشه فاز اصلی

فاز اصلی فقط وقتی COMPLETE اعلام می‌شود که:

1. تمام CAPهای داخل دامنه فعلی دارای وضعیت PASS و شواهد قابل بازبینی باشند؛
2. هیچ الزام P0/P1، تست اجباری، نقص ایمنی/امنیتی بحرانی یا مسیر ممنوع حل‌نشده باقی نمانده باشد؛
3. پوشش واقعی ابزارها و اندیکاتورهای وعده‌داده‌شده با catalog و build هدف تطبیق داده شده باشد؛
4. زنجیره end-to-end روی MT5 واقعی و Windows پشتیبانی‌شده پایدار و قابل تکرار باشد؛
5. پایداری طولانی‌مدت، resource cleanup، cancellation، recovery، backup/restore و عملکرد سنجیده شده باشد؛
6. dependency inventory، مجوزها، lockfile، build، نصب، ارتقا و rollback ممیزی شده باشند؛
7. مستندات عملیاتی، محدودیت‌ها، راه‌اندازی، عیب‌یابی و شواهد انتشار کامل باشند؛
8. ارزیابی مستقل و تصمیم نهایی مالک ثبت شده باشد.

عبارت «کامل» فقط برای دامنه مصوب و آزموده‌شده مجاز است؛ پوشش نامحدود همه نسخه‌های MT5، همه نمودارها یا همه شرایط بازار بدون شواهد ادعا نمی‌شود.

### 40.11 وضعیت شروع و گزارش پیشرفت

در ابتدای هر واحد کاری، گزارش باید شامل این پنج مورد باشد: مرحله فعلی، آخرین Checkpoint PASS، کار باز همان مرحله، مانع/ریسک و گام بعدی مجاز. در پایان کار نیز وضعیت CAPها، تست‌ها، dependency delta، commit/PR و شواهد ثبت شود.

تا وقتی ممیزی تازه مخزن مبدأ و اختلاف snapshot/HEAD انجام نشده، PH-00 وضعیت شروع قطعی دارد و هیچ ترتیب انتقال فایل یا ادعای تکمیل کد بر اساس inventory قدیمی مجاز نیست. پس از PH-00، ترتیب اجرای مراحل با dependency graph واقعی و تصمیم‌های ثبت‌شده تثبیت می‌شود.
