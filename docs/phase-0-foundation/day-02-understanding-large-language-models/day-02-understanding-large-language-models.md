---

title: "Understanding Large Language Models"
course: "Semantic Kernel Academy"
day: 2
phase: 0
module: "0.1 - AI and LLM Foundations"
status: "In Progress"
date: "2026-12-04"
language: "Persian"
stack:
  language: "C#"
  framework: ".NET 10"
  semantic_kernel_baseline: "1.82.0 (not used in this lesson)"
prerequisites:
  - "Day 01 - Introduction to Artificial Intelligence (explicitly approved as satisfied for progression)"
estimated_duration: "90-120 minutes"
---

<div >

# ‏Day 02 — Understanding Large Language Models (LLMs)

## 1. اطلاعات درس و اهداف یادگیری

**فاز:** 0 — Foundation  
**ماژول:** 0.1 — AI and LLM Foundations  
**وضعیت:** `In Progress`  
**پیش‌نیاز:** Day 01؛ در این نوبت، دانشجو تکمیل پیش‌نیاز را صریحاً تأیید کرده است.

در پایان این درس باید بتوانید:

1. توضیح دهید LLM چیست و چرا «Large» و «Language» در نام آن مهم‌اند.
2. تفاوت متن قابل‌مشاهده با Tokenهای عددی مورد استفاده مدل را شرح دهید.
3. ‏Tokenization را توضیح دهید و بدانید چرا تعداد Token با تعداد کلمه برابر نیست.
4. ‏Context Window را از حداکثر طول خروجی و محدودیت‌های API تفکیک کنید.
5. تفاوت Input Tokens و Output Tokens و اثر آن‌ها بر هزینه و زمان پاسخ را بیان کنید.
6. نقش Parameters را در ظرفیت آموخته‌شده مدل توضیح دهید، بدون اینکه تعداد پارامتر را معیار قطعی کیفیت بدانید.
7. چرخه Inference و تولید Autoregressive را مرحله‌به‌مرحله شرح دهید.
8. ‏Training، مراحل کلی آن و Inference را از یکدیگر تفکیک کنید.
9. پیامدهای این مفاهیم را در طراحی یک ASP.NET Core API تحلیل کنید.

### راهنمای استفاده از تصاویر

چهار تصویر این درس برای توضیح رابطه‌ها و جریان‌های اصلی طراحی شده‌اند؛ نه برای تزئین متن. همهٔ آن‌ها فایل‌های SVG برداری و قابل‌ویرایش‌اند و در پوشهٔ `assets/` قرار دارند. در صورت مشاهدهٔ Markdown خارج از محیطی که SVG را نمایش می‌دهد، فایل‌ها را از همان پوشه باز کنید.

## 2. پیش‌نیازها و مبنای فنی

- آشنایی مفهومی با AI، Machine Learning، Deep Learning و Generative AI از Day 01.
- آشنایی عمومی با HTTP API و ASP.NET Core برای سناریوی کاربردی.
- دانش پایه C# و .NET.
- **این درس به Semantic Kernel نیاز ندارد و هیچ API از آن را فراخوانی نمی‌کند.** تمرکز این روز بر فهم مدل است، نه SDK اتصال به مدل.
- ‏Target Framework مثال: `net10.0`.
- ‏Baseline دوره برای درس‌های پیاده‌سازی بعدی: `Microsoft.SemanticKernel 1.82.0`. این نسخه در این درس نصب نمی‌شود و مثال‌ها به آن وابسته نیستند.

> نکته نسخه‌ای: اندازه Context Window، سقف خروجی، قالب درخواست و نحوه محاسبه Usage به مدل و Provider وابسته است. اعداد یک مدل را به مدل دیگر تعمیم ندهید. هنگام پیاده‌سازی واقعی، مستندات همان مدل و Endpoint را بررسی کنید.

## 3. مفاهیم، معماری و جریان اجرا

### ‏3.1. Large Language Model چیست؟

‏**Large Language Model (LLM)** نوعی Neural Network است که با حجم زیادی از داده‌ها آموزش داده شده تا الگوهای آماری زبان را یاد بگیرد و بتواند دنباله‌های Token را پردازش یا تولید کند.

یک مدل زبانی مدرن معمولاً فقط «بانک اطلاعاتی از جمله‌ها» نیست. در مرحله Training، پارامترهای آن با استفاده از داده و تابع هدف آموزشی تنظیم می‌شوند. در زمان استفاده، مدل ورودی جدید را دریافت می‌کند و بر اساس پارامترهای آموخته‌شده، خروجی تولید می‌کند.

سه نکته مهم:

- مدل متن را در سطح محاسباتی به Token IDها تبدیل‌شده دریافت می‌کند؛ نه به شکل مفهوم انسانی کلمه‌ها.
- پاسخ، حاصل محاسبه احتمالات روی Tokenهای ممکن و انتخاب Token بعدی است.
- مدل به‌تنهایی به Database، اینترنت یا API داخلی سازمان دسترسی ندارد. این دسترسی باید از طریق نرم‌افزار و ابزارهای بیرونی فراهم شود.

### ‏3.2. Token و Tokenization

![نمای مفهومی فرایند Tokenization از متن تا Token ID](assets/tokenization.svg)

<sub>شکل ۱ — Tokenizer متن را به قطعات وابسته به Vocabulary تبدیل می‌کند و برای هر قطعه شناسه‌ای متناظر در نظر می‌گیرد. قطعه‌بندی و IDهای نمایش‌داده‌شده شماتیک‌اند.</sub>

‏**Token** واحدی است که مدل برای پردازش متن استفاده می‌کند. Token می‌تواند یک نویسه، بخشی از یک کلمه، یک کلمه رایج یا نشانه‌گذاری باشد. بنابراین:

- هر کلمه الزاماً یک Token نیست.
- یک کلمه طولانی ممکن است به چند Token شکسته شود.
- فاصله، حروف بزرگ و کوچک، زبان و Tokenizer مدل می‌توانند بر تعداد Token اثر بگذارند.
- یک متن یکسان ممکن است در دو مدل یا دو Encoding تعداد Token متفاوتی داشته باشد.

‏**Tokenization** فرایند تبدیل متن به دنباله‌ای از Tokenهاست. هر Token در Vocabulary مدل یک شناسه عددی (Token ID) دارد. مدل محاسبات خود را روی این شناسه‌ها و نمایش‌های عددی متناظر انجام می‌دهد.

نمونه مفهومی:

```text
Text:       "Semantic Kernel helps developers."
Token IDs:  [id_1, id_2, id_3, id_4, ...]
```

این شناسه‌ها صرفاً نمایشی‌اند؛ مقادیر واقعی به Tokenizer وابسته‌اند. فرض نکنید یک Token ID در همه مدل‌ها معنای یکسانی دارد.

برای انگلیسی گاهی از تخمین تقریبی «هر Token حدود ۴ نویسه یا حدود سه‌چهارم یک کلمه» استفاده می‌شود. این فقط یک تخمین است، نه قانون؛ برای فارسی و متن‌های چندزبانه به آن تکیه نکنید. برای اندازه‌گیری واقعی، Tokenizer متناسب با مدل را به‌کار ببرید.

### ‏3.3. Context Window

![نمای شماتیک بودجه Context Window](assets/context-window.svg)

<sub>شکل ۲ — اجزای ورودی و خروجی از یک بودجه محدود استفاده می‌کنند. نسبت‌ها و اعداد شکل صرفاً تصویری‌اند و نمایندهٔ مدل مشخصی نیستند.</sub>

‏**Context Window** حداکثر بودجه Token است که مدل می‌تواند در یک درخواست در نظر بگیرد. بسته به مدل و API، این بودجه ممکن است شامل موارد زیر باشد:

- ‏System instructions
- پیام‌های قبلی مکالمه
- پیام فعلی کاربر
- ‏Context تزریق‌شده از منابع بیرونی
- تعریف ابزارها و Schemaها
- ‏Tokenهای تولیدی خروجی
- در برخی مدل‌ها، Tokenهای استدلال داخلی

بنابراین Context Window معادل تعداد کلماتی نیست که می‌توان در Prompt نوشت. همچنین این مفهوم را با `max output tokens` یکی ندانید: Context Window بودجه کلی درخواست است، اما سقف خروجی محدودیت جداگانه‌ای است که مدل یا Endpoint اعمال می‌کند.

**مثال عددی صرفاً آموزشی:** فرض کنید بودجه قابل استفاده یک درخواست 16,000 Token باشد و ورودی شما 12,500 Token مصرف کند. در بهترین حالت حداکثر 3,500 Token برای ادامه تولید باقی می‌ماند؛ البته اگر سقف خروجی Endpoint کمتر باشد، همان سقف کوچک‌تر حاکم است.

### ‏3.4. Input Tokens و Output Tokens

- ‏**Input Tokens:** Tokenهایی که برنامه در درخواست به مدل می‌فرستد؛ از جمله Prompt، History، Context و ساختارهای پشتیبانی‌شده درخواست.
- ‏**Output Tokens:** Tokenهایی که مدل در پاسخ تولید می‌کند.
- ‏**Reasoning Tokens:** در برخی مدل‌های Reasoning، بخشی از بودجه تولید برای پردازش داخلی استفاده می‌شود و لزوماً به‌صورت متن قابل مشاهده برنمی‌گردد. نحوه گزارش و صورتحساب آن به Provider و API وابسته است.

اثر عملی در Backend:

1. ورودی طولانی‌تر معمولاً مصرف Token و هزینه بیشتری دارد.
2. خروجی طولانی‌تر زمان تولید و هزینه را افزایش می‌دهد.
3. ‏History و Context غیرضروری، فضای قابل استفاده را کاهش می‌دهند.
4. عدد Token در گزارش Usage را با تعداد کلمات پاسخ قابل مشاهده برابر فرض نکنید.
5. هزینه نهایی فقط از روی طول متن قابل محاسبه نیست؛ مدل، نوع Token، نرخ Provider و قابلیت‌هایی مثل Caching مؤثرند.

### ‏3.5. Parameters و Model Size

‏**Parameters** مقادیر عددی قابل‌آموزش در Neural Network هستند. در طول Training، این مقادیر به‌روزرسانی می‌شوند تا مدل الگوهای داده را بهتر بیاموزد.

تعداد پارامترها یکی از ابعاد اندازه مدل است، اما:

- پارامتر بیشتر به‌تنهایی تضمین‌کننده پاسخ بهتر نیست.
- کیفیت و ترکیب داده، معماری، روش Training، تنظیمات پس‌آموزش و ارزیابی نیز مهم‌اند.
- تعداد پارامتر با Context Window یک مفهوم نیست.
- ‏Model Size روی منابع محاسباتی، حافظه، هزینه استقرار و Latency اثر می‌گذارد؛ اما نتیجه عملی باید با Benchmark روی وظایف واقعی سنجیده شود.

برای انتخاب مدل در یک محصول، تنها به تعداد پارامتر یا ادعای بازاریابی تکیه نکنید. کیفیت، هزینه، تأخیر، محدودیت داده، قابلیت‌ها و شرایط استقرار را روی سناریوهای خودتان ارزیابی کنید.

### ‏3.6. Training در برابر Inference

![مقایسه فرایند Training و Inference](assets/training-vs-inference.svg)

<sub>شکل ۴ — در Training پارامترها آموخته و تنظیم می‌شوند؛ در Inference معمول، مدل آموزش‌دیده برای ورودی جدید خروجی تولید می‌کند.</sub>

‏**Training** مرحله‌ای است که مدل از داده‌ها یاد می‌گیرد و پارامترهای آن تغییر می‌کنند. در یک نگاه ساده:

1. داده آماده و به Token تبدیل می‌شود.
2. مدل روی نمونه‌های آموزشی پیش‌بینی انجام می‌دهد.
3. خطای پیش‌بینی محاسبه می‌شود.
4. الگوریتم بهینه‌سازی پارامترها را به‌روزرسانی می‌کند.
5. این چرخه بارها تکرار می‌شود.

در مدل‌های مدرن، فرایند کلی می‌تواند شامل مراحل متعددی باشد؛ از جمله:

- ‏**Pretraining:** یادگیری الگوهای عمومی از مجموعه داده بزرگ.
- ‏**Post-training:** مراحل تکمیلی برای بهبود پیروی از دستورالعمل، کیفیت پاسخ، ایمنی یا رفتارهای خاص؛ روش‌ها و ترکیب آن‌ها بسته به مدل متفاوت است.

‏**Inference** زمان اجرای مدل آموزش‌دیده روی ورودی جدید است. در استفاده عادی از یک API، برنامه شما معمولاً Training انجام نمی‌دهد؛ درخواست را به مدل آموزش‌دیده ارسال می‌کند و خروجی می‌گیرد.

| موضوع | Training | Inference |
|---|---|---|
| هدف | یادگیری و تنظیم پارامترها | تولید خروجی برای ورودی جدید |
| پارامترها | معمولاً به‌روزرسانی می‌شوند | معمولاً ثابت می‌مانند |
| ورودی | داده آموزشی و هدف یادگیری | Prompt، History و Context |
| هزینه غالب | محاسبات آموزشی گسترده | محاسبه برای هر درخواست |
| کاربرد متداول در محصول | ساخت/تطبیق مدل | استفاده از مدل آماده |

‏Fine-tuning نوعی Training تکمیلی است؛ با ارسال Prompt عادی به API یکی نیست.

### ‏3.7. Inference و Autoregressive Generation

![چرخه تولید Autoregressive در زمان Inference](assets/inference-loop.svg)

<sub>شکل ۳ — پس از انتخاب هر Token، دنباله به‌روزرسانی می‌شود و مدل برای Token بعدی دوباره اجرا می‌شود؛ این روند تا شرط توقف ادامه دارد.</sub>

در بسیاری از LLMهای مولد متنی از نوع Autoregressive، خروجی Token به Token تولید می‌شود:

1. برنامه پیام‌ها و Context را آماده می‌کند.
2. متن به Token ID تبدیل می‌شود.
3. مدل دنباله ورودی را پردازش می‌کند.
4. مدل برای Token بعدی یک توزیع احتمال محاسبه می‌کند.
5. طبق روش انتخاب و تنظیمات مدل، یک Token انتخاب می‌شود.
6. ‏Token جدید به دنباله اضافه می‌شود.
7. این چرخه تا رسیدن به شرط توقف یا سقف خروجی ادامه می‌یابد.
8. ‏Token IDها به متن قابل نمایش تبدیل می‌شوند.

```mermaid
flowchart TD
    A["ASP.NET Core Application"] --> B["Build messages and context"]
    B --> C["Tokenization"]
    C --> D["LLM inference"]
    D --> E["Next-token probability distribution"]
    E --> F["Select next token"]
    F --> G{"Stop condition reached?"}
    G -- "No" --> D
    G -- "Yes" --> H["Decode tokens to text"]
    H --> I["Return response and usage"]
```

این چرخه توضیح مفهومی است؛ جزئیات داخلی و بهینه‌سازی‌ها به معماری و Runtime مدل بستگی دارند.

‏**KV Cache** یک بهینه‌سازی رایج در برخی موتورهای Inference است که بخشی از محاسبات Attention مربوط به Tokenهای قبلی را نگه می‌دارد تا تولید Tokenهای بعدی کارآمدتر شود. این جزئیات برای شناخت Performance مفید است، اما برنامه مصرف‌کننده API معمولاً مستقیماً آن را مدیریت نمی‌کند.

### 3.8. جمع‌بندی معماری از دید Backend Developer

در یک درخواست معمولی:

```text
Client
  -> ASP.NET Core API
      -> Authentication / Authorization
      -> Validate request and enforce limits
      -> Build prompt + permitted context
      -> Model Provider API
          -> Tokenization
          -> Inference
          -> Token generation
      <- Model response + usage metadata
      -> Validate / map response
  <- HTTP response
```

مرز مسئولیت‌ها را حفظ کنید:

- ‏ASP.NET Core مسئول هویت، مجوز، اعتبارسنجی، محدودیت مصرف، مدیریت خطا و پاسخ HTTP است.
- ‏Provider مسئول ارائه دسترسی به مدل و قرارداد API خود است.
- ‏LLM مسئول محاسبه و تولید Tokenهاست.
- مدل نباید به‌عنوان جایگزین قطعی Business Logic یا Authorization در نظر گرفته شود.

## 4. مثال‌های C#

این درس API خاصی از Semantic Kernel را آموزش نمی‌دهد. مثال زیر یک برنامه مستقل و قابل اجرا با .NET 10 است که فقط بودجه Token را با اعداد فرضی محاسبه می‌کند. این کد Tokenizer نیست و تعداد Token متن را محاسبه نمی‌کند.

### 4.1. نمونه قابل کامپایل: محاسبه بودجه باقی‌مانده

```csharp
// Program.cs
const int contextWindow = 16_000;
const int inputTokens = 12_500;
const int requestedOutputLimit = 4_000;
const int providerOutputLimit = 3_000;

if (contextWindow <= 0 ||
    inputTokens < 0 ||
    requestedOutputLimit <= 0 ||
    providerOutputLimit <= 0)
{
    throw new ArgumentOutOfRangeException(
        "Token limits must be positive, and input tokens cannot be negative.");
}

if (inputTokens >= contextWindow)
{
    Console.WriteLine("No context budget remains for output.");
    return;
}

var remainingContextBudget = contextWindow - inputTokens;
var effectiveOutputBudget = Math.Min(
    remainingContextBudget,
    Math.Min(requestedOutputLimit, providerOutputLimit));

Console.WriteLine($"Context window: {contextWindow:N0}");
Console.WriteLine($"Input tokens: {inputTokens:N0}");
Console.WriteLine($"Remaining context budget: {remainingContextBudget:N0}");
Console.WriteLine($"Effective output budget: {effectiveOutputBudget:N0}");
```

خروجی با اعداد فرضی بالا:

```text
Context window: 16,000
Input tokens: 12,500
Remaining context budget: 3,500
Effective output budget: 3,000
```

در محصول واقعی، `contextWindow`، `inputTokens` و `providerOutputLimit` باید از مستندات مدل و اطلاعات معتبر همان درخواست به دست آیند. این نمونه جایگزین Usage واقعی یا Token counting API نیست.

### 4.2. مدل ساده برای ثبت Usage در لایه Application

```csharp
public sealed record ModelUsage(
    int InputTokens,
    int OutputTokens,
    int? ReasoningTokens = null)
{
    public int TotalReportedTokens => InputTokens + OutputTokens;
}
```

این DTO یک قرارداد داخلی نمونه است، نه ادعایی درباره نام فیلدهای تمام Providerها. هنگام Mapping، قرارداد واقعی Provider را بررسی کنید؛ ممکن است Reasoning Tokens داخل Output Tokens حساب شوند یا جداگانه گزارش شوند. از دوباره‌شماری آن‌ها خودداری کنید.

## 5. سناریوی واقعی ASP.NET Core

فرض کنید یک سامانه پشتیبانی مشتری دارید و Endpoint زیر پیام کاربر را برای تهیه پاسخ پیشنهادی به یک LLM ارسال می‌کند:

‏`POST /api/support/draft-reply`

مسئولیت‌های پیشنهادی Backend:

1. ‏**Authentication و Authorization:** فقط کاربر مجاز به داده همان Tenant دسترسی داشته باشد.
2. ‏**Input validation:** طول متن، نوع ورودی و شناسه مکالمه بررسی شود.
3. ‏**Context assembly:** فقط History و اسناد مرتبط و مجاز اضافه شوند.
4. ‏**Token budgeting:** برای System Prompt، History، متن کاربر، Context و خروجی فضای کافی رزرو شود.
5. ‏**Provider call:** درخواست با سقف خروجی و Timeout مناسب ارسال شود.
6. ‏**Usage capture:** Input/Output Usage برای پایش هزینه و مصرف ثبت شود.
7. ‏**Output handling:** پاسخ خالی، ناقص یا خارج از قرارداد مدیریت شود.
8. ‏**Response:** خروجی به شکل DTO کنترل‌شده به Client بازگردد.

نمونه سیاست بودجه:

- برای هر درخواست سقف ورودی و خروجی تعریف کنید.
- تاریخچه مکالمه را بدون محدودیت به Prompt اضافه نکنید.
- قبل از ارسال، Context غیرضروری را حذف یا خلاصه کنید.
- سقف خروجی را با نیاز واقعی Endpoint هماهنگ کنید.
- محدودیت Token را با Rate Limiting و سقف هزینه ترکیب کنید.

### خطاها و ریسک‌های مهم

- ‏**Context overflow:** درخواست از بودجه مدل فراتر می‌رود یا پاسخ ناقص می‌شود.
- ‏**Cost abuse:** کاربر با درخواست‌های بسیار بزرگ هزینه را افزایش می‌دهد.
- ‏**Latency:** Prompt بزرگ یا پاسخ طولانی زمان انتظار را افزایش می‌دهد.
- ‏**Data leakage:** افزودن History یا اسناد Tenant دیگر می‌تواند داده حساس را افشا کند.
- ‏**False assumptions:** تخمین تعداد Token از روی تعداد کلمات، به‌ویژه در فارسی، قابل اتکا نیست.

در Logها Prompt کامل، داده شخصی یا اسناد محرمانه را بی‌محابا ثبت نکنید. برای Observability، شناسه درخواست، نام مدل، زمان، وضعیت، و شمارش Usage را طبق سیاست حریم خصوصی ثبت کنید.

## 6. اشتباهات رایج و Best Practices

### اشتباهات رایج

1. فرض کردن اینکه هر کلمه دقیقاً یک Token است.
2. استفاده از قاعده تخمینی انگلیسی برای متن فارسی.
3. یکی دانستن Context Window با حداکثر Output Tokens.
4. فرض کردن اینکه همه مدل‌ها Context Window یکسان دارند.
5. یکی دانستن تعداد Parameters با کیفیت مدل.
6. فرض کردن اینکه مدل در زمان Inference پارامترهایش را با هر درخواست تغییر می‌دهد.
7. تصور اینکه LLM خودش به Database یا اینترنت دسترسی مستقیم دارد.
8. محاسبه هزینه فقط بر اساس تعداد کلمات خروجی قابل مشاهده.
9. افزودن بی‌حدوحصر Conversation History به هر درخواست.

### ‏Best Practices

- همیشه محدودیت‌ها را از Model/Provider/Endpoint مشخص بخوانید.
- برای تخمین دقیق، Tokenizer متناسب با مدل را به‌کار ببرید.
- در هر Endpoint بودجه ورودی و خروجی مستقل تعریف کنید.
- ‏Context را مرتبط، کمینه و مجاز نگه دارید.
- ‏Usage واقعی را از پاسخ Provider جمع‌آوری کنید.
- برای درخواست‌های بزرگ، رفتار مشخصی مانند خلاصه‌سازی، تقسیم‌بندی یا رد کنترل‌شده طراحی کنید.
- برای انتخاب مدل، کیفیت، Latency، هزینه و محدودیت‌های داده را روی مجموعه تست واقعی بسنجید.
- از خروجی مدل به‌عنوان داده قابل اعتماد یا تصمیم قطعی امنیتی استفاده نکنید؛ Validation و Authorization باید در Application باقی بمانند.

## 7. تمرین‌های عملی

وضعیت همه تمرین‌ها در شروع درس: `Pending`.

### ‏Exercise 2.1 — Tokenization Investigation

سه نمونه متن انتخاب کنید: یک متن کوتاه انگلیسی، یک متن فارسی و یک متن ترکیبی فارسی/English. با Tokenizer متناسب با یک مدل مشخص، تعداد Tokenها را بررسی کنید.

تحویل:
- متن نمونه‌ها (بدون اطلاعات محرمانه)
- نام Tokenizer یا مدل
- تعداد تقریبی کلمه و تعداد Token
- توضیح اینکه چرا نسبت کلمه به Token ثابت نیست

### ‏Exercise 2.2 — Context Budget Design

برای یک Endpoint فرضی پشتیبانی مشتری، بودجه‌ای با Context Window برابر 32,000 Token طراحی کنید.

تحویل:
- بودجه System Prompt
- بودجه Conversation History
- بودجه User Input
- بودجه Retrieved Context
- بودجه Output
- سیاست برخورد با درخواست بیش از حد مجاز

مجموع بخش‌ها نباید از سقف فرضی شما بیشتر شود. اگر مدل شما بخش دیگری مانند Reasoning Budget دارد، نحوه لحاظ کردن آن را توضیح دهید.

### ‏Exercise 2.3 — C# Budget Calculator

کد بخش 4.1 را در یک Console App با Target Framework `net10.0` اجرا و توسعه دهید.

شرایط:
- ورودی‌ها از کاربر دریافت شوند.
- ورودی نامعتبر کنترل شود.
- وقتی Input از Context Window عبور می‌کند، خروجی قابل فهم نمایش داده شود.
- محدودیت خروجی Provider و محدودیت درخواستی هر دو لحاظ شوند.

تحویل: کد، چند ورودی آزمایشی و خروجی آن‌ها.

## 8. پرسش‌های ارزیابی (Knowledge Check)

وضعیت ارزیابی: `Not Attempted`.

1. چرا نمی‌توان Token را معادل کلمه در نظر گرفت؟ دو عامل مؤثر بر Tokenization را نام ببرید.
2. تفاوت Token و Token ID چیست؟
3. ‏Context Window چه چیزهایی را ممکن است در بر بگیرد؟ چرا با حداکثر Output Tokens یکسان نیست؟
4. اگر Context Window برابر 20,000 و ورودی 14,000 Token باشد، حداکثر بودجه نظری باقی‌مانده چقدر است؟ چه محدودیت دیگری می‌تواند خروجی را کمتر کند؟
5. ‏Parameters چه نقشی دارند؟ چرا تعداد بیشتر پارامتر به‌تنهایی تضمین کیفیت نیست؟
6. ‏Training و Inference را از نظر هدف و تغییر پارامترها مقایسه کنید.
7. ‏Autoregressive Generation چگونه پاسخ را تولید می‌کند؟
8. چرا در ASP.NET Core نباید تمام Conversation History را بدون بودجه‌بندی به مدل ارسال کرد؟
9. آیا LLM به‌صورت ذاتی می‌تواند SQL Server را Query کند؟ مسئول اجرای عملیات واقعی کدام بخش است؟
10. برای یک API تولید پاسخ، حداقل سه کنترل Backend برای مدیریت هزینه و جلوگیری از سوءاستفاده نام ببرید.

## 9. خلاصه و منابع رسمی

### خلاصه

- ‏LLM یک مدل Neural Network آموزش‌دیده برای پردازش و تولید دنباله Tokenهاست.
- متن ابتدا Tokenize می‌شود و مدل روی Token IDها کار می‌کند.
- ‏Token با کلمه برابر نیست و تعداد آن به مدل، Tokenizer و زبان وابسته است.
- ‏Context Window بودجه کلی Token درخواست است؛ سقف خروجی می‌تواند محدودیت جداگانه داشته باشد.
- ‏Parameters مقادیر آموخته‌شده مدل‌اند؛ اندازه به‌تنهایی معیار کیفیت نیست.
- ‏Training پارامترها را می‌آموزد؛ Inference از مدل آموزش‌دیده برای ورودی جدید خروجی تولید می‌کند.
- در Autoregressive Generation، Tokenها به‌صورت تکراری تولید می‌شوند.
- در Backend واقعی باید بودجه Token، هزینه، Latency، امنیت و Usage مدیریت شوند.

### منابع

1. ‏Microsoft Learn — [LLM Fundamentals](https://learn.microsoft.com/en-us/agent-framework/journey/llm-fundamentals)
2. ‏Microsoft Learn — [Introduction to generative AI and agents](https://learn.microsoft.com/en-us/training/modules/fundamentals-generative-ai/)
3. ‏OpenAI Help Center — [Understanding and counting tokens](https://help.openai.com/en/articles/4936856-understanding-and-counting-tokens)
4. ‏OpenAI API — [Tokenizer](https://platform.openai.com/tokenizer)
5. ‏OpenAI API — [Managing conversation state and context windows](https://developers.openai.com/api/docs/guides/conversation-state)
6. ‏Hugging Face Course — [How language models work](https://huggingface.co/docs/course/chapter1/5)
7. ‏Semantic Kernel — [NuGet package baseline 1.82.0](https://www.nuget.org/packages/Microsoft.SemanticKernel/1.82.0)؛ فقط برای اطلاع از Baseline دوره، نه برای APIهای این درس.

---

**معیار عبور از درس:** مطالعه درس، تحویل و بررسی تمرین‌های الزامی، و پاسخ‌گویی به Knowledge Check. تا زمان بررسی این موارد، وضعیت درس `In Progress` باقی می‌ماند و Day 03 شروع نمی‌شود.

</div>