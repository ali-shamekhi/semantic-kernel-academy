---
title: "Architecture of LLM Applications"
day: 4
phase: 0 - Foundation
module: 0.2 - AI Application Architecture
status: In Progress
created: 2026-12-23
language: Persian (technical terms and identifiers in English)
target_framework: net10.0
language_version: C# (SDK 10.0)
semantic_kernel_package: Not required in this lesson; project baseline remains 1.82.0 pending the planned baseline review
verified_semantic_kernel_latest_on: 2026-12-23
verified_semantic_kernel_latest_version: 1.83.0
prerequisites:
  - Day 03 - LLM Capabilities and Limitations (explicitly approved as satisfied by the student; previous lesson status is not changed)
expected_output: "Ability to draw a basic LLM application architecture."
---

# ‏Day 04 — Architecture of LLM Applications

> **وضعیت درس:** In Progress  
> **فاز / ماژول:** Phase 0 — Foundation / Module 0.2 — AI Application Architecture  
> **تاریخ تولید:** 2026-12-23

## 1. اهداف یادگیری

در پایان این درس باید بتوانی:

1. اجزای اصلی یک **LLM Application** را از Client تا Model Provider تشخیص بدهی.
2. تفاوت **Model**، **Model Provider**، **API** و **AI SDK** را توضیح بدهی.
3. جایگاه ASP.NET Core Backend و لایهٔ Integration را در معماری مشخص کنی.
4. چرخهٔ ارسال Prompt و دریافت Response را مرحله‌به‌مرحله ترسیم کنی.
5. تفاوت **Stateless** و **Stateful** را در سطح HTTP و Conversation توضیح بدهی.
6. مرزهای امنیتی مهم مانند نگهداری API Key، اعتبارسنجی ورودی و جلوگیری از افشای اطلاعات را در معماری لحاظ کنی.
7. یک معماری پایه برای اتصال برنامهٔ ASP.NET Core به یک LLM Provider طراحی کنی.

## 2. پیش‌نیازها و محدودهٔ درس

### پیش‌نیاز

- ‏Day 03 — LLM Capabilities and Limitations. دانشجو صریحاً تأیید کرده است که پیش‌نیازهای Day 01 تا Day 03 برای ورود به این درس برآورده‌شده تلقی شوند. این تأیید، وضعیت ثبت‌شدهٔ آن سه درس را به `Completed` تبدیل نمی‌کند.
- آشنایی عملی با ASP.NET Core، REST API، Dependency Injection و `HttpClient` فرض شده است؛ آموزش مقدماتی این موارد هدف درس نیست.

### محدوده

این درس دربارهٔ **معماری عمومی LLM Application** است، نه آموزش Kernel، Plugin، Function Calling یا APIهای Semantic Kernel. این موضوع‌ها طبق Curriculum در درس‌های بعدی بررسی می‌شوند.

### ‏Baseline و Packageها

| مورد | مقدار / وضعیت |
|---|---|
| Target Framework | `net10.0` |
| زبان | C# با .NET SDK 10.0 |
| ASP.NET Core | نسخهٔ همراه .NET 10 |
| `Microsoft.SemanticKernel` | برای این درس لازم نیست؛ هیچ API از آن استفاده نمی‌شود |
| `Microsoft.Extensions.Http` | قابلیت `IHttpClientFactory`؛ در ASP.NET Core Web SDK از Shared Framework در دسترس است |
| Provider contract نمونه | OpenAI-compatible Chat Completions shape؛ وابسته به پشتیبانی Provider انتخابی |

**بررسی نسخه:** در تاریخ 2026-12-23، نسخهٔ منتشرشدهٔ قابل مشاهده در NuGet برای `Microsoft.SemanticKernel` برابر `1.83.0` است؛ نسخهٔ baseline فعلی مستندات دوره `1.82.0` باقی می‌ماند تا در مرحلهٔ بازبینی baseline تصمیم‌گیری شود. این درس هیچ PackageReference به Semantic Kernel اضافه نمی‌کند. نسخهٔ 1.83.0 با .NET 10 سازگار است، چون Package هدف‌های .NET 8.0 و .NET Standard 2.0 را ارائه می‌کند؛ اما سازگاری به معنی نیاز این درس به Package نیست.

## 3. تصویر کلی معماری

یک LLM Application معمولاً مدل زبانی را مستقیماً درون برنامهٔ خود اجرا نمی‌کند. برنامه از طریق شبکه به سرویسی که یک Provider عرضه می‌کند درخواست می‌فرستد. در معماری Backend محور، مرورگر یا Mobile App فقط با Backend خودمان صحبت می‌کند و Backend مسئول Authentication سمت Provider، سیاست‌های برنامه، اعتبارسنجی و کنترل پاسخ است.

```mermaid
flowchart LR
    U[User] --> C[Web / Mobile Client]
    C -->|HTTPS: app request| A[ASP.NET Core API]
    A --> V[Validation & Authorization]
    V --> S[Application Service]
    S --> I[AI Integration / SDK Adapter]
    I -->|HTTPS: provider request| P[Model Provider API]
    P --> M[LLM Model]
    M --> P
    P -->|Provider response| I
    I --> S
    S --> A
    A -->|Application response| C
```

### مسئولیت هر جزء

| جزء | مسئولیت | چه چیزی نباید به آن واگذار شود؟ |
|---|---|---|
| Client | دریافت ورودی کاربر، نمایش وضعیت و پاسخ | نگهداری Provider API Key یا تصمیم‌گیری امنیتی نهایی |
| ASP.NET Core API | HTTP boundary، Authentication، Authorization، Rate limiting و تبدیل خطاها به HTTP response | وابستگی مستقیم تمام Controllerها به قرارداد یک Provider خاص |
| Application Service | اجرای Use Case، سیاست‌های کسب‌وکار و هماهنگی اجزا | مدیریت جزئیات transport در تمام بخش‌های سیستم |
| AI Integration Adapter | ساخت درخواست Provider، احراز هویت خروجی، ارسال و تبدیل Response | تصمیم‌گیری دربارهٔ مجوزهای کاربر در دامنهٔ کسب‌وکار |
| AI SDK | ساده‌سازی ارتباط با Provider یا فراهم‌کردن abstractionهای قابل استفاده | تضمین خودکار امنیت، کیفیت پاسخ یا قابل‌تعویض بودن کامل همهٔ Providerها |
| Model Provider | ارائهٔ Endpoint، احراز هویت، محدودیت‌ها و دسترسی به مدل | شناخت قوانین اختصاصی برنامهٔ ما، مگر آنکه صریحاً در درخواست فرستاده شوند |
| LLM Model | پردازش ورودی و تولید خروجی احتمالی | تضمین صحت واقعی، دسترسی به دادهٔ داخلی یا اجرای مجاز عملیات تجاری |

## 4. ‏Model، Provider، API و AI SDK

### ‏4.1 Model

‏**Model** همان مدل آموزش‌دیده‌ای است که در زمان Inference ورودی را پردازش و خروجی تولید می‌کند. Model را با محصول یا Endpoint ارائه‌دهنده اشتباه نگیر.

### ‏4.2 Model Provider

‏**Model Provider** سازمان یا سرویسی است که دسترسی عملیاتی به یک یا چند مدل را از طریق Endpoint، Authentication، Quota، Billing و قراردادهای API فراهم می‌کند. یک مدل ممکن است از طریق بیش از یک سرویس یا زیرساخت در دسترس باشد؛ بنابراین نام Model و نام Provider دو مفهوم جدا هستند.

### ‏4.3 API Integration

‏**API Integration** یعنی برنامه با یک قرارداد شبکه‌ای مشخص با Provider ارتباط برقرار کند. در یک HTTP API معمولاً این موارد مهم‌اند:

- ‏Base URL و Endpoint
- ‏HTTP Method و Headerها
- ‏Authentication، معمولاً با API Key یا سازوکار دیگری که Provider تعیین کرده است
- ‏Request schema و Response schema
- ‏Status codeها و Error body
- ‏Timeout، محدودیت نرخ و محدودیت اندازهٔ ورودی

قرارداد دقیق بین Providerها یکسان نیست. حتی اگر دو Provider ساختار OpenAI-compatible داشته باشند، جزئیات قابلیت‌ها، نام مدل‌ها، محدودیت‌ها، خطاها و رفتارهای اختیاری ممکن است تفاوت کند.

### ‏4.4 AI SDK

‏**AI SDK** یک کتابخانهٔ برنامه‌نویسی است که جزئیات تکراری ارتباط با سرویس AI را در اختیار برنامه‌نویس قرار می‌دهد؛ مانند ساخت Request، تبدیل Response، abstraction برای سرویس‌ها و گاهی مدیریت Streaming یا Tool Calls.

‏SDK معمولاً روی API شبکه‌ای Provider قرار می‌گیرد:

```text
Your Application
       |
       v
AI SDK / Provider Adapter
       |
       v
HTTP API Contract
       |
       v
Model Provider
       |
       v
LLM Model
```

**نکتهٔ معماری:** SDK الزاماً خود Model نیست و لزوماً Provider هم نیست. SDK یک ابزار توسعه است. ممکن است SDK رسمی Provider، SDK عمومی چندProvider یا یک abstraction داخلی در Solution خودمان باشد.

### ‏4.5 Semantic Kernel در این تصویر کجاست؟

در معماری کلی، Semantic Kernel یک AI Integration SDK / orchestration layer درون برنامه است که می‌تواند ارتباط با AI Services و هماهنگی قابلیت‌های برنامه را ساختارمند کند. Semantic Kernel نه خود LLM است و نه Model Provider. جزئیات `Kernel`، `AI Services` و Pluginها در درس‌های بعدی بررسی می‌شوند؛ در این درس عمداً API خاصی از آن استفاده نمی‌کنیم.

## 5. چرخهٔ Prompt و Response

در یک درخواست سادهٔ Chat، چرخهٔ معمول به این صورت است:

```mermaid
sequenceDiagram
    participant User
    participant Client
    participant API as ASP.NET Core API
    participant App as Application Service
    participant Adapter as AI Adapter / SDK
    participant Provider as Model Provider
    participant Model as LLM

    User->>Client: Enter prompt
    Client->>API: POST /api/chat (HTTPS)
    API->>API: Authenticate, authorize, validate
    API->>App: Execute chat use case
    App->>Adapter: CompleteAsync(prompt)
    Adapter->>Provider: Provider-specific HTTPS request
    Provider->>Model: Run inference
    Model-->>Provider: Generated output
    Provider-->>Adapter: HTTP response
    Adapter->>Adapter: Parse and normalize response
    Adapter-->>App: Answer
    App-->>API: Application result
    API-->>Client: JSON response
    Client-->>User: Display answer
```

### توضیح مرحله‌ها

1. ‏**Input:** کاربر Prompt را در Client وارد می‌کند.
2. ‏**Application Request:** Client درخواست HTTPS را به Backend خودمان می‌فرستد. این درخواست باید فقط داده‌های لازم را داشته باشد.
3. ‏**Validation & Authorization:** Backend ورودی را اعتبارسنجی و مجوز کاربر را بررسی می‌کند. معتبر بودن Prompt به‌تنهایی به معنی مجاز بودن کاربر برای استفاده از یک منبع یا عملیات نیست.
4. ‏**Use Case:** Application Service سیاست‌های کسب‌وکار را اجرا می‌کند؛ مثلاً سقف طول ورودی یا انتخاب قابلیت مناسب.
5. ‏**Provider Request:** Adapter یا SDK پیام را به قرارداد Provider تبدیل و درخواست را ارسال می‌کند.
6. ‏**Inference:** Provider درخواست را به Model می‌رساند و خروجی را دریافت می‌کند.
7. ‏**Response Mapping:** Adapter پاسخ Provider را parse و به مدل داخلی برنامه تبدیل می‌کند.
8. ‏**Application Response:** Backend پاسخ را به Client می‌دهد. بهتر است قرارداد داخلی API ما مستقل از جزئیات Provider باقی بماند.

### مرز اعتماد

‏Client را قابل اعتماد فرض نکن. API Key مربوط به Provider باید فقط در سمت Server نگهداری شود. پاسخ Model نیز ورودی قابل اعتماد برای اجرای عملیات حساس نیست؛ خروجی باید بر اساس نیاز Use Case بررسی و در صورت لزوم validate شود.

## 6. ‏Stateless و Stateful Applications

این دو واژه را در دو سطح جدا بررسی کن؛ مخلوط کردن آن‌ها باعث خطای معماری می‌شود.

### ‏6.1 Stateless در سطح HTTP

در یک طراحی Stateless، هر HTTP request باید برای پردازش مستقل از حافظهٔ محلی Request قبلی کافی باشد؛ یا اطلاعات لازم را از شناسه و Storage معتبر بازیابی کند. Server نباید فرض کند درخواست بعدی حتماً به همان Instance برسد.

‏Stateless بودن HTTP به این معنی نیست که برنامه هیچ Database یا Stateای ندارد؛ یعنی State به‌شکل ضمنی و فقط در حافظهٔ یک Process نگهداری نمی‌شود.

### ‏6.2 Stateful در سطح Conversation

یک Conversation معمولاً از چند Message تشکیل می‌شود. اگر پاسخ جدید باید از پیام‌های قبلی اطلاع داشته باشد، برنامه باید Context موردنیاز را نگهداری و در درخواست بعدی دوباره ارسال کند یا از قابلیت مدیریت State در Provider استفاده کند.

یک طراحی رایج:

```mermaid
flowchart TD
    C[Client sends conversationId + new message] --> API[ASP.NET Core API]
    API --> AUTH[Authenticate and authorize owner]
    AUTH --> DB[(Conversation Store)]
    DB --> CTX[Load permitted conversation context]
    CTX --> AI[Call Model Provider]
    AI --> SAVE[Persist user and assistant messages]
    SAVE --> DB
    SAVE --> OUT[Return answer]
```

در این الگو، HTTP API می‌تواند Stateless باقی بماند، در حالی که قابلیت Conversation در سطح محصول Stateful است؛ چون State در Database یا Storage مشترک نگهداری می‌شود.

### 6.3 گزینه‌های نگهداری Conversation State

| روش | مزیت | هزینه / ریسک |
|---|---|---|
| ارسال کل History از Client | پیاده‌سازی ساده در نمونهٔ اولیه | دست‌کاری تاریخچه توسط Client، مصرف Token و payload بزرگ |
| نگهداری History در Server/Database | کنترل بهتر، امکان Authorization و Audit | نیاز به Storage، Lifecycle و حذف داده |
| استفاده از Conversation/Thread Provider | کاهش بخشی از مدیریت سمت برنامه | وابستگی بیشتر به Provider و دشوارتر شدن Portability |
| Cache توزیع‌شده | دسترسی سریع و مناسب State کوتاه‌عمر | نیاز به Expiration، consistency و مدیریت چند Instance |

**قاعدهٔ پیشنهادی:** برای سامانهٔ واقعی، مالکیت Conversation را به User/Tenant متصل کن، دسترسی به هر Conversation را در Server کنترل کن و فقط Context لازم را به Model بفرست. نگهداری History نامحدود معمولاً هزینه و ریسک حریم خصوصی را افزایش می‌دهد.

## 7. ‏Client-Server Interaction در ASP.NET Core

معماری پیشنهادی برای Backend مبتنی بر ASP.NET Core:

```text
src/
  WebApi/
    Controllers/ChatController.cs
    Program.cs
  Application/
    IChatGateway.cs
    ChatUseCase.cs
  Infrastructure/
    OpenAiCompatibleChatGateway.cs
    AiProviderOptions.cs
```

این تقسیم‌بندی یک الگوی پیشنهادی برای توضیح مسئولیت‌هاست؛ برای مثال کوچک این درس می‌توان فایل‌ها را ساده‌تر نگه داشت.

### قرارداد داخلی برنامه

- ‏Client فقط با `/api/chat` خودمان صحبت می‌کند.
- ‏Backend قرارداد داخلی مثل `ChatRequest` و `ChatResponse` را تعریف می‌کند.
- ‏Application به abstraction داخلی مانند `IChatGateway` وابسته می‌شود.
- ‏Infrastructure مسئول ترجمهٔ abstraction به قرارداد Provider است.
- تعویض Provider در حالت ایده‌آل به تغییر محدود در Infrastructure و Configuration منجر می‌شود؛ اما تفاوت قابلیت‌ها ممکن است به تغییرات بیشتری نیاز داشته باشد.

## 8. مثال C# برای ASP.NET Core 10

### 8.1 هدف مثال

یک API ساده می‌سازیم که Prompt را از Client می‌گیرد، آن را به یک Endpoint با قرارداد **OpenAI-compatible Chat Completions** می‌فرستد و پاسخ متنی را برمی‌گرداند.

> **محدودیت مهم:** این کد یک نمونهٔ قابل کامپایل برای قرارداد سازگار با OpenAI است، نه تضمین سازگاری با همهٔ Providerها. مسیر، Schema، Header احراز هویت و نام مدل را با مستندات Provider واقعی تطبیق بده. مثال، Streaming، Conversation persistence و Retry policy را پیاده‌سازی نمی‌کند.

### 8.2 ایجاد پروژه

```bash
dotnet new webapi -n LlmArchitectureDemo -f net10.0
cd LlmArchitectureDemo
```

در این مثال Package خارجی اضافه نمی‌کنیم؛ `Microsoft.AspNetCore.App` و امکانات `HttpClientFactory` در محیط ASP.NET Core استفاده می‌شوند.

### 8.3 تنظیمات امن

مقادیر را از Environment Variables بده:

```bash
# Bash example
export AiProvider__BaseUrl="https://your-provider.example/"
export AiProvider__ApiKey="replace-with-a-secret"
export AiProvider__Model="your-model-id"
```

از قرار دادن Secret واقعی در Source Control، `appsettings.json` commit شده یا کد Client خودداری کن. برای Production از Secret Store مناسب محیط Deployment استفاده کن.

### ‏8.4 Program.cs

```csharp
using System.Net.Http.Headers;
using LlmArchitectureDemo;
using Microsoft.Extensions.Options;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllers();

builder.Services
    .AddOptions<AiProviderOptions>()
    .BindConfiguration("AiProvider")
    .Validate(options => Uri.TryCreate(
        options.BaseUrl,
        UriKind.Absolute,
        out _), "AiProvider:BaseUrl must be an absolute URI.")
    .Validate(options => !string.IsNullOrWhiteSpace(options.ApiKey),
        "AiProvider:ApiKey is required.")
    .Validate(options => !string.IsNullOrWhiteSpace(options.Model),
        "AiProvider:Model is required.")
    .ValidateOnStart();

builder.Services.AddHttpClient<IChatGateway, OpenAiCompatibleChatGateway>(
    (serviceProvider, httpClient) =>
    {
        var options = serviceProvider
            .GetRequiredService<IOptions<AiProviderOptions>>()
            .Value;

        httpClient.BaseAddress = new Uri(
            options.BaseUrl.TrimEnd('/') + "/");
        httpClient.Timeout = TimeSpan.FromSeconds(60);
        httpClient.DefaultRequestHeaders.Authorization =
            new AuthenticationHeaderValue("Bearer", options.ApiKey);
    });

var app = builder.Build();

app.MapControllers();

app.Run();
```

### ‏8.5 AiProviderOptions.cs و قرارداد داخلی

```csharp
namespace LlmArchitectureDemo;

public sealed class AiProviderOptions
{
    public string BaseUrl { get; init; } = string.Empty;
    public string ApiKey { get; init; } = string.Empty;
    public string Model { get; init; } = string.Empty;
}

public interface IChatGateway
{
    Task<string> CompleteAsync(
        string prompt,
        CancellationToken cancellationToken);
}

public sealed class ChatRequest
{
    [System.ComponentModel.DataAnnotations.Required]
    [System.ComponentModel.DataAnnotations.StringLength(4000, MinimumLength = 1)]
    public string Prompt { get; init; } = string.Empty;
}

public sealed record ChatResponse(string Answer);
```

### ‏8.6 OpenAiCompatibleChatGateway.cs

```csharp
using System.Net;
using System.Net.Http.Json;
using System.Text.Json.Serialization;
using Microsoft.Extensions.Options;

namespace LlmArchitectureDemo;

public sealed class OpenAiCompatibleChatGateway : IChatGateway
{
    private readonly HttpClient _httpClient;
    private readonly AiProviderOptions _options;

    public OpenAiCompatibleChatGateway(
        HttpClient httpClient,
        IOptions<AiProviderOptions> options)
    {
        _httpClient = httpClient;
        _options = options.Value;
    }

    public async Task<string> CompleteAsync(
        string prompt,
        CancellationToken cancellationToken)
    {
        var request = new ProviderChatRequest(
            _options.Model,
            [new ProviderMessage("user", prompt)]);

        using var response = await _httpClient.PostAsJsonAsync(
            "v1/chat/completions",
            request,
            cancellationToken);

        if (!response.IsSuccessStatusCode)
        {
            // Do not log or return the provider body: it may contain sensitive data.
            throw new HttpRequestException(
                $"AI provider returned HTTP {(int)response.StatusCode}.",
                inner: null,
                response.StatusCode);
        }

        var payload = await response.Content
            .ReadFromJsonAsync<ProviderChatResponse>(
                cancellationToken: cancellationToken);

        var answer = payload?.Choices.FirstOrDefault()?.Message?.Content;

        if (string.IsNullOrWhiteSpace(answer))
        {
            throw new InvalidOperationException(
                "The AI provider returned an empty or unexpected response.");
        }

        return answer;
    }
}

internal sealed record ProviderChatRequest(
    [property: JsonPropertyName("model")] string Model,
    [property: JsonPropertyName("messages")] IReadOnlyList<ProviderMessage> Messages);

internal sealed record ProviderMessage(
    [property: JsonPropertyName("role")] string Role,
    [property: JsonPropertyName("content")] string Content);

internal sealed class ProviderChatResponse
{
    [JsonPropertyName("choices")]
    public List<ProviderChoice> Choices { get; init; } = [];
}

internal sealed class ProviderChoice
{
    [JsonPropertyName("message")]
    public ProviderResponseMessage? Message { get; init; }
}

internal sealed class ProviderResponseMessage
{
    [JsonPropertyName("content")]
    public string? Content { get; init; }
}
```

### ‏8.7 ChatController.cs

```csharp
using Microsoft.AspNetCore.Mvc;

namespace LlmArchitectureDemo;

[ApiController]
[Route("api/chat")]
public sealed class ChatController : ControllerBase
{
    private readonly IChatGateway _chatGateway;
    private readonly ILogger<ChatController> _logger;

    public ChatController(
        IChatGateway chatGateway,
        ILogger<ChatController> logger)
    {
        _chatGateway = chatGateway;
        _logger = logger;
    }

    [HttpPost]
    [ProducesResponseType<ChatResponse>(StatusCodes.Status200OK)]
    [ProducesResponseType(StatusCodes.Status400BadRequest)]
    [ProducesResponseType(StatusCodes.Status502BadGateway)]
    [ProducesResponseType(StatusCodes.Status504GatewayTimeout)]
    public async Task<ActionResult<ChatResponse>> Post(
        [FromBody] ChatRequest request,
        CancellationToken cancellationToken)
    {
        try
        {
            var answer = await _chatGateway.CompleteAsync(
                request.Prompt,
                cancellationToken);

            return Ok(new ChatResponse(answer));
        }
        catch (HttpRequestException exception)
        {
            _logger.LogWarning(
                exception,
                "The configured AI provider request failed.");

            return Problem(
                title: "The AI provider request failed.",
                statusCode: StatusCodes.Status502BadGateway);
        }
        catch (OperationCanceledException) when (!cancellationToken.IsCancellationRequested)
        {
            return Problem(
                title: "The AI provider request timed out.",
                statusCode: StatusCodes.Status504GatewayTimeout);
        }
    }
}
```

### 8.8 اجرای نمونه

```bash
dotnet build
dotnet run
```

درخواست نمونه:

```http
POST /api/chat HTTP/1.1
Content-Type: application/json

{
  "prompt": "Explain the role of a model provider in two sentences."
}
```

پاسخ موفق نمونه (متن پاسخ Model متغیر است):

```json
{
  "answer": "A model provider exposes hosted models through APIs..."
}
```

این نمونه عمداً Conversation History را ذخیره نمی‌کند؛ بنابراین هر درخواست فقط Prompt همان درخواست را به Provider می‌فرستد. برای Conversation چندمرحله‌ای باید در لایهٔ Application، شناسه و تاریخچهٔ Conversation را با کنترل مالکیت و محدودیت Context مدیریت کنی.

## 9. سناریوی واقعی ASP.NET Core

فرض کن یک سامانهٔ پشتیبانی مشتری داری. کاربر در پنل Web پیام می‌فرستد.

1. ‏Client درخواست را به `POST /api/chat` می‌فرستد.
2. ‏ASP.NET Core هویت کاربر را از Authentication middleware می‌گیرد.
3. ‏Application Service بررسی می‌کند کاربر به Conversation مربوط دسترسی دارد.
4. تاریخچهٔ مجاز Conversation از Database خوانده می‌شود.
5. فقط پیام‌ها و داده‌هایی که برای این Use Case لازم‌اند انتخاب می‌شوند.
6. ‏AI Adapter درخواست Provider را می‌سازد و ارسال می‌کند.
7. پاسخ Provider به یک Response داخلی تبدیل می‌شود.
8. پیام کاربر و پاسخ Assistant در Storage ثبت می‌شوند.
9. ‏Backend پاسخ را به Client بازمی‌گرداند.

در چنین سامانه‌ای، Provider API Key هرگز به Browser فرستاده نمی‌شود. همچنین نباید صرفاً با دریافت `conversationId` از Client، فرض کرد کاربر مالک آن Conversation است؛ مالکیت باید در Backend بررسی شود.

## 10. خطاهای رایج

1. **قرار دادن API Key در Frontend:** کاربر می‌تواند آن را از Bundle یا Network Traffic استخراج کند. کلید Provider باید Server-side بماند.
2. **وابستگی مستقیم Controller به Provider SDK:** جزئیات Provider به لایهٔ HTTP و Use Case نشت می‌کند و تعویض Provider دشوار می‌شود.
3. **فرض یکسان بودن همهٔ Providerها:** مسیرها، مدل‌ها، پارامترها، Authentication، Streaming و Error schema ممکن است متفاوت باشند.
4. **یکی دانستن Stateless HTTP با نبود Conversation:** HTTP API می‌تواند Stateless باشد، ولی Conversation State در Database ذخیره شود.
5. **فرستادن کل تاریخچه بدون محدودیت:** مصرف Token، هزینه، Latency و سطح افشای داده افزایش می‌یابد.
6. **اعتماد به خروجی Model:** پاسخ Model باید دادهٔ خارجی/غیرقطعی تلقی شود و برای عملیات حساس اعتبارسنجی و Authorization مستقل لازم است.
7. **ثبت Prompt و Response کامل در Log:** ممکن است اطلاعات شخصی، Secret یا دادهٔ سازمانی افشا شود. Logging باید هدفمند و Redacted باشد.
8. **نداشتن Timeout و Cancellation:** درخواست‌های طولانی منابع Server را اشغال می‌کنند.
9. **برگرداندن Error خام Provider به Client:** جزئیات داخلی، شناسه‌ها یا اطلاعات حساس ممکن است افشا شود؛ خطا را به قرارداد داخلی و امن تبدیل کن.
10. **استفاده از In-memory State در چند Instance:** درخواست بعدی ممکن است به Instance دیگری برسد؛ State مهم باید در Storage مشترک نگهداری شود.

## 11. ‏Best Practices

- ‏Client را فقط به Backend خودت متصل کن؛ Provider credentials را Server-side نگه دار.
- بین Application و Provider یک Interface/Adapter داخلی تعریف کن.
- قرارداد داخلی API را از Request/Response اختصاصی Provider جدا نگه دار.
- ورودی را از نظر طول، Encoding، نوع داده و سیاست‌های کسب‌وکار validate کن.
- ‏Authentication و Authorization را قبل از ارسال داده به Provider انجام بده.
- برای درخواست خروجی `Timeout` و `CancellationToken` داشته باش.
- از `IHttpClientFactory` یا Typed Client برای مدیریت ارتباط HTTP استفاده کن؛ از ساختن بی‌رویهٔ `HttpClient` خودداری کن.
- ‏`conversationId` را با User/Tenant مجاز bind و در هر درخواست مالکیت آن را بررسی کن.
- ‏Conversation History را محدود و قابل حذف طراحی کن.
- ‏Prompt و Response را به‌صورت پیش‌فرض کامل Log نکن؛ اطلاعات حساس را Redact کن.
- خطاهای Provider را به Error contract داخلی تبدیل کن و اطلاعات تشخیصی را فقط در Server log نگه دار.
- برای تغییر Provider، علاوه بر API compatibility، تفاوت مدل‌ها، Token limits، Tool support، Streaming و کیفیت خروجی را ارزیابی کن.
- برای عملیات حساس، پاسخ Model را مجوز اجرای عملیات تلقی نکن؛ Authorization باید در کد برنامه انجام شود.

## 12. تمرین‌های عملی

وضعیت همهٔ تمرین‌ها در آغاز: **Pending**.

### ‏Exercise 04-A — Architecture Diagram

برای یک Web Chat Application، نمودار معماری رسم کن که حداقل این اجزا را نشان دهد: Browser، ASP.NET Core API، Application Service، AI Adapter/SDK، Model Provider و LLM Model. مرز اعتماد و محل نگهداری API Key را نیز مشخص کن.

**معیار پذیرش:** هر جزء مسئولیت روشن داشته باشد و هیچ Secret در Client قرار نگیرد.

### ‏Exercise 04-B — Prompt/Response Lifecycle

برای یک درخواست Chat، Sequence Diagram رسم کن و مسیر موفق و مسیر خطای Provider را نمایش بده. مراحل Authentication، Validation، Provider call، Response mapping و HTTP response را فراموش نکن.

**معیار پذیرش:** مسیر خطا به Client، جزئیات حساس Provider را افشا نکند.

### ‏Exercise 04-C — Stateless API, Stateful Conversation

یک طرح کوتاه (حدود 1 صفحه) ارائه کن که نشان دهد API چگونه Stateless باقی می‌ماند ولی Conversation History در Storage مشترک نگهداری می‌شود. روش کنترل مالکیت Conversation و محدودکردن History را توضیح بده.

**معیار پذیرش:** طرح باید برای چند Instance از ASP.NET Core قابل استفاده باشد و مجوز دسترسی به Conversation را در Server بررسی کند.

## 13. پرسش‌های ارزیابی (Knowledge Check)

وضعیت: **Not Attempted**. پاسخ‌ها را با شماره بنویس.

1. تفاوت Model، Model Provider و AI SDK چیست؟
2. چرا در یک معماری Backend محور، Client نباید مستقیماً با API Key متعلق به Provider درخواست بفرستد؟
3. مسئولیت AI Adapter چیست و چرا بهتر است Controller مستقیماً به قرارداد Provider وابسته نباشد؟
4. چرخهٔ Prompt تا Response را از Client تا LLM و بازگشت پاسخ توضیح بده.
5. آیا Stateless بودن HTTP به این معنی است که Conversation نباید History داشته باشد؟ دلیل بیاور.
6. اگر دو Instance از ASP.NET Core پشت Load Balancer داشته باشیم، چرا نگهداری Conversation فقط در حافظهٔ Process مشکل‌ساز است؟
7. حداقل سه تفاوت احتمالی میان دو Provider که API سازگار دارند را نام ببر.
8. چرا پاسخ LLM را نباید به‌عنوان مجوز اجرای عملیات تجاری در نظر گرفت؟
9. در نمونهٔ کد، `CancellationToken` و Timeout چه مسئله‌ای را پوشش می‌دهند؟
10. اگر Provider پاسخ HTTP 429 بدهد، این وضعیت در کدام لایه باید به سیاست داخلی برنامه تبدیل شود؟ توضیح بده؛ پیاده‌سازی Retry موضوع درس‌های بعدی است.

## 14. معیار خروج از درس

برای بررسی این درس، باید بتوانی بدون اتکا به حفظ کردن نام APIها:

- معماری پایهٔ LLM Application را ترسیم کنی.
- مرز بین Model، Provider، SDK و Backend را توضیح بدهی.
- چرخهٔ Prompt/Response را شرح بدهی.
- ‏Stateless HTTP و Stateful Conversation را از هم تفکیک کنی.
- جای API Key و نقاط اصلی اعتبارسنجی و Authorization را در نمودار مشخص کنی.

این درس پس از مطالعه، انجام و بررسی تمرین‌های الزامی و ارزیابی Knowledge Check می‌تواند به وضعیت `Completed` برسد. تولید فایل به‌تنهایی به معنی تکمیل آموزشی نیست.

## 15. خلاصه

- ‏LLM Application معمولاً از طریق Provider API به Model دسترسی می‌گیرد.
- ‏AI SDK لایهٔ برنامه‌نویسی برای ساده‌سازی Integration است؛ نه خود Model و نه Provider.
- ‏ASP.NET Core Backend باید مرز امنیتی و قرارداد داخلی برنامه را کنترل کند.
- ‏Prompt/Response lifecycle شامل Client request، Validation، Application orchestration، Provider call، Response mapping و پاسخ به Client است.
- ‏Stateless بودن HTTP با Stateful بودن Conversation تناقضی ندارد؛ State می‌تواند در Storage مشترک نگهداری شود.
- ‏Provider-specific code را در Adapter/Infrastructure محصور کن و از افشای Secret و دادهٔ حساس جلوگیری کن.

## 16. منابع رسمی

1. ‏Microsoft Learn — [HTTP requests with IHttpClientFactory in ASP.NET Core (.NET 10)](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/http-requests?view=aspnetcore-10.0)
2. ‏Microsoft Learn — [Use the IHttpClientFactory](https://learn.microsoft.com/en-us/dotnet/core/extensions/httpclient-factory)
3. ‏Microsoft Learn — [Introduction to Semantic Kernel](https://learn.microsoft.com/en-us/semantic-kernel/overview/)
4. ‏NuGet — [Microsoft.SemanticKernel 1.83.0](https://www.nuget.org/packages/Microsoft.SemanticKernel/1.83.0)
5. ‏Curriculum — `CURRICULUM.md`, Phase 0, Module 0.2, Day 04.

---

**پایان Day 04 — Architecture of LLM Applications**  
**وضعیت آموزشی فعلی:** In Progress؛ تمرین‌ها Pending و Knowledge Check در وضعیت Not Attempted است.
