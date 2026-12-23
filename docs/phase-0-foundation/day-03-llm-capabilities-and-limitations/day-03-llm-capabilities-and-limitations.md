---
title: "LLM Capabilities and Limitations"
day: 3
phase: 0
module: "0.1 - AI and LLM Foundations"
status: "In Progress"
date: 2026-12-04
language: "Persian (technical terms and code in English)"
stack:
  - "C#"
  - ".NET 10"
  - "ASP.NET Core"
  - "Microsoft Semantic Kernel 1.82.0 (not required by examples in this lesson)"
prerequisites:
  - "Day 02 - Understanding Large Language Models"
---

# ‏Day 03 — LLM Capabilities and Limitations

## 1. اطلاعات درس و اهداف یادگیری

**فاز:** 0 — Foundation  
**ماژول:** 0.1 — AI and LLM Foundations  
**پیش‌نیاز:** Day 02 — Understanding Large Language Models  
**وضعیت:** In Progress

در پایان این درس باید بتوانی:

1. توضیح بدهی LLM چگونه با پیش‌بینی Token بعدی متن تولید می‌کند.
2. اثر Temperature را بر تنوع خروجی توضیح بدهی و محدودیت آن را بشناسی.
3. ‏Hallucination را تشخیص بدهی و برای کاهش ریسک آن کنترل طراحی کنی.
4. تفاوت تولید JSON متنی با Structured Output مقید به Schema را بفهمی.
5. محدودیت Context Window و اثر آن بر طراحی درخواست را تحلیل کنی.
6. دانش پارامتری مدل را از دانش خارجی و به‌روز تفکیک کنی.
7. برای کارهای نیازمند استدلال، صحت‌سنجی و محاسبات دقیق کنترل مناسب انتخاب کنی.
8. مناسب یا نامناسب بودن یک مسئله برای LLM را با توجه به ریسک و نیازمندی‌ها ارزیابی کنی.

**خروجی مورد انتظار مطابق Curriculum:** توانایی تشخیص Use Caseهای مناسب و نامناسب برای LLM.

## 2. پیش‌نیازها

- آشنایی با LLM، Token، Tokenization، Context Window و Inference از روز دوم.
- آشنایی عملی با C# و ASP.NET Core برای بخش سناریوی نرم‌افزاری.
- در این درس هیچ Package جدیدی لازم نیست. مثال‌های C# از BCL و `System.Text.Json` استفاده می‌کنند و با .NET 10 قابل اجرا هستند.
- نسخه پایه دوره برای درس‌های آتی Semantic Kernel برابر `1.82.0` است؛ این درس به API آن وابسته نیست.

## 3. مفاهیم و معماری

### ‏3.1 Next Token Prediction

در مدل‌های زبانی Autoregressive، تولید متن معمولاً به‌صورت تکراری انجام می‌شود: مدل با توجه به Tokenهای قبلی، توزیعی از احتمال Token بعدی را محاسبه می‌کند؛ یک Token انتخاب می‌شود، به دنباله اضافه می‌شود و این چرخه تا رسیدن به شرط توقف ادامه پیدا می‌کند.

نمای ساده‌شده:

```mermaid
flowchart LR
    A[Prompt / Previous Tokens] --> B[Model computes next-token scores]
    B --> C[Selection / Sampling]
    C --> D[Append selected token]
    D --> E{Stop condition?}
    E -- No --> A
    E -- Yes --> F[Generated response]
```

نکته مهم: مدل در هر گام مستقیماً «حقیقت» را از یک پایگاه دانش واکشی نمی‌کند؛ خروجی آن بر اساس الگوهای آموخته‌شده و Context فعلی تولید می‌شود. به همین علت، روان و محتمل بودن یک جمله تضمین نمی‌کند که آن جمله درست باشد.

**مثال شهودی:** اگر Prompt با «پایتخت فرانسه» شروع شود، مدل به‌دلیل الگوهای آموخته‌شده احتمال بالایی برای Tokenهای مرتبط با «پاریس» در نظر می‌گیرد. این مثال به معنی جست‌وجوی زنده در یک منبع رسمی نیست.

### ‏3.2 Temperature و Sampling

پس از محاسبه امتیازها/احتمال Tokenهای بعدی، روش انتخاب Token روی تنوع خروجی اثر می‌گذارد. Temperature یکی از پارامترهای Sampling است:

- مقدار پایین‌تر معمولاً توزیع را متمرکزتر می‌کند و خروجی‌ها را قابل‌پیش‌بینی‌تر می‌سازد.
- مقدار بالاتر معمولاً احتمال انتخاب گزینه‌های کم‌احتمال‌تر را افزایش می‌دهد و تنوع را بیشتر می‌کند.
- ‏Temperature کیفیت دانش مدل، صحت منبع یا توانایی استدلال را مستقیماً افزایش نمی‌دهد.
- ‏Temperature برابر صفر نیز در همه Providerها و شرایط تضمین‌کننده Determinism کامل نیست؛ پیاده‌سازی، زیرساخت و مدل می‌توانند تفاوت ایجاد کنند.

| نوع کار | نقطه شروع مفهومی | کنترل ضروری |
|---|---|---|
| استخراج فیلد از متن | پایین | Schema validation و بررسی نتیجه |
| طبقه‌بندی با برچسب‌های محدود | پایین | ارزیابی خطا و مسیر `unknown` |
| ایده‌پردازی و متن خلاقانه | متوسط یا بالاتر | بازبینی انسانی و فیلتر محتوا |
| تصمیم مالی/حقوقی/پزشکی | Temperature به‌تنهایی راه‌حل نیست | منبع معتبر، قواعد قطعی، متخصص و تأیید انسانی |

مقادیر دقیق و محدوده مجاز به مدل و Provider بستگی دارد. قبل از استفاده باید مستندات همان مدل بررسی شود؛ از یک مقدار ثابت برای همه مدل‌ها نتیجه‌گیری نکن.

### ‏3.3 Hallucination

‏Hallucination زمانی رخ می‌دهد که مدل محتوایی نادرست، ساختگی یا بدون پشتوانه کافی تولید می‌کند؛ گاهی پاسخ از نظر لحن بسیار مطمئن و منسجم است.

نمونه‌های متداول در یک سامانه سازمانی:

- ساختن نام یک متد یا Package که وجود ندارد.
- نسبت دادن یک بند قراردادی به سندی که آن را بیان نکرده است.
- ارائه قیمت یا وضعیت موجودی قدیمی به‌عنوان اطلاعات لحظه‌ای.
- ساختن Citation یا شناسه رکورد.

**چرا رخ می‌دهد؟** مدل برای تولید ادامه‌ای محتمل بهینه شده است، نه برای تضمین صحت تمام گزاره‌ها. Prompt مبهم، اطلاعات ناکافی، دانش قدیمی و درخواست پاسخ قطعی در شرایط نامطمئن می‌توانند ریسک را بیشتر کنند.

**کنترل‌های مهندسی:**

1. داده مورد اعتماد را از منبع واقعی بازیابی کن و در Context قرار بده (Grounding).
2. از مدل بخواه وقتی شواهد کافی نیست صریحاً اعلام کند.
3. برای ادعاهای مهم Citation یا شناسه منبع قابل بررسی مطالبه کن؛ سپس وجود و ارتباط منبع را در برنامه کنترل کن.
4. خروجی را با قواعد Domain و داده اصلی اعتبارسنجی کن.
5. عملیات حساس را پشت Authorization، محدودیت‌های تجاری و تأیید انسانی قرار بده.
6. با مجموعه داده نماینده، کیفیت و نرخ خطا را ارزیابی و در Production پایش کن.

هیچ‌کدام از این روش‌ها به‌تنهایی Hallucination را صفر نمی‌کند.

### ‏3.4 Structured Output

در حالت عادی، مدل متن تولید می‌کند. اگر از آن بخواهیم «فقط JSON بده»، ممکن است JSON ناقص، دارای فیلد اضافه، نوع داده نادرست یا حتی متن خارج از JSON تحویل دهد.

باید میان سه سطح تفاوت بگذاری:

1. ‏**Prompt instruction:** از مدل می‌خواهیم قالبی را رعایت کند؛ تضمین فنی نیست.
2. ‏**Structured generation / constrained output:** قابلیت Provider یا Model خروجی را با Schema یا Grammar محدود می‌کند؛ پشتیبانی و محدودیت‌ها وابسته به مدل و API است.
3. ‏**Application validation:** برنامه خروجی را Parse و از نظر Schema، مقادیر مجاز و قواعد Domain اعتبارسنجی می‌کند.

حتی Structured Output معتبر از نظر Schema الزاماً از نظر معنایی درست یا مجاز نیست. JSON معتبر با `quantity: -5` ممکن است از دید ساختار قابل قبول باشد اما از نظر Domain رد شود.

#### مثال C# — Parse و اعتبارسنجی خروجی

کد زیر یک نمونه مستقل و قابل‌کامپایل برای لایه Application است؛ فرض می‌کند متن JSON از مدل دریافت شده است. این کد به Semantic Kernel یا Provider خاصی وابسته نیست.

```csharp
using System.Text.Json;

public sealed record TicketClassification(
    string Category,
    string Priority,
    string Summary);

public static class TicketOutputParser
{
    private static readonly HashSet<string> Categories =
        ["Billing", "Technical", "Account", "Other"];

    private static readonly HashSet<string> Priorities =
        ["Low", "Normal", "High", "Urgent"];

    public static TicketClassification ParseAndValidate(string json)
    {
        var result = JsonSerializer.Deserialize<TicketClassification>(
            json,
            new JsonSerializerOptions(JsonSerializerDefaults.Web)
            {
                PropertyNameCaseInsensitive = true
            });

        if (result is null)
            throw new JsonException("The model returned an empty result.");

        if (!Categories.Contains(result.Category))
            throw new JsonException("Unsupported ticket category.");

        if (!Priorities.Contains(result.Priority))
            throw new JsonException("Unsupported ticket priority.");

        if (string.IsNullOrWhiteSpace(result.Summary) || result.Summary.Length > 500)
            throw new JsonException("Invalid summary.");

        return result;
    }
}
```

در API واقعی، خطای Parse یا Validation باید به‌صورت کنترل‌شده مدیریت شود؛ متن خام مدل را مستقیماً به Database یا عملیات حساس منتقل نکن. همچنین برای ورودی غیرقابل اعتماد، محدودیت اندازه و رفتار در برابر Propertyهای اضافی را متناسب با قرارداد API تنظیم کن.

### ‏3.5 Context Limitations

‏Context Window ظرفیت محدودی برای Tokenهای ورودی و خروجی دارد. در طراحی یک درخواست باید فقط Prompt را نشماری؛ بسته به مدل و API، پیام‌های مکالمه، اسناد بازیابی‌شده، دستورالعمل‌ها، خروجی مورد انتظار و گاهی Tokenهای داخلی مدل‌های Reasoning نیز در بودجه نقش دارند.

پیامدهای عملی:

- ارسال کل تاریخچه مکالمه در هر درخواست ممکن است پرهزینه یا غیرممکن شود.
- سند بسیار طولانی ممکن است نیازمند Chunking و Retrieval باشد.
- اطلاعات مهم در میان Context بزرگ ممکن است به‌خوبی مورد توجه قرار نگیرد؛ ظرفیت بیشتر معادل توجه کامل و بی‌خطا نیست.
- اگر ورودی از حد مجاز عبور کند، ممکن است درخواست رد شود یا با سیاست Truncation بخشی از ورودی حذف شود.

**الگوی طراحی:** Context را بودجه‌بندی کن؛ پیام‌های غیرضروری را حذف یا خلاصه کن؛ بخش‌های مرتبط را بازیابی کن؛ برای ورودی و خروجی سقف بگذار؛ و وضعیت پاسخ ناقص یا خطای Token limit را مدیریت کن.

### ‏3.6 Model Knowledge vs External Knowledge

‏**Model Knowledge (Parametric Knowledge):** الگوها و اطلاعاتی که طی Training در پارامترهای مدل آموخته شده‌اند. این دانش لزوماً به‌روز نیست و مدل ممکن است نتواند منشأ دقیق یک ادعا را ارائه کند.

‏**External Knowledge:** اطلاعاتی که هنگام اجرا از منبع بیرونی به دست برنامه می‌رسد؛ مانند Database، REST API، فایل‌های سازمانی یا Search index.

| نیاز | اتکا به دانش مدل | استفاده از External Knowledge |
|---|---|---|
| توضیح مفهوم عمومی و پایدار | معمولاً مناسب | اغلب لازم نیست |
| موجودی لحظه‌ای انبار | نامناسب | فراخوانی Inventory API |
| وضعیت آخرین سفارش مشتری | نامناسب | Query با مجوز کاربر |
| پاسخ بر اساس نسخه جاری یک قرارداد | پرریسک | بازیابی سند معتبر و ارجاع به آن |
| تولید پیش‌نویس ایمیل | مناسب | فقط در صورت نیاز به داده واقعی |

‏External Knowledge نیز خودکار قابل اعتماد نیست: باید منبع، تازگی، دسترسی کاربر، کیفیت Retrieval و ارتباط نتایج با سؤال بررسی شوند. RAG و Tool Calling در درس‌های آینده به‌صورت معماری و پیاده‌سازی بررسی خواهند شد.

### ‏3.7 Reasoning Limitations

مدل‌های جدید در بسیاری از مسائل تحلیل و استدلال توانمندند، اما خروجی آن‌ها همچنان ممکن است خطا داشته باشد. به‌ویژه در موارد زیر باید احتیاط کرد:

- محاسبات عددی دقیق و چندمرحله‌ای.
- منطق رسمی، قیود متعدد و اثبات‌پذیری.
- تصمیم‌هایی که به داده کامل و به‌روز وابسته‌اند.
- مسائل طولانی با چندین فرض پنهان یا ورودی متناقض.
- تشخیص علت خطا بدون Log، Trace یا شواهد کافی.

برای محاسبه، از کد و کتابخانه عددی استفاده کن؛ برای قواعد قطعی، Business Rule را در C# پیاده‌سازی کن؛ برای داده جاری، منبع خارجی را بخوان؛ و برای خروجی‌های پرریسک، تست، ارزیابی و Human Review داشته باش.

«مدل توضیح قانع‌کننده‌ای ارائه کرد» معادل «نتیجه با روش قابل تکرار اثبات شد» نیست. خروجی Reasoning را با داده و اجرای واقعی اعتبارسنجی کن.

## 4. سناریوی واقعی ASP.NET Core

فرض کن در حال ساخت `Customer Support API` هستی. کاربر متن تیکت را ارسال می‌کند و سامانه باید دسته‌بندی، اولویت و خلاصه تولید کند.

### جریان پیشنهادی

```mermaid
flowchart TD
    A[HTTP Request] --> B[Authentication / Authorization]
    B --> C[Validate input and size]
    C --> D[Build bounded prompt]
    D --> E[LLM classification]
    E --> F[Parse structured response]
    F --> G[Schema and domain validation]
    G --> H{Valid and allowed?}
    H -- No --> I[Controlled retry / fallback / manual queue]
    H -- Yes --> J[Persist classification]
    J --> K[Return API response]
```

مسئولیت‌ها را از هم جدا کن:

- ‏**ASP.NET Core endpoint:** Authentication، Authorization، ورودی و پاسخ HTTP.
- ‏**Application service:** ساخت Prompt، فراخوانی مدل، مدیریت Timeout و Retry محدود.
- ‏**LLM:** پیشنهاد Category، Priority و Summary؛ نه تصمیم نهایی غیرقابل بازگشت.
- ‏**Validator:** کنترل Schema و قواعد مجاز Domain.
- ‏**Database:** ذخیره نتیجه تأییدشده و اطلاعات ممیزی.
- ‏**Observability:** ثبت Latency، Token usage، خطاها و نتیجه Validation؛ از ثبت اطلاعات شخصی یا متن حساس بدون سیاست روشن خودداری کن.

### نمونه قرارداد خروجی مورد انتظار

```json
{
  "category": "Technical",
  "priority": "High",
  "summary": "The customer cannot access the dashboard."
}
```

این JSON نمونه قرارداد است، نه تضمین خروجی مدل. در محیط واقعی از قابلیت Structured Output پشتیبانی‌شده توسط Provider استفاده کن و همچنان خروجی را در Application اعتبارسنجی کن.

## 5. انتخاب Use Case مناسب و نامناسب

برای تصمیم‌گیری، این پرسش‌ها را به‌ترتیب بررسی کن:

1. آیا مسئله عمدتاً زبانی، تفسیری یا مولد است؟ اگر نه، شاید الگوریتم قطعی مناسب‌تر باشد.
2. آیا اطلاعات مورد نیاز در Prompt یا منبع خارجی معتبر در دسترس است؟
3. آیا خروجی قابل اعتبارسنجی است؟
4. اگر مدل اشتباه کند، پیامد چیست؟
5. آیا می‌توان خطا را با Human Review، قواعد یا مسیر جایگزین مهار کرد؟
6. آیا Latency، هزینه و Privacy با نیاز محصول سازگارند؟

| Use Case | تناسب با LLM | طراحی پیشنهادی |
|---|---|---|
| خلاصه‌سازی تیکت | مناسب | محدودیت طول، ارزیابی کیفیت و بازبینی |
| استخراج موضوع از متن آزاد | مناسب با کنترل | Structured Output و اعتبارسنجی |
| محاسبه مالیات یا مبلغ فاکتور | نامناسب به‌عنوان محاسبه‌گر | کد قطعی؛ LLM فقط برای توضیح یا استخراج ورودی |
| اعلام موجودی لحظه‌ای | نامناسب به‌تنهایی | Inventory API و کنترل مجوز |
| پاسخ به سؤال درباره اسناد داخلی | مناسب با Grounding | Retrieval از اسناد مجاز، ارجاع و ارزیابی |
| تأیید خودکار پرداخت | نامناسب به‌عنوان مرجع نهایی | Rules، Authorization و تأیید انسانی |

## 6. ‏Common Mistakes و Best Practices

### اشتباهات رایج

- تصور اینکه LLM مانند Search Engine به‌طور پیش‌فرض منبع زنده را جست‌وجو می‌کند.
- بالا بردن Temperature با این تصور که صحت یا هوش مدل بیشتر می‌شود.
- اعتماد به JSON صرفاً به‌دلیل درخواست «فقط JSON بده».
- فرض اینکه خروجی روان و با اعتمادبه‌نفس، درست است.
- ارسال تمام تاریخچه یا تمام اسناد بدون بودجه‌بندی Context.
- سپردن محاسبات قطعی یا Authorization به متن تولیدشده مدل.
- فرض اینکه Structured Output صحت معنایی و Business Rule را تضمین می‌کند.
- ‏Retry نامحدود در صورت خروجی نامعتبر؛ این کار می‌تواند هزینه و Latency را افزایش دهد.

### ‏Best Practices

- از LLM برای زبان و ابهام استفاده کن؛ از کد برای قواعد قطعی و محاسبات.
- داده پویا را از System of Record بخوان، نه از حافظه مدل.
- ورودی و خروجی را محدود و اعتبارسنجی کن.
- برای هر Use Case معیار کیفیت، تست‌های نماینده و مسیر Fallback تعریف کن.
- تصمیم‌های حساس را به مجوزهای واقعی و تأیید انسانی متصل کن.
- رفتار مدل را با تغییر Model، Prompt یا Provider دوباره ارزیابی کن.
- خطا، Latency و هزینه را بدون افشای داده حساس پایش کن.

## 7. تمرین‌های عملی

وضعیت همه تمرین‌ها در زمان ایجاد درس `Pending` است. پس از انجام، نتیجه را ارسال کن تا بررسی شود.

### ‏Exercise 1 — Use Case Assessment

برای هر مورد تعیین کن LLM مناسب است، مناسب با کنترل است یا نامناسب؛ سپس دلیل و کنترل پیشنهادی را بنویس:

1. خلاصه‌سازی 200 تیکت پشتیبانی.
2. محاسبه دقیق سود و مالیات سفارش.
3. پاسخ به سؤال کاربر درباره آخرین وضعیت مرسوله.
4. استخراج نام شرکت و شماره فاکتور از متن آزاد.
5. تصمیم نهایی درباره مسدودسازی حساب بانکی.

### ‏Exercise 2 — Structured Output Validation

کلاس `TicketClassification` را توسعه بده:

- برای `Category` و `Priority` مقادیر مجاز تعریف کن.
- ‏`Summary` را از نظر خالی نبودن و طول کنترل کن.
- برای JSON خراب، فیلد گمشده و مقدار خارج از محدوده تست بنویس.
- خطاها را به پاسخ مناسب Application تبدیل کن؛ جزئیات داخلی را به Client افشا نکن.

### ‏Exercise 3 — Context Budget Design

برای یک درخواست شامل System Prompt، تاریخچه مکالمه، سه سند بازیابی‌شده و پاسخ مدل، جدولی از Token Budget طراحی کن. مشخص کن اگر Context نزدیک سقف شد چه چیزی حذف، خلاصه یا بازیابی مجدد می‌شود. عدد دقیق را وابسته به Model انتخابی در نظر بگیر و فرضیات را بنویس.

### ‏Exercise 4 — Hallucination Controls

برای سناریوی پرسش از قراردادهای سازمانی، حداقل پنج کنترل طراحی کن. برای هر کنترل توضیح بده کدام ریسک را کاهش می‌دهد و چه چیزی را تضمین نمی‌کند.

## 8. ‏Knowledge Check

پاسخ‌ها را با شماره سؤال ارسال کن. این ارزیابی هنوز `Not Attempted` است.

1. چرا Next Token Prediction به‌تنهایی تضمین‌کننده صحت factual پاسخ نیست؟
2. ‏Temperature چه چیزی را تغییر می‌دهد و چه چیزی را تغییر نمی‌دهد؟
3. سه علت یا موقعیت رایج Hallucination را نام ببر و سه کنترل نرم‌افزاری پیشنهاد کن.
4. تفاوت Prompt instruction برای JSON، Structured Output و Application Validation چیست؟
5. چه مواردی می‌توانند Context Window را مصرف کنند؟ چرا Context بزرگ‌تر تضمین‌کننده پاسخ بهتر نیست؟
6. برای نمایش موجودی لحظه‌ای کالا، Model Knowledge کافی است؟ معماری مناسب چیست؟
7. چرا محاسبه مبلغ نهایی سفارش را نباید صرفاً به LLM سپرد؟
8. یک مثال از Use Case مناسب و یک مثال از Use Case نامناسب برای LLM در سامانه Backend بیان کن.

## 9. خلاصه درس

- ‏LLM معمولاً متن را با پیش‌بینی تکراری Token بعدی تولید می‌کند.
- ‏Temperature بر Sampling و تنوع اثر می‌گذارد، نه بر حقیقت یا اعتبار منبع.
- ‏Hallucination یک ریسک واقعی است و باید با Grounding، Validation، Evaluation و کنترل انسانی مهار شود.
- ‏Structured Output قالب را محدود می‌کند؛ Application باید خروجی را Parse و از نظر Domain اعتبارسنجی کند.
- ‏Context Window بودجه محدودی دارد و باید مدیریت شود.
- دانش مدل با داده خارجیِ جاری و قابل استناد متفاوت است.
- برای محاسبات و قواعد قطعی از کد استفاده کن؛ برای تصمیم‌های پرریسک کنترل‌های مستقل داشته باش.
- معیار انتخاب LLM، تناسب مسئله، قابلیت کنترل خطا، کیفیت، هزینه، Latency و Privacy است.

## 10. منابع رسمی

1. ‏Microsoft Learn — [How Generative AI and LLMs work (.NET)](https://learn.microsoft.com/en-us/dotnet/ai/conceptual/how-genai-and-llms-work): توضیح نحوه تولید Token بعدی.
2. ‏Microsoft Learn — [LLM Fundamentals](https://learn.microsoft.com/en-us/agent-framework/journey/llm-fundamentals): مفاهیم Temperature و محدودیت‌های رایج LLM. این منبع در مسیر Agent Framework قرار دارد و صرفاً برای مبانی LLM ارجاع داده شده؛ Semantic Kernel و Agent Framework دو محصول/چارچوب متمایزند.
3. ‏Microsoft Learn — [Prompt engineering techniques](https://learn.microsoft.com/en-us/azure/ai-services/openai/concepts/prompt-engineering): تنظیم پارامترهای تولید و Grounding.
4. ‏Microsoft Learn — [Azure OpenAI reasoning models](https://learn.microsoft.com/en-us/azure/ai-foundry/openai/how-to/reasoning): ملاحظات مدل‌های Reasoning و بودجه Context؛ قابلیت‌ها وابسته به مدل و API هستند.
5. ‏Microsoft Learn — [Transparency Note for Azure OpenAI](https://learn.microsoft.com/en-us/legal/cognitive-services/openai/transparency-note): محدودیت‌ها و ملاحظات ریسک خروجی مدل.
6. ‏OpenAI — [Structured Outputs](https://platform.openai.com/docs/guides/structured-outputs): مرجع Provider-specific برای مفهوم خروجی مقید به Schema؛ پشتیبانی آن را برای مدل/API انتخابی بررسی کن.

---

**یادداشت نسخه و سازگاری:** این درس مفهومی است و API خاصی از Semantic Kernel را آموزش نمی‌دهد. مثال C# فقط از قابلیت‌های .NET 10 و `System.Text.Json` استفاده می‌کند. قابلیت‌های Structured Output، Temperature، Token limit و Reasoning بین Model Providerها و نسخه‌های API تفاوت دارند؛ قبل از پیاده‌سازی، مستندات رسمی همان Deployment را بررسی کن.
