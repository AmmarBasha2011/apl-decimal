# مكتبة decimal للغة APL

كلمات عربية إضافية للغة APL (decimal).

## التثبيت

```
عمار مكتبة تحميل decimal
```

أو من داخل مشروعك:

```apl
استورد decimal
```

## الاستخدام

المكتبة مكتوبة بـ Python القياسي بس، مفيش أي حزمة خارجية.

## الكلمات اللي بتضيفها

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `عشري_دقيق` | `decimal.Decimal` | دالة |
| `سياق_العشري` | `decimal.getcontext` | دالة |
| `سياق_محلي` | `decimal.localcontext` | دالة |
| `اجمع_عشري` | `_apl_decimal_add` | دالة |
| `اطرح_عشري` | `_apl_decimal_sub` | دالة |
| `اضرب_عشري` | `_apl_decimal_mul` | دالة |
| `اقسم_عشري` | `_apl_decimal_div` | دالة |
| `اقسم_باقي_عشري` | `_apl_decimal_mod` | دالة |
| `اس_عشري` | `_apl_decimal_pow` | دالة |
| `جذر_عشري` | `_apl_decimal_sqrt` | دالة |
| `مقارنة_عشري` | `_apl_decimal_cmp` | دالة |
| `نسخ_عشري` | `_apl_decimal_copy` | دالة |
| `قرّب_عشري` | `_apl_decimal_quantize` | دالة |
| `بدقة_عشري` | `_apl_decimal_fma` | دالة |
| `نقطة_عشرية` | `decimal.getcontext().prec` | ثابت |
| `اقرب_لأسفل` | `decimal.ROUND_DOWN` | ثابت |
| `اقرب_لأعلى` | `decimal.ROUND_UP` | ثابت |
| `اقرب_منتصف` | `decimal.ROUND_HALF_UP` | ثابت |
| `اقرب_سقف` | `decimal.ROUND_CEILING` | ثابت |
| `اقرب_أرض` | `decimal.ROUND_FLOOR` | ثابت |
| `أقصى_دقة` | `decimal.MAX_PREC` | ثابت |
| `من_نص_عشري` | `decimal.Decimal` | دالة |

## الملفات

- `apl-library.json` — إعدادات المكتبة اللي مدير الحزم بيقراها.
- `decimal_funcs.py` — كود المكتبة.
- `LICENSE` — رخصة PSF-2.0 زي APL وبايثون.

## الرخصة

كود الربط والكلمات العربية هنا ملك APL ومترخّص PSF-2.0، زي APL وبايثون.

المكتبة بتستدعي وحدات من مكتبة Python القياسية، والحقوق هناك لمؤسسة Python وبرخصة PSF.
