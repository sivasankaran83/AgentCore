# AgentCore Framework: Complete Technical Specification v0.3.8

**Date:** May 18, 2026
**Target Architecture:** .NET 8/9, Clean Architecture, SOLID, Secure-by-Design
**Design Paradigm:** Framework-agnostic, .NET abstractions only, sensible defaults

---

## Table of Contents

0. Governing Design Principles
1. Cross-Language Portability (Java/Spring Boot Alignment)
2. The Cognitive Provider (Multimodal & Streaming Core)
3. High-Performance Tool Registration (Attributes & Fluent Builder)
4. Distributed Security & Agent Identity
5. Agent-Level RBAC & The Omni-Ingress Pattern
6. The Three-Tier Tool Taxonomy & Enterprise Governance
7. The Hybrid Tool Builder Architecture (AgentBase Engine)
8. Durable Context Execution (AsyncLocal Context Accessor)
9. The Extensibility Pipeline (Delegate Pipeline Pattern)
10. The Durability Engine Abstraction
10a. Agent Caller & Routing Strategy
11. The Meta Agent (LLM-Powered Routing Infrastructure)
12. The Meta Agent Fail-Safe
13. Agent-to-Agent (A2A) Communication
14. The Deliberation System ([Deliberate] & DeliberateResult)
15. Client Gateway (REST & WebSocket)
16. Agent Manifest & Dynamic Registration
17. LiteLLM Proxy  -  Model Swapping
18. Agent State Provider
19. Health & Readiness
20. Solution Structure & Deployment Topology
21. Kubernetes Scale Architecture
22. Developer Experience (Templates, Console REPL & Testing)
23. Error Taxonomy
24. Observability Contract
25. NuGet Package Structure & Hosting
26. Context Provider (Context Window Management)
27. Prompt Provider
28. Decision Trace

---

## 0. Governing Design Principles

These principles govern every design decision in AgentCore without exception.

### 0.1 Framework-Agnostic  -  .NET Abstractions Only

AgentCore depends exclusively on .NET platform abstractions:

- `ILogger`  -  logging
- `IDistributedCache`  -  manifest registry and state caching
- `IAuthorizationService`  -  RBAC enforcement
- `IHttpClientFactory`  -  webhook and health delivery
- `System.Diagnostics.ActivitySource`  -  observability
- `Microsoft.Extensions.AI` (MEAI)  -  cognitive provider abstraction
- `Microsoft.Extensions.Resilience`  -  resilience pipelines
- `System.Threading.Channels`  -  in-process streaming

No concrete library is referenced in the `AgentCore` core package.
Concrete implementations live in separate packages registered via the
.NET DI container. Concrete names (engine names, broker names, store
names) appear only in their respective implementation package specs  - 
never in core.

### 0.2 Sensible Defaults  -  Zero Infrastructure on Day One

`AddAgentCore()` registers fully functional in-memory defaults
automatically:

```csharp
// This is ALL a developer needs on day one
builder.Services.AddAgentCore();
services.AddAgent<MyFirstAgent>();

// dotnet run  -  full system working immediately
// Meta Agent, routing, RBAC, durability, streaming  -  all functional
// Zero Docker, zero external services, zero configuration
```

### 0.3 Graduation Path  -  One Line at a Time

Developers upgrade infrastructure one abstraction at a time.
Agent code never changes:

```
Day 1    -  AddAgentCore()                    InMemory everything
Day 30   -  options.UseSqliteDurability()     Integration testing
Day 90   -  options.UseDistributedDurability() Production durability engine
```

### 0.4 RBAC in All Environments  -  No Anonymous Mode Ever

Authorization is enforced in every environment without exception.
There is no silent bypass, no anonymous mode, no dev-only escape hatch.
If no identity source is configured, the framework refuses to start
with `AgentCoreConfigurationException`.

### 0.5 Meta Agent is Infrastructure  -  Not Developer Concern

The Meta Agent ships with AgentCore and is always active. Developers
register agents. The Meta Agent handles routing, discovery, A2A, loop
prevention, and gap detection automatically.

### 0.6 Agent Constructor Contract  -  Four Permitted Services

An agent constructor accepts only framework services. Domain services,
infrastructure clients, and SDK dependencies belong exclusively in
worker classes:

```
ICognitiveProvider     -  always  -  required for [Deliberate] methods
IPromptProvider        -  always  -  prompt templates
IAgentStateProvider    -  optional  -  all three state scopes (local/session/global)
IAgentCaller           -  optional  -  A2A calls

Nothing else           -  domain services go in workers
```

If a developer finds themselves injecting a fifth service  -  that logic
belongs in a worker class. The rule is structural: `Agents/` projects
do not reference domain or infrastructure packages directly.

### 0.7 Vocabulary  -  Four Attributes, Zero Ambiguity

```
[Deliberate]          ->  LLM reasoning via ICognitiveProvider
                         returns DeliberateResult
                         routes or resolves based on confidence threshold
                         developer declares threshold on attribute
                         framework enforces it via filter  -  never in method body

[InternalToolCall]    ->  pure computation, in-memory, no LLM, no network

[ExternalToolCall]    ->  deterministic external API call
                         resilience pipeline applied automatically
                         no LLM

[EnterpriseToolCall]  ->  critical system action
                         machine identity (OAuth2 Client Credentials)
                         idempotency + audit enforced automatically
                         no LLM
```

Tool methods execute work. Deliberation methods reason and route.
Never mix the two.

---

## 1. Cross-Language Portability (Java/Spring Boot Alignment)

While AgentCore is engineered natively in .NET, the structural blueprint
(Brain + Body + Hands) is fully language-agnostic, allowing seamless
portability to enterprise Java ecosystems:

- **Microservice Host:** Spring Boot (`@SpringBootApplication`)
- **Cognitive Provider:** LangChain4j (LiteLLM or OpenAI proxy routing)
- **Durable Engine:** Java-compatible durable workflow engine
- **Telemetry & Interceptors:** Spring AOP (`@Aspect`, `@Around`)
- **Prompt Templating:** Mustache.java or Pebble Engine

The architecture strictly decouples the synchronous HTTP Ingress
(REST Controllers) from the background durable Workers, preventing
long-running AI operations from locking thread pools.

---

## 2. The Cognitive Provider (Multimodal & Streaming Core)

### 2.1 Content Parts  -  Multimodal Input Model

```csharp
namespace AgentCore.Cognitive;

public abstract record CognitiveContentPart;
public record TextContent(string Text) : CognitiveContentPart;
public record ImageContent(byte[] Data, string MediaType) : CognitiveContentPart;
public record AudioContent(byte[] Data, string MediaType) : CognitiveContentPart;
public record VideoContent(byte[] Data, string MediaType) : CognitiveContentPart;
public record FileContent(byte[] Data, string FileName, string MediaType)
    : CognitiveContentPart;
```

### 2.2 CognitiveRequest  -  Central Input Contract

```csharp
public record CognitiveRequest
{
    public string SystemPrompt { get; init; } = string.Empty;
    public IReadOnlyList<CognitiveContentPart> Content { get; init; } = [];
    public CognitiveResponseMode ResponseMode { get; init; }
        = CognitiveResponseMode.Direct;
    public string? WebhookUrl { get; init; }
    public string? EventTopic { get; init; }

    public static CognitiveRequestBuilder For(string systemPrompt)
        => new(systemPrompt);
}

public enum CognitiveResponseMode { Direct, Stream, Webhook, Event }

public class CognitiveRequestBuilder
{
    private readonly string _systemPrompt;
    private readonly List<CognitiveContentPart> _content = [];
    private CognitiveResponseMode _mode = CognitiveResponseMode.Direct;
    private string? _webhookUrl;
    private string? _eventTopic;

    internal CognitiveRequestBuilder(string systemPrompt)
        => _systemPrompt = systemPrompt;

    public CognitiveRequestBuilder WithText(string text)
    {
        _content.Add(new TextContent(text));
        return this;
    }

    public CognitiveRequestBuilder WithImage(byte[] data, string mediaType)
    {
        _content.Add(new ImageContent(data, mediaType));
        return this;
    }

    public CognitiveRequestBuilder WithAudio(byte[] data, string mediaType)
    {
        _content.Add(new AudioContent(data, mediaType));
        return this;
    }

    public CognitiveRequestBuilder WithVideo(byte[] data, string mediaType)
    {
        _content.Add(new VideoContent(data, mediaType));
        return this;
    }

    public CognitiveRequestBuilder WithFile(
        byte[] data, string fileName, string mediaType)
    {
        _content.Add(new FileContent(data, fileName, mediaType));
        return this;
    }

    public CognitiveRequestBuilder StreamTo()
    {
        _mode = CognitiveResponseMode.Stream;
        return this;
    }

    public CognitiveRequestBuilder WebhookTo(string url)
    {
        _mode = CognitiveResponseMode.Webhook;
        _webhookUrl = url;
        return this;
    }

    public CognitiveRequestBuilder PublishTo(string topic)
    {
        _mode = CognitiveResponseMode.Event;
        _eventTopic = topic;
        return this;
    }

    public CognitiveRequest Build() => new()
    {
        SystemPrompt = _systemPrompt,
        Content = _content.AsReadOnly(),
        ResponseMode = _mode,
        WebhookUrl = _webhookUrl,
        EventTopic = _eventTopic
    };
}
```

Usage inside a `[Deliberate]` method:

```csharp
var request = CognitiveRequest
    .For("Classify this refund request and determine the appropriate handler")
    .WithText(customerMessage)
    .WithFile(attachmentData, "invoice.pdf", "application/pdf")
    .Build();
```

### 2.3 ICognitiveProvider  -  Framework Abstraction

```csharp
public interface ICognitiveProvider
{
    // Chunk-aggregated  -  background autonomous agents
    // Used inside durable activities  -  deterministic state snapshot
    Task<CognitiveResult> ProcessAsync(
        CognitiveRequest request,
        CancellationToken ct);

    // Streaming  -  human-facing UI only
    // Surfaces via IAgentStreamChannel, never directly from durable activity
    IAsyncEnumerable<string> ProcessStreamAsync(
        CognitiveRequest request,
        CancellationToken ct);

    // Lightweight connectivity check  -  no token consumed
    // Implementation uses IHttpClientFactory  -  never raw HttpClient
    // InMemory implementation always returns true
    Task<bool> PingAsync(CancellationToken ct);

    // Model context window limit  -  read by IContextProvider automatically
    // Framework uses this to determine when compaction is needed
    // LiteLLM provider reads from /models endpoint
    // InMemory provider returns int.MaxValue
    Task<int> GetMaxTokensAsync(CancellationToken ct);
}

public record CognitiveResult
{
    public string Output { get; init; } = string.Empty;

    // Confidence score  -  [Deliberate] threshold evaluated against this
    public float Confidence { get; init; }

    // Populated when confidence is below threshold
    // Carried forward to DeliberateResult.Escalate by framework filter
    public AgentIntent? RefinedIntent { get; init; }

    // LLM reasoning trace  -  surfaces in observability and gap stream
    public string? Reasoning { get; init; }
}
```

Default registration  -  `Microsoft.Extensions.AI` (MEAI):

```csharp
// Developer wires their model provider  -  one line
// ICognitiveProvider resolves against whichever MEAI client is registered
// See Section 17 for LiteLLM proxy wiring
services.AddOpenAIChatClient(modelId, apiKey, endpoint);
```

### 2.4 Streaming Strategy

Streaming (`IAsyncEnumerable<string>`) is a progressive enhancement
for live human-in-the-loop interfaces surfaced via `IAgentStreamChannel`.
Background autonomous agents always use `ProcessAsync` (chunk-aggregated)
to maintain deterministic state snapshots within the durable engine.

### 2.5 IAgentStreamChannel  -  Streaming Handoff Boundary

Durable activities are not natively streaming. The framework provides
a side-channel abstraction keyed on `workflowId`:

```csharp
namespace AgentCore.Streaming;

public interface IAgentStreamChannel
{
    // Framework publishes from inside durable activity
    Task PublishFrameAsync(
        string workflowId,
        AgentStreamFrame frame,
        CancellationToken ct);

    // Gateway subscribes and forwards to WebSocket
    IAsyncEnumerable<AgentStreamFrame> SubscribeAsync(
        string workflowId,
        CancellationToken ct);
}

public record AgentStreamFrame
{
    public string WorkflowId { get; init; } = string.Empty;
    public AgentStreamFrameType Type { get; init; }
    public string Content { get; init; } = string.Empty;
    public DateTimeOffset Timestamp { get; init; } = DateTimeOffset.UtcNow;
}

public enum AgentStreamFrameType
{
    Thinking,    // deliberation in progress
    ToolCalling, // tool being invoked
    Responding,  // final response chunks
    Completed,   // workflow finished
    Faulted      // error surfaced
}
```

Default: `InMemoryAgentStreamChannel` (`System.Threading.Channels`).
Production: implementation package registered via DI  -  core never
references the concrete implementation.

---

## 3. High-Performance Tool Registration

### 3.1 Primary Path  -  Attributes (Default)

Attributes are the default registration mechanism  -  familiar, minimal
boilerplate, consistent with ASP.NET Core conventions:

```csharp
[Deliberate("Assess refund request")]
public async Task<DeliberateResult> AssessRefundIntent(
    CognitiveRequest request, CancellationToken ct) { ... }

[InternalToolCall("Formats currency into localized string")]
public async Task<string> FormatCurrency(decimal amount, string locale) { ... }

[EnterpriseToolCall("Commits refund to SAP billing system")]
public async Task<RefundResult> CommitRefund(
    RefundRequest request, CancellationToken ct) { ... }
```

The framework scans attributed methods during `Initialize()` and builds
tool and deliberation descriptors automatically. Reflection is used only
at startup  -  never on the execution hot path.

### 3.2 Optional Path  -  Fluent Builder (AOT Deployments)

For Native AOT targets where all reflection must be eliminated:

```csharp
protected override void ConfigureTools(IAgentToolBuilder builder)
{
    builder
        .AddTool(t => t
            .Method(FormatCurrency)
            .AsTier(ToolTier.Internal)
            .WithDescription("Formats currency into localized string"))

        .AddTool(t => t
            .Method(CommitRefund)
            .AsTier(ToolTier.Enterprise)
            .WithDescription("Commits refund to SAP billing system")
            .RequirePolicy("SeniorBillingManager"))

        .AddWorker<CommitRefundToSapWorker>();
}

protected override void ConfigureDeliberations(IAgentDeliberationBuilder builder)
{
    builder
        .AddDeliberation(d => d
            .Method(AssessRefundIntent)
            .WithDescription("Assess refund request")
            .WithConfidenceThreshold(0.85f));
}
```

Both paths produce identical runtime behavior. Attribute path is
recommended for all standard deployments. Fluent path is documented
in the AOT deployment guide only.

---

## 4. Distributed Security & Agent Identity

AgentCore bridges the gap between a human's ephemeral identity and
a background worker's long-running execution context using a decoupled
token architecture.

### Phase 1  -  Ingress

The Web API validates the short-lived human JWT. It strips the credential
but maps the verified claims into a `ClaimsPrincipal` carried as metadata
inside the durable workflow context headers (`SecurityContext:UserId`,
`SecurityContext:Claims`).

### Phase 2  -  Execution

The background worker operates under its own OAuth 2.0 Client Credentials
machine token  -  identical to the Digital Worker pattern. The machine
identity performs the actual system action.

### Phase 3  -  Downstream RBAC Handoff

**Pattern 1  -  Live Lookup:**
Worker passes machine token with `X-Impersonated-By-User` header.
Downstream applications execute a live `IDistributedCache` lookup to
verify the human's permissions.

**Pattern 2  -  Token Exchange (RFC 8693):**
Worker exchanges its machine token with the identity provider for a
Human Token containing an `act` (Actor) claim mapping both the machine
identity and human initiator. Audit trail captures both  -  always.

### PrincipalRehydrator

In background workers, `PrincipalRehydrator` reconstructs the
`ClaimsPrincipal` from durable context headers before any tool or
deliberation executes. `IActivityInterceptor`  -  the durable engine
abstraction  -  fires at the start of every activity:

```csharp
internal class AgentContextInterceptor : IActivityInterceptor
{
    public async Task InterceptAsync(ActivityInput input, NextDelegate next)
    {
        var principal = _principalRehydrator.Rehydrate(
            input.Headers["SecurityContext:UserId"],
            input.Headers["SecurityContext:Claims"]);

        _contextAccessor.AgentContext = new AgentExecutionContext
        {
            WorkflowId = input.Headers["WorkflowId"],
            Principal = principal,
            CorrelationId = input.Headers["CorrelationId"]
        };

        await next(input);
    }
}
```

### Extension Methods for Downstream Consumption

```csharp
public static class AgentCoreSecurityExtensions
{
    public static IServiceCollection AddAgentCoreLiveRbacAuth(
        this IServiceCollection services,
        Action<AuthorizationOptions> configurePolicies)
    {
        services.AddHttpContextAccessor();
        services.AddScoped<IAuthorizationHandler, ImpersonatedUserHandler>();
        services.AddAuthorization(configurePolicies);
        return services;
    }
}
```

---

## 5. Agent-Level RBAC & The Omni-Ingress Pattern

### 5.1 The Governing Principle

AgentCore is a consumer of `Microsoft.AspNetCore.Authorization`. All
RBAC is expressed using standard `[Authorize]` attributes. The framework
enforces these automatically at three layers  -  Meta Agent root gate,
agent dispatch, and tool/deliberation execution. Zero AgentCore security
primitives exist.

Authorization is enforced in all environments without exception.
If no identity source is configured, the framework refuses to start.

### 5.2 Standard Registration

```csharp
builder.Services.AddAgentCore();

builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options => { ... });

builder.Services.AddAuthorization(options =>
{
    // Root policy  -  governs Meta Agent entry for all traffic
    options.AddPolicy(AgentCoreConstants.MetaAgentRootPolicy, policy =>
        policy
            .RequireAuthenticatedUser()
            .RequireClaim("tenantId")
            .RequireClaim("agentcore_access", "true"));

    options.AddPolicy("BillingManager",
        p => p.RequireRole("BillingManager"));

    options.AddPolicy("SeniorBillingManager",
        p => p.RequireRole("SeniorBillingManager"));
});
```

### 5.3 The Three Enforcement Layers

```
Layer 1  -  Root Gate (strategy-dependent)
        AgentCore.Routing.Centralized -> Meta Agent root policy enforced
        AgentCore.Routing.Decentralized / Direct -> no root gate
        "Are you allowed to use AgentCore at all?"
        Failure -> 403 immediately, no routing, no manifest exposed

Layer 2  -  Agent [Authorize]
        Always enforced  -  regardless of routing strategy
        "Are you allowed to use this specific agent?"
        Failure -> 403, agent not dispatched

Layer 3  -  Tool / Deliberation [Authorize]
        Always enforced  -  regardless of routing strategy
        "Are you allowed to invoke this specific method?"
        Failure -> 403, method not executed, audit event emitted
```

Layers 2 and 3 are unconditional  -  the framework enforces them after
every `IAgentRoutingStrategy.ResolveAsync` call regardless of which
strategy is active. When using non-centralized strategies, agents must
declare appropriate `[Authorize]` attributes as the sole security
boundary  -  there is no root gate to catch unauthenticated callers first.

### 5.4 The Omni-Ingress Pattern

Framework is entirely agnostic to trigger mechanism  -  REST HTTP, message
queue, Cron scheduler, file system hook. The Ingress Adapter layer has
two responsibilities only: hydrate `TState` and map trigger identity
into durable context headers.

```csharp
public interface IIngressAdapter<TTrigger>
{
    Task<AgentIntent> AdaptAsync(TTrigger trigger, CancellationToken ct);
}
// HTTP      -  identity from JWT bearer token
// Message   -  identity from message headers (pre-validated upstream)
// Cron      -  identity from system ClaimsPrincipal (machine identity)
// All produce AgentIntent with a valid ClaimsPrincipal
```

---

## 6. The Three-Tier Tool Taxonomy & Enterprise Governance

All tool methods divided into three tiers  -  explicit trust boundary
governance. `[Authorize]` attributes combine with any tier  -  RBAC
(who invokes) and tier (how it executes) are orthogonal concerns.

```csharp
namespace AgentCore.Attributes;

// TIER 1  -  Internal (in-memory, pure computation, no network, no LLM)
[AttributeUsage(AttributeTargets.Method)]
public class InternalToolCallAttribute : Attribute
{
    public string Description { get; }
    public InternalToolCallAttribute(string description)
        => Description = description;
}

// TIER 2  -  External (intranet/internet APIs, reads or writes)
[AttributeUsage(AttributeTargets.Method)]
public class ExternalToolCallAttribute : Attribute
{
    public string Description { get; }
    public bool EnableResiliency { get; set; } = true;
    public int CacheDurationSeconds { get; set; } = 0;
    public bool RequiresIdempotency { get; set; } = false;
    public ExternalToolCallAttribute(string description)
        => Description = description;
}

// TIER 3  -  Enterprise (critical systems, machine identity, audit)
[AttributeUsage(AttributeTargets.Method)]
public class EnterpriseToolCallAttribute : Attribute
{
    public string Description { get; }
    public bool RequiresIdempotency { get; set; } = true;
    public bool LogAuditTelemetry { get; set; } = true;
    public EnterpriseToolCallAttribute(string description)
        => Description = description;
}
```

### EnterpriseToolCall = Digital Worker

`[EnterpriseToolCall]` methods operate under the machine's OAuth 2.0
Client Credentials identity  -  identical to the Digital Worker pattern.
The human initiator is preserved via the RFC 8693 `act` claim. No
additional elevation primitives exist.

```csharp
// WHO can invoke -> [Authorize] (human principal RBAC check  -  always first)
// HOW it executes -> [EnterpriseToolCall] (machine identity for system call)
[Authorize(Roles = "SeniorBillingManager")]
[EnterpriseToolCall("Commits large refund to SAP")]
public async Task<RefundResult> CommitLargeRefund(
    RefundRequest request, CancellationToken ct) { ... }

// Enforcement sequence  -  fixed:
// 1. [Authorize] evaluated -> fail = 403, machine token never issued
// 2. [EnterpriseToolCall] executes -> machine identity used for system call
// 3. RFC 8693 act claim captured -> audit: human initiator + machine executor
```

---

## 7. The Hybrid Tool Builder Architecture (AgentBase Engine)

### 7.1 Core Worker Base Classes

Complex infrastructure-heavy tools are broken out into
single-responsibility worker classes. The agent never sees their
dependencies.

```csharp
namespace AgentCore.Workers;

public abstract class InternalToolCallBase<TReq, TResp>
{
    protected readonly ILogger Logger;
    protected InternalToolCallBase(ILogger logger) => Logger = logger;
    public abstract Task<TResp> ExecuteAsync(TReq request, CancellationToken ct);
}

public abstract class ExternalToolCallBase<TReq, TResp>
{
    protected readonly ILogger Logger;
    protected ExternalToolCallBase(ILogger logger) => Logger = logger;
    public abstract bool RequiresIdempotency { get; }
    public abstract Task<TResp> ExecuteAsync(TReq request, CancellationToken ct);
}

public abstract class EnterpriseToolCallBase<TReq, TResp>
{
    protected readonly IAgentContextAccessor ContextAccessor;
    protected readonly ILogger Logger;

    protected EnterpriseToolCallBase(
        IAgentContextAccessor contextAccessor, ILogger logger)
    {
        ContextAccessor = contextAccessor;
        Logger = logger;
    }

    public abstract Task<TResp> ExecuteAsync(TReq request, CancellationToken ct);
}
```

### 7.2 AgentBase  -  The Hosting Contract

```csharp
public abstract class AgentBase<TState> : IHostedService, IAgentHealthSource
    where TState : class, new()
{
    internal AgentToolRegistry ToolRegistry { get; } = new();
    internal AgentDeliberationRegistry DeliberationRegistry { get; } = new();

    public abstract string AgentId { get; }
    public abstract string TaskQueue { get; }

    // Initialize called inside StartAsync  -  after DI construction completes
    // Derived class fields guaranteed initialized  -  virtual constructor trap avoided
    internal void Initialize()
    {
        var toolBuilder = new DefaultAgentToolBuilder(ToolRegistry, this);
        var deliberationBuilder = new DefaultAgentDeliberationBuilder(
            DeliberationRegistry, this);

        ConfigureTools(toolBuilder);
        ConfigureDeliberations(deliberationBuilder);
    }

    protected virtual void ConfigureTools(IAgentToolBuilder builder)
        => builder.AddLocalAttributes();

    protected virtual void ConfigureDeliberations(IAgentDeliberationBuilder builder)
        => builder.AddLocalAttributes();

    public async Task StartAsync(CancellationToken ct)
    {
        Initialize();
        await _registry.PublishAsync(BuildManifest(), ct);
        await StartHeartbeatAsync(ct);
    }

    public async Task StopAsync(CancellationToken ct)
        => await _registry.WithdrawAsync(AgentId, ct);
}
```

### 7.3 AddAgent<T>  -  Formal Contract

```csharp
public static IServiceCollection AddAgent<TAgent>(
    this IServiceCollection services)
    where TAgent : class, IHostedService, IAgentHealthSource
{
    // 1. Register as IHostedService  -  framework starts it with host
    services.AddHostedService<TAgent>();

    // 2. Register as concrete type  -  dispatcher resolves it
    services.AddSingleton<TAgent>();

    // 3. Register as IAgentHealthSource  -  health system reads it
    // Resolves same singleton instance  -  no double instantiation
    services.AddSingleton<IAgentHealthSource>(
        sp => (IAgentHealthSource)sp.GetRequiredService<TAgent>());

    return services;
}
```

### 7.4 AddEnterpriseWorker<T>  -  Three Operations in One Call

```csharp
public static IAgentToolBuilder AddEnterpriseWorker<TWorker>(
    this IAgentToolBuilder builder)
    where TWorker : EnterpriseToolCallBase
{
    builder.Services.AddScoped<TWorker>();
    var descriptor = ToolDescriptorFactory.FromWorkerType<TWorker>();
    builder.Registry.Register(descriptor);
    return builder;
}
```

### 7.5 AgentToolDispatcher  -  MediatR-Style Broker

Workers are never called directly. The dispatcher resolves from DI
and executes  -  RBAC, audit, and interceptor pipeline always run:

```csharp
internal class AgentToolDispatcher
{
    public async Task<string> DispatchAsync(
        string toolName, string toolInput, CancellationToken ct)
    {
        var descriptor = _registry.Resolve(toolName)
            ?? throw new AgentToolException(toolName, "Unknown", "Not found in registry");

        var worker = _serviceProvider.GetRequiredService(descriptor.WorkerType);
        var request = JsonSerializer.Deserialize(toolInput, descriptor.RequestType);
        var result = await descriptor.ExecuteAsync(worker, request, ct);
        return JsonSerializer.Serialize(result);
    }
}
```

### 7.6 Clean Implementation Example

```csharp
[Authorize(Policy = "BillingManager")]
public class SupportBillingAgent : AgentBase<BillingState>
{
    private readonly ICognitiveProvider _cognitive;
    private readonly IAgentStateProvider _state;

    // Four permitted framework services  -  nothing else
    public SupportBillingAgent(
        ICognitiveProvider cognitive,
        IPromptProvider prompts,
        IAgentStateProvider state,
        IAgentCaller caller)
    {
        _cognitive = cognitive;
        _prompts = prompts;
        _state = state;
        _caller = caller;
    }

    public override string AgentId => "support.billing.v1";
    public override string TaskQueue => "billing";

    protected override void ConfigureTools(IAgentToolBuilder builder)
    {
        builder.AddLocalAttributes();
        // CommitRefundToSapWorker owns ISapBillingService  -  agent never sees it
        builder.AddEnterpriseWorker<CommitRefundToSapWorker>();
    }

    protected override void ConfigureDeliberations(IAgentDeliberationBuilder builder)
        => builder.AddLocalAttributes();

    // Deliberation  -  LLM reasoning, framework enforces confidence threshold
    // Prompt resolved from template  -  never hardcoded
    // Returns DeliberateResult  -  framework evaluates threshold and HITL
    [Deliberate("Assess refund request and route to appropriate handler")]
    public async Task<DeliberateResult> AssessRefundIntent(
        CognitiveRequest request, CancellationToken ct)
    {
        var prompt = await _prompts.GetAsync("AssessRefundIntent", new
        {
            customerMessage = request.Content.OfType<TextContent>().First().Text
        }, ct);

        var cognitive = CognitiveRequest
            .For(prompt)
            .WithContent(request.Content)
            .Build();

        var result = await _cognitive.ProcessAsync(cognitive, ct);
        // Developer returns Resolved  -  framework evaluates threshold
        // If below threshold  -  IHumanInTheLoopProvider invoked automatically
        // Developer never writes threshold or HITL logic here
        return DeliberateResult.Resolved(result.Output);
    }

    // Internal tool  -  pure computation, no infrastructure
    [InternalToolCall("Formats currency into localized string")]
    public Task<string> FormatCurrency(decimal amount, string locale)
        => Task.FromResult(
            amount.ToString("C", CultureInfo.GetCultureInfo(locale)));

    // Enterprise tool  -  RBAC + machine identity orthogonal
    // Worker class owns all SAP infrastructure
    [Authorize(Roles = "SeniorBillingManager")]
    [EnterpriseToolCall("Commits refund to SAP billing system")]
    public Task<RefundResult> CommitRefund(
        RefundRequest request, CancellationToken ct)
        // Dispatched via CommitRefundToSapWorker by AgentToolDispatcher
        // This method body never executes directly
        => Task.FromException<RefundResult>(
            new InvalidOperationException("Use AddEnterpriseWorker<T>"));
}

// Worker  -  owns all SAP infrastructure  -  ISapBillingService here, never on agent
public class CommitRefundToSapWorker
    : EnterpriseToolCallBase<RefundRequest, RefundResult>
{
    private readonly ISapBillingService _sap;

    public CommitRefundToSapWorker(
        ISapBillingService sap,
        IAgentContextAccessor contextAccessor,
        ILogger<CommitRefundToSapWorker> logger)
        : base(contextAccessor, logger) => _sap = sap;

    public override async Task<RefundResult> ExecuteAsync(
        RefundRequest request, CancellationToken ct)
        => await _sap.CommitRefundAsync(request, ct);
}
```

---

## 8. Durable Context Execution (AsyncLocal Context Accessor)

```csharp
namespace AgentCore.Context;

public interface IAgentContextAccessor
{
    AgentExecutionContext? AgentContext { get; set; }
}

public class AgentContextAccessor : IAgentContextAccessor
{
    private static readonly AsyncLocal<AgentContextHolder> _contextCurrent = new();

    public AgentExecutionContext? AgentContext
    {
        get => _contextCurrent.Value?.Context;
        set
        {
            var holder = _contextCurrent.Value;
            if (holder != null) holder.Context = null;
            if (value != null)
                _contextCurrent.Value = new AgentContextHolder { Context = value };
        }
    }

    private class AgentContextHolder { public AgentExecutionContext? Context; }
}

public record AgentExecutionContext
{
    public string WorkflowId { get; init; } = string.Empty;
    public string AgentId { get; init; } = string.Empty;
    public ClaimsPrincipal Principal { get; init; } = default!;
    public string CorrelationId { get; init; } = string.Empty;
    public IReadOnlyDictionary<string, string> Metadata { get; init; }
        = new Dictionary<string, string>();
}
```

`IActivityInterceptor` (durable engine abstraction) fires at the start
of every activity, reads context headers, and sets `IAgentContextAccessor`
safely across async boundaries before handing control to the pipeline.

---

## 9. The Extensibility Pipeline (Delegate Pipeline Pattern)

AgentCore provides structural inversion of control via the Delegate
Pipeline Pattern  -  mirroring ASP.NET Core middleware and Action Filters.
Enterprise teams wrap executions with custom policies without touching
agent logic.

### 9.1 Filter Interfaces

```csharp
namespace AgentCore.Pipeline;

// Base  -  all filters carry an execution order
public interface IAgentPipelineFilter
{
    int Order { get; }  // lower = earlier in pipeline
}

public delegate Task<ToolExecutionResult> ToolExecutionDelegate();
public delegate Task<DeliberateResult> DeliberationDelegate();
public delegate Task<RouteDecision> RoutingDelegate();

// Pre/Post tool execution  -  all tiers
public interface IToolExecutionFilter : IAgentPipelineFilter
{
    Task<ToolExecutionResult> OnExecutingAsync(
        ToolExecutionContext context,
        ToolExecutionDelegate next,
        CancellationToken ct);
}

// Pre/Post deliberation
public interface IDeliberationFilter : IAgentPipelineFilter
{
    Task<DeliberateResult> OnDeliberatingAsync(
        DeliberationContext context,
        DeliberationDelegate next,
        CancellationToken ct);
}

// Pre/Post routing  -  fires in Meta Agent
public interface IRoutingFilter : IAgentPipelineFilter
{
    Task<RouteDecision> OnRoutingAsync(
        RoutingContext context,
        RoutingDelegate next,
        CancellationToken ct);
}
```

### 9.2 Filter Contexts

```csharp
public record ToolExecutionContext
{
    public string ToolName { get; init; } = string.Empty;
    public string ToolTier { get; init; } = string.Empty;
    public bool IsEnterpriseTool => ToolTier == "Enterprise";
    public object? Input { get; init; }
    public AgentExecutionContext AgentContext { get; init; } = default!;
    public ClaimsPrincipal Principal { get; init; } = default!;
}

public record DeliberationContext
{
    public string DeliberationName { get; init; } = string.Empty;
    public CognitiveRequest Request { get; set; } = default!;
    public float ConfidenceThreshold { get; init; }
    public CognitiveResult? LastCognitiveResult { get; set; }
    public AgentExecutionContext AgentContext { get; init; } = default!;
}

public record RoutingContext
{
    public AgentIntent Intent { get; init; } = default!;
    public IReadOnlyList<AgentManifest> CandidateManifests { get; init; } = [];
    public ClaimsPrincipal Principal { get; init; } = default!;
}
```

### 9.3 Filter Registration

```csharp
// Filters are always Singleton  -  stateless by contract
// Per-execution state must use IAgentContextAccessor or IAgentStateProvider
// Never use instance fields in filters for per-execution state
builder.Services.AddAgentCore(options =>
{
    options.AddPipelineFilter<PiiScrubbingFilter>(order: 1);
    options.AddPipelineFilter<GlobalAuditFilter>(order: 2);
    // Framework built-in filters auto-registered at Order 0
});
```

### 9.4 Framework Built-In Filters (Auto-Registered at Order 0)

```
AuthorizationToolExecutionFilter      [Authorize] on tool methods
ConfidenceThresholdDeliberationFilter  threshold check on [Deliberate] methods
AuditEnterpriseToolFilter             OTel audit for Enterprise tier tools
HopLimitRoutingFilter                 enforces MaxAgentHops on A2A chains
```

### 9.5 Short-Circuit  -  Never Calling next()

```csharp
// Compliance filter  -  blocks routing entirely
public class ComplianceRoutingFilter : IRoutingFilter
{
    public int Order => 0;

    private readonly IComplianceService _compliance;

    public ComplianceRoutingFilter(IComplianceService compliance)
        => _compliance = compliance;

    public async Task<RouteDecision> OnRoutingAsync(
        RoutingContext context,
        RoutingDelegate next,
        CancellationToken ct)
    {
        if (await _compliance.IsBlockedAsync(context.Intent, ct))
            // Short-circuit  -  next() never called  -  LLM never sees intent
            return RouteDecision.Blocked("Compliance policy violation");

        return await next();
    }
}
```

### 9.6 Stateless Filter  -  Correct Pattern

```csharp
// WRONG  -  instance field shared across all concurrent executions
public class AuditFilter : IToolExecutionFilter
{
    private string _currentTool; // race condition at scale
}

// CORRECT  -  stateless filter, per-execution context carried by context param
public class AuditFilter : IToolExecutionFilter
{
    public int Order => 2;

    private readonly ILogger<AuditFilter> _logger; // singleton-safe

    public AuditFilter(ILogger<AuditFilter> logger) => _logger = logger;

    public async Task<ToolExecutionResult> OnExecutingAsync(
        ToolExecutionContext context,
        ToolExecutionDelegate next,
        CancellationToken ct)
    {
        _logger.LogInformation("Executing {Tool}", context.ToolName);
        var result = await next();
        _logger.LogInformation("Completed {Tool}", context.ToolName);
        return result;
    }
}
```

---

## 10. The Durability Engine Abstraction

### 10.1 IDurabilityEngine  -  The Portability Contract

Agent code never references any concrete engine directly. The engine
is always injected. Swapping engines is a `Program.cs` and package
reference concern only  -  agent code is identical across all tiers.

```csharp
namespace AgentCore.Durability;

public interface IDurabilityEngine
{
    Task<string> StartWorkflowAsync<TState>(
        string agentId,
        string workflowId,
        TState initialState,
        CancellationToken ct);

    Task<TResult> ExecuteActivityAsync<TResult>(
        string workflowId,
        string activityName,
        Func<Task<TResult>> activity,
        ActivityOptions options,
        CancellationToken ct);

    Task SuspendForSignalAsync(
        string workflowId,
        string signalName,
        CancellationToken ct);

    Task ResumeWithSignalAsync(
        string workflowId,
        string signalName,
        object payload,
        CancellationToken ct);

    Task<TState> GetStateAsync<TState>(
        string workflowId,
        CancellationToken ct);

    // Lightweight connectivity check
    // Each implementation defines its own ping strategy
    // InMemory  -  always true, SQLite  -  file readable, distributed  -  endpoint poll
    Task<bool> PingAsync(CancellationToken ct);
}
```

### 10.2 TState  -  Developer-Owned POCO

`TState` is a developer-owned POCO representing the agent's durable
memory. The framework imposes two constraints only  -  `class` and `new()`
 -  required for serialization and instantiation. The framework never
reads, validates, or requires specific properties on `TState`.
Execution metadata (WorkflowId, lifecycle status, timestamps) is
maintained separately by `IDurabilityEngine` and exposed via framework
APIs  -  never imposed on the developer's state shape.

```csharp
// Developer owns this entirely  -  no framework interface, no base class required
public record PayrollState
{
    public string CorrelationId { get; init; } = string.Empty;
    public List<string> ProcessedEmployeeIds { get; init; } = new();
    public decimal TotalDisbursedAmount { get; set; }
    public string CurrentStep { get; set; } = "NotStarted";
}

// Framework constraint  -  mechanical only, not domain-specific
public abstract class AgentBase<TState>
    where TState : class, new()
```

### 10.3 Tier Registration

```csharp
// Default  -  InMemory, zero infrastructure (auto-registered by AddAgentCore)
builder.Services.AddAgentCore();

// Integration / CI  -  single file, no server
builder.Services.AddAgentCore(options =>
    options.UseSqliteDurability("agent-state.db"));

// Production  -  register implementation package of choice
// Concrete engine name lives in implementation package only
builder.Services.AddAgentCore(options =>
    options.UseDistributedDurability(
        builder.Configuration["AgentCore:Durability:Endpoint"]));
```

---

---

## 10a. Agent Caller & Routing Strategy

### 10a.1 IAgentCaller  -  Core Developer Abstraction

`IAgentCaller` is the sole A2A interface in agent constructors. It is
intentionally minimal  -  two methods, stable contract, never changes.
The routing strategy active behind it is invisible to the agent.

```csharp
namespace AgentCore;

// Developer-facing  -  injected into agent constructor
// Routing strategy is resolved transparently by the framework
// Agent code is routing-strategy-agnostic
public interface IAgentCaller
{
    // Durable synchronous  -  caller suspends via IDurabilityEngine
    // until callee completes. Not a thread block.
    Task<AgentResponse> SendAsync(
        AgentIntent intent,
        CancellationToken ct);

    // Event-driven  -  caller publishes to IAgentEventBus and continues
    // immediately. Returns correlationId for result retrieval.
    Task<string> PublishAsync(
        AgentIntent intent,
        CancellationToken ct);
}
```

`IAgentCaller` is intentionally minimal  -  two methods, stable contract,
never changes. Routing vocabulary is extended via .NET extension methods
on `IAgentCaller`, following the same pattern as `System.Linq` extending
`IEnumerable<T>`. Core extensions ship in `AgentCore`, strategy-specific
extensions ship in their respective `AgentCore.Routing.*` packages, and
consumers add their own domain-specific extensions without any framework
involvement. The core interface remains the stable abstraction regardless
of how much vocabulary is layered on top.

### 10a.2 IAgentRoutingStrategy  -  Framework Extension Point

```csharp
namespace AgentCore.Routing;

// Framework-internal  -  strategy implementations resolve RouteDecision
// Developer never references this interface directly
// Consumer implements to provide custom routing logic
public interface IAgentRoutingStrategy
{
    Task<RouteDecision> ResolveAsync(
        AgentIntent intent,
        CancellationToken ct);
}
```

The framework wraps every `ResolveAsync` call  -  RBAC, hop limit, and
correlation propagation are enforced after resolution regardless of
which strategy is active. Custom strategies decide *where* to route.
The framework decides *whether* the route is permitted.

### 10a.3 Provided Strategies

```
AgentCore.Routing.Centralized     IAgentRoutingStrategy
                                    Meta Agent LLM routing (default)
                                    IMetaAgentDispatcher is internal here
                                    Keyword fallback + circuit breaker included

AgentCore.Routing.Decentralized   IAgentRoutingStrategy
                                    Event bus capability lookup
                                    Agents bid on intents via IAgentEventBus
                                    No single point of failure

AgentCore.Routing.Direct          IAgentRoutingStrategy
                                    Explicit target agent declaration
                                    No LLM, no event bus
                                    For deterministic known-at-design-time routing
```

### 10a.4 Custom Strategy  -  Consumer Extension

Consumer implements `IAgentRoutingStrategy` directly  -  no framework
changes needed:

```csharp
// Consumer-defined strategy  -  registered in host, invisible to agents
public class DomainScopedRoutingStrategy : IAgentRoutingStrategy
{
    public async Task<RouteDecision> ResolveAsync(
        AgentIntent intent,
        CancellationToken ct)
    {
        // Own routing logic  -  rules engine, lookup table, LLM, anything
        // Must return a valid RouteDecision
        // Framework enforces RBAC and hop limits after this returns
    }
}
```

### 10a.5 Registration  -  Host Concern Only

```csharp
// Default  -  centralized Meta Agent (auto-registered by AddAgentCoreDefaults)
services.AddAgentCoreDefaults();

// Override  -  decentralized event routing
services.AddAgentCoreRouting<DecentralizedEventRoutingStrategy>(
    context.Configuration.GetSection("AgentCore:Routing"));

// Override  -  custom consumer strategy
services.AddAgentCoreRouting<DomainScopedRoutingStrategy>(
    context.Configuration.GetSection("AgentCore:Routing"));
```

Agent code never changes regardless of which strategy is registered.

### 10a.6 Security Contract  -  All Strategies

> Regardless of routing strategy, agent-level and tool-level `[Authorize]`
> evaluation is always enforced by the framework after every
> `ResolveAsync` call. The Meta Agent root gate applies only when
> `AgentCore.Routing.Centralized` is active. In decentralized or direct
> strategies, agent-level RBAC is the sole security boundary  -  all agents
> must declare appropriate `[Authorize]` attributes. Custom strategies
> cannot bypass framework RBAC enforcement.

---

## 11. The Meta Agent (LLM-Powered Routing Infrastructure)

### 11.1 Design Principle

The Meta Agent is the default implementation of `IAgentRoutingStrategy`
 -  shipped in `AgentCore.Routing.Centralized` and registered automatically
by `AddAgentCoreDefaults()`. The `IAgentCaller` abstraction in agent
constructors is resolved against whichever `IAgentRoutingStrategy` is
registered  -  agent code is routing-strategy-agnostic.

The Meta Agent is a framework-provided default  -  always active when
`AgentCore.Routing.Centralized` is used, never a developer concern.
Developers register agents. The Meta Agent handles routing, discovery,
A2A, loop prevention, and gap detection automatically.

```csharp
// Zero config  -  Meta Agent always present
builder.Services.AddAgentCore();

// Override defaults only if needed
builder.Services.AddAgentCore(options =>
{
    options.ConfigureMetaAgent(meta =>
    {
        meta.RoutingConfidenceThreshold = 0.7f;
        meta.MaxAgentHops = 5;
        meta.OnCapabilityGap = GapStrategy.EscalateToHuman;
    });
});

// Replace entirely  -  advanced, rare
builder.Services.AddAgentCore(options =>
    options.UseCustomMetaAgent<MyMetaAgent>());
```

### 11.2 Three Responsibilities

**Registry**  -  live view of all `AgentManifest` entries via
`IDistributedCache`. Reads only active (non-expired TTL) manifests.

**LLM-Powered Semantic Router**  -  builds routing prompt from live
manifests, asks `ICognitiveProvider` to reason about which agent(s)
handle the intent. No keyword matching, no embedding infrastructure.

**Gap Detector**  -  when no agent can handle an intent, publishes
`CapabilityGapEvent` to `IAgentEventBus` and returns a structured
gap response to the caller.

### 11.3 Root-Level Authorization Gate

```csharp
internal async Task<AgentResponse> HandleAsync(
    AgentIntent intent,
    ClaimsPrincipal principal,
    CancellationToken ct)
{
    // Root gate  -  fires before anything else
    // LLM never sees the intent if this fails
    var rootCheck = await _authorizationService
        .AuthorizeAsync(principal, AgentCoreConstants.MetaAgentRootPolicy);

    if (!rootCheck.Succeeded)
        return AgentResponse.Forbidden(
            "MetaAgent", AgentCoreConstants.MetaAgentRootPolicy);

    var decision = await RouteAsync(intent, principal, ct);
    return await _dispatcher.DispatchAsync(decision, principal, ct);
}
```

### 11.4 Loop Prevention  -  Hard Framework Constraint

```csharp
// Always filters before building routing prompt  -  not configurable
var manifests = (await _registry.GetAllActiveManifestsAsync(ct))
    .Where(m => m.AgentId != AgentCoreConstants.MetaAgentId)
    .Where(m => m.AgentId != intent.CallerAgentId)
    .ToList();
```

### 11.5 RouteDecision Schema

```csharp
public record RouteDecision
{
    public bool IsGap { get; init; }
    public bool IsBlocked { get; init; }
    public string? GapReason { get; init; }
    public IReadOnlyList<AgentRoute> Routes { get; init; } = [];
    public string ReasoningTrace { get; init; } = string.Empty;

    public static RouteDecision Blocked(string reason) =>
        new() { IsBlocked = true, GapReason = reason };
}

public record AgentRoute
{
    public string AgentId { get; init; } = string.Empty;
    public string TaskQueue { get; init; } = string.Empty;
    public string SubIntent { get; init; } = string.Empty;
    public RouteConfidence Confidence { get; init; }
    public bool RequiresAggregation { get; init; }
}

public enum RouteConfidence { High, Medium, Low }
```

### 11.6 AddAgentCore  -  Default Registrations

```csharp
public static IServiceCollection AddAgentCore(
    this IServiceCollection services,
    Action<AgentCoreOptions>? configure = null)
{
    var options = new AgentCoreOptions();
    configure?.Invoke(options);

    // All defaults  -  swappable via IDistributedCache, etc.
    services.TryAddSingleton<IDistributedCache, MemoryDistributedCache>();
    services.TryAddSingleton<IDurabilityEngine, InMemoryDurabilityEngine>();
    services.TryAddSingleton<IAgentEventBus, InMemoryAgentEventBus>();
    services.TryAddSingleton<IAgentStreamChannel, InMemoryAgentStreamChannel>();
    services.TryAddSingleton<IAgentStateProvider, InMemoryAgentStateProvider>();
    services.TryAddSingleton<IKeywordRouter, DefaultKeywordRouter>();

    // Always registered  -  Meta Agent is not optional
    services.AddSingleton<IAgentRegistry, DistributedCacheAgentRegistry>();
    services.AddSingleton<IMetaAgent, MetaAgent>();
    services.AddSingleton<IAgentDispatcher, MetaAgentDispatcher>();

    // Resilience  -  Microsoft.Extensions.Resilience, no concrete library
    services.AddResiliencePipeline(
        AgentCoreConstants.MetaAgentRoutingPipeline, ConfigureRoutingPipeline);
    services.AddResiliencePipeline(
        AgentCoreConstants.ExternalToolPipeline, ConfigureExternalToolPipeline);

    // HTTP  -  IHttpClientFactory for webhook and health delivery
    services.AddHttpClient(AgentCoreConstants.WebhookHttpClient);
    services.AddHttpClient(AgentCoreConstants.CognitiveHealthClient,
        client => client.Timeout = TimeSpan.FromSeconds(3));

    return services;
}
```

`TryAddSingleton` throughout  -  developer-registered implementations
always take precedence. No conflicts, no surprises.

---

## 12. The Meta Agent Fail-Safe

### 12.1 Three-Tier Fallback Strategy

```
Primary:  ICognitiveProvider LLM routing (intelligent, semantic)
Fallback: IKeywordRouter keyword matching (deterministic, always works)
Final:    AgentRoutingException -> gap event published -> structured response
```

### 12.2 Resilience Pipeline

```csharp
// Registered automatically by AddAgentCore
// Microsoft.Extensions.Resilience  -  no concrete library reference
private static void ConfigureRoutingPipeline(ResiliencePipelineBuilder builder)
{
    builder
        .AddRetry(new RetryStrategyOptions
        {
            MaxRetryAttempts = 2,
            Delay = TimeSpan.FromMilliseconds(500),
            BackoffType = DelayBackoffType.Exponential
        })
        .AddTimeout(TimeSpan.FromSeconds(10))
        .AddCircuitBreaker(new CircuitBreakerStrategyOptions
        {
            FailureRatio = 0.5,
            SamplingDuration = TimeSpan.FromSeconds(30),
            MinimumThroughput = 5,
            BreakDuration = TimeSpan.FromSeconds(15)
        })
        .AddFallback(new FallbackStrategyOptions<RouteDecision>
        {
            // Keyword router activates when LLM unavailable or circuit open
            FallbackAction = ctx =>
                ValueTask.FromResult(_keywordRouter.Route(ctx.Context.Intent, manifests))
        });
}
```

### 12.3 IKeywordRouter  -  Deterministic Fallback

```csharp
namespace AgentCore.Routing;

// Internal to framework  -  developer never implements or references this
internal interface IKeywordRouter
{
    RouteDecision Route(
        AgentIntent intent,
        IReadOnlyList<AgentManifest> manifests);
}

// Default implementation  -  pure .NET, no external dependencies
internal class DefaultKeywordRouter : IKeywordRouter
{
    public RouteDecision Route(
        AgentIntent intent,
        IReadOnlyList<AgentManifest> manifests)
    {
        var intentWords = Tokenize(intent.Text);

        var scored = manifests
            .Select(m => new
            {
                Manifest = m,
                Score = m.Capabilities
                    .SelectMany(c => Tokenize(c))
                    .Intersect(intentWords, StringComparer.OrdinalIgnoreCase)
                    .Count()
            })
            .Where(x => x.Score > 0)
            .OrderByDescending(x => x.Score)
            .ToList();

        if (!scored.Any())
            return new RouteDecision
            {
                IsGap = true,
                GapReason = "No keyword match found  -  capability gap detected",
                ReasoningTrace = "Keyword fallback active (LLM unavailable)"
            };

        var best = scored.First();
        return new RouteDecision
        {
            Routes =
            [
                new AgentRoute
                {
                    AgentId = best.Manifest.AgentId,
                    TaskQueue = best.Manifest.TaskQueue,
                    SubIntent = intent.Text,
                    // Always Low  -  signals keyword fallback to observability
                    Confidence = RouteConfidence.Low
                }
            ],
            ReasoningTrace =
                $"Keyword fallback active. " +
                $"Matched '{best.Manifest.AgentId}' score {best.Score}. " +
                $"LLM unavailable."
        };
    }

    // Pure .NET  -  string split, no external tokenizer
    private static IEnumerable<string> Tokenize(string text) =>
        text.Split(
                ' ', '-', '_', ',', '.',
                StringSplitOptions.RemoveEmptyEntries)
            .Select(w => w.Trim())
            .Where(w => w.Length > 2); // filter short stop words by length
}
```

### 12.4 Explicit Failure Behaviors

```csharp
// Empty registry  -  no agents registered yet
if (!manifests.Any())
{
    await _eventBus.PublishAsync(
        new CapabilityGapEvent(intent, "No agents registered"), ct);
    return AgentResponse.Gap(
        "No agents are currently available. Please try again shortly.");
}

// All candidates fail RBAC for this principal
if (decision.Routes.All(r => r.Confidence == RouteConfidence.Low
    && routeChecks.All(c => !c.AuthorizationPassed)))
    return AgentResponse.Forbidden(
        "MetaAgent", AgentCoreConstants.MetaAgentRootPolicy);
```

---

## 13. Agent-to-Agent (A2A) Communication

### 13.1 Design Principle

Agents express intent  -  never hold direct references to other agents.
`IAgentCaller` is the sole A2A interface. The active `IAgentRoutingStrategy`
owns all routing decisions. RBAC, hop limits, and correlation propagation
apply on every hop  -  identical to client-originated calls.

### 13.2 IAgentCaller  -  A2A Usage

```csharp
public class OrderProcessingAgent : AgentBase<OrderState>
{
    private readonly ICognitiveProvider _cognitive;
    private readonly IAgentCaller _caller;

    public OrderProcessingAgent(
        ICognitiveProvider cognitive,
        IPromptProvider prompts,
        IAgentCaller caller)
    {
        _cognitive = cognitive;
        _caller = caller;
    }

    public override string AgentId => "order.processing.v1";
    public override string TaskQueue => "orders";

    [EnterpriseToolCall("Triggers invoice generation after order confirmation")]
    public async Task<InvoiceResult> RequestInvoiceGeneration(
        OrderConfirmedEvent order, CancellationToken ct)
    {
        var response = await _caller.SendAsync(
            AgentIntent
                .For($"Generate invoice for order {order.OrderId} " +
                     $"amount {order.TotalAmount}")
                .WithPrincipal(_contextAccessor.AgentContext.Principal)
                .WithCorrelation(_contextAccessor.AgentContext.CorrelationId)
                .Build(), ct);

        return response.As<InvoiceResult>();
    }
}
```

### 13.3 SendAsync  -  Durable Suspension Contract

When `SendAsync` is called the framework:

1. Dispatches intent to callee task queue via Meta Agent
2. Checkpoints caller workflow state via `IDurabilityEngine.SuspendForSignalAsync`
3. Caller process can crash, restart, or scale down  -  checkpoint survives
4. Engine replays caller workflow history to suspension point on restart
5. Callee completes and signals back via `ResumeWithSignalAsync`
6. `SendAsync` returns result  -  restart is completely transparent

```csharp
// Framework-internal  -  developer never writes this
internal async Task<AgentResponse> SendAsync(
    AgentIntent intent,
    RouteDecision decision,
    CancellationToken ct)
{
    // Signal name namespaced per correlation  -  concurrent A2A never collides
    var signalName = $"A2AResponse:{intent.CorrelationId}";

    // Dispatch to callee
    await _durabilityEngine.StartWorkflowAsync(
        decision.Routes[0].AgentId,
        intent.CorrelationId,
        intent, ct);

    // Checkpoint caller  -  durable suspension, process can crash here safely
    await _durabilityEngine.SuspendForSignalAsync(
        _contextAccessor.AgentContext.WorkflowId,
        signalName, ct);

    // Resumed here  -  engine replayed to this point if caller restarted
    return await _durabilityEngine.GetSignalPayloadAsync<AgentResponse>(
        _contextAccessor.AgentContext.WorkflowId,
        signalName, ct);
}
```

**Race condition handling**  -  if callee completes before caller persists
suspension, `ResumeWithSignalAsync` queues the signal until suspension
is registered. This is an `IDurabilityEngine` implementation contract  - 
not something agent code handles.

**InMemory behavior**  -  `InMemoryDurabilityEngine` uses
`TaskCompletionSource` for in-process signal delivery. Crash recovery
is not available in dev  -  honest and expected. Concurrent A2A within
the same process works correctly.

### 13.4 PublishAsync  -  Event-Driven Result Delivery

When `PublishAsync` is called the framework:

1. Publishes intent to `IAgentEventBus`  -  caller continues immediately
2. Returns `correlationId`  -  key for result retrieval
3. Callee completes independently
4. Framework writes callee result to two locations automatically:
   - `IAgentEventBus` under topic `agentcore.result.{correlationId}`
   - `IAgentStateProvider` session scope under key `result:{correlationId}`

```csharp
// Framework-internal  -  fires when any PublishAsync-dispatched workflow completes
internal async Task OnWorkflowCompletedAsync(
    string workflowId,
    string correlationId,
    AgentResponse response,
    CancellationToken ct)
{
    // Path 1  -  event bus (reactive, no polling)
    await _eventBus.PublishAsync(new AgentEventEnvelope
    {
        CorrelationId = correlationId,
        Topic = $"agentcore.result.{correlationId}",
        Output = JsonSerializer.Serialize(response),
        PublishedAt = DateTimeOffset.UtcNow
    }, ct);

    // Path 2  -  session state (polling, simpler)
    await _stateProvider.SetSessionAsync(
        $"result:{correlationId}", response, ct);
}
```

Caller retrieves result via either path  -  chooses based on need:

```csharp
[EnterpriseToolCall("Triggers invoice generation asynchronously")]
public async Task<string> RequestInvoiceAsync(
    OrderConfirmedEvent order, CancellationToken ct)
{
    // Publish  -  returns correlationId, continues immediately
    var correlationId = await _dispatcher.PublishAsync(
        AgentIntent
            .For($"Generate invoice for order {order.OrderId}")
            .WithPrincipal(_contextAccessor.AgentContext.Principal)
            .WithCorrelation(_contextAccessor.AgentContext.CorrelationId)
            .Build(), ct);

    // Store correlationId for later retrieval
    await _state.SetSessionAsync(
        $"invoice_correlation_{order.OrderId}", correlationId, ct);

    return correlationId;
}

// Later  -  poll session state when result is needed
var result = await _state.GetSessionAsync<AgentResponse>(
    $"result:{correlationId}", ct);

// Or  -  subscribe to event bus topic for reactive delivery
// agentcore.result.{correlationId}
// Wired in host via standard IAgentEventBus subscription
```

### 13.5 Framework-Managed Fields

`CallerAgentId` and `HopCount` are set by the framework automatically
on every A2A call. Developer never sets these fields:

```csharp
// Framework sets these before dispatching  -  developer intent only
public record AgentIntent
{
    public string Text { get; init; } = string.Empty;
    public IReadOnlyList<CognitiveContentPart> Content { get; init; } = [];
    public ClaimsPrincipal Principal { get; init; } = default!;

    // Framework-propagated  -  never set by developer
    public string CorrelationId { get; init; } = Guid.NewGuid().ToString();
    public string? CallerAgentId { get; init; }
    public int HopCount { get; init; } = 0;

    public string? TenantId { get; init; }
    public IReadOnlyList<string> GrantedPolicies { get; init; } = [];
    public CognitiveResponseMode ResponseMode { get; init; }
        = CognitiveResponseMode.Direct;
    public string? WebhookUrl { get; init; }
    public string? EventTopic { get; init; }

    public static AgentIntentBuilder For(string text) => new(text);
}
```

### 13.6 Correlated Workflows

`CorrelationId` carries the parent workflow ID through the entire hop
chain. All child workflows linked to the originating request in
observability automatically  -  zero developer instrumentation:

```
wf_order_001  OrderProcessingAgent  Running
  +- wf_billing_002  BillingAgent  Completed  (child, correlated)
```

### 13.7 Decision Trace  -  Restart Visibility

Two trace events make restart transparent:

```csharp
// Caller suspended waiting for A2A signal
public sealed record A2ASuspendedEvent(
    string CallerWorkflowId,
    string CalleeAgentId,
    string SignalName,
    string CorrelationId) : DecisionTraceEvent;

// Caller resumed  -  CallerRestarted flag shows if process restarted
public sealed record A2AResumedEvent(
    string CallerWorkflowId,
    string SignalName,
    string CorrelationId,
    bool CallerRestarted,
    TimeSpan SuspendedFor) : DecisionTraceEvent;
```

Console REPL `trace` command surfaces restart transparently:

```
[00:00:00.201] A2ASuspended
               Signal: A2AResponse:corr_001
               Waiting for: billing.v1

[00:00:00.202] ** Process restarted  -  workflow resumed from checkpoint **

[00:01:23.441] A2AResumed
               CallerRestarted: true  SuspendedFor: 1m 23s

[00:01:23.442] ToolCompleted -> InvoiceResult received
```

---



## 14. The Deliberation System

### 14.1 [Deliberate] Attribute

```csharp
namespace AgentCore.Attributes;

[AttributeUsage(AttributeTargets.Method)]
public class DeliberateAttribute : Attribute
{
    public string Description { get; }

    // Framework default only  -  lowest priority in threshold resolution
    // Overridden at runtime via IAgentStateProvider or IConfiguration
    // See Section 14.3 for full resolution order
    public float DefaultConfidenceThreshold { get; set; } = 0.75f;

    public DeliberateAttribute(string description)
        => Description = description;
}
```

### 14.2 DeliberateResult  -  Sealed Hierarchy

`DeliberateResult` is an abstract sealed hierarchy  -  each type carries
only what it needs. No god class, no nullable fields for unrelated cases.
The framework dispatches via exhaustive pattern matching  -  adding a new
result type forces handling everywhere at compile time.

```csharp
namespace AgentCore.Deliberation;

// Base  -  factory methods only, no shared fields
public abstract record DeliberateResult
{
    public static DeliberateResult Resolved(string output)
        => new ResolvedResult(output);

    public static DeliberateResult Streaming(IAsyncEnumerable<string> stream)
        => new StreamingResult(stream);

    public static DeliberateResult Webhook(string url)
        => new WebhookResult(url);

    public static DeliberateResult Event(string topic)
        => new EventResult(topic);

    public static DeliberateResult Escalate(AgentIntent intent, string reason)
        => new EscalatedResult(intent, reason);

    public static DeliberateResult ForwardTo(
        string agentId, string capability,
        CognitiveRequest input, string reason)
        => new ForwardedResult(agentId, capability, input, reason);

    public static DeliberateResult HumanInTheLoop(HumanInTheLoopRequest request, string reason)
        => new HumanInTheLoopDeliberateResult(request, reason);
}

// Resolved  -  confident synchronous answer
public sealed record ResolvedResult(string Output) : DeliberateResult;

// Streaming  -  progressive output via IAgentStreamChannel
public sealed record StreamingResult(
    IAsyncEnumerable<string> Stream) : DeliberateResult;

// Webhook  -  framework POSTs result when complete
public sealed record WebhookResult(string WebhookUrl) : DeliberateResult;

// Event  -  framework publishes to topic when complete
public sealed record EventResult(string EventTopic) : DeliberateResult;

// Escalated  -  Meta Agent re-routes via LLM (non-deterministic)
public sealed record EscalatedResult(
    AgentIntent Intent,
    string Reason) : DeliberateResult;

// Forwarded  -  Meta Agent forwards to declared target (deterministic)
// Meta Agent still executes  -  RBAC, hop limits, correlation enforced
public sealed record ForwardedResult(
    string TargetAgentId,
    string TargetCapability,
    CognitiveRequest Input,
    string Reason) : DeliberateResult;

// HumanInTheLoop  -  human decision required before proceeding
public sealed record HumanInTheLoopDeliberateResult(
    HumanInTheLoopRequest Request,
    string Reason) : DeliberateResult;
```

Framework dispatch  -  exhaustive, compiler-enforced:

```csharp
// Framework-internal  -  developer never writes this
internal async Task<AgentResponse> DispatchAsync(
    DeliberateResult result, CancellationToken ct) => result switch
{
    ResolvedResult r         => AgentResponse.From(r.Output),
    StreamingResult r        => AgentResponse.Stream(r.Stream),
    WebhookResult r          => AgentResponse.Webhook(r.WebhookUrl),
    EventResult r            => AgentResponse.Event(r.EventTopic),
    EscalatedResult r        => await _metaAgent.RouteAsync(r.Intent, ct),
    ForwardedResult r        => await _metaAgent.ForwardAsync(r, ct),
    HumanInTheLoopDeliberateResult r   => await _hitlProvider.RequestAsync(r.Request, ct),
    _                        => throw new AgentRoutingException(
                                    _intent, "Unknown DeliberateResult type")
};
```

### 14.3 Confidence Threshold Resolution

The effective threshold is resolved at runtime in priority order.
Developer never hardcodes a threshold value in method bodies:

```
Priority 1  -  IAgentStateProvider.GetLocalAsync("deliberation:{name}:threshold")
             Operator-configured per agent at runtime  -  survives restart
             Allows tuning without redeployment

Priority 2  -  IConfiguration["AgentCore:Deliberation:{Name}:Threshold"]
             Deployment-configured per deliberation method

Priority 3  -  [Deliberate] attribute DefaultConfidenceThreshold
             Developer-declared compile-time fallback

Priority 4  -  Framework default: 0.75f
             When nothing else is configured
```

```csharp
// Framework-internal  -  ConfidenceThresholdDeliberationFilter
private async Task<float> ResolveThresholdAsync(
    DeliberationContext context, CancellationToken ct)
{
    // Priority 1  -  runtime operator override
    var runtime = await _state.GetLocalAsync<float>(
        $"deliberation:{context.DeliberationName}:threshold", ct);
    if (runtime.HasValue) return runtime.Value;

    // Priority 2  -  deployment configuration
    var config = _configuration.GetValue<float?>(
        $"AgentCore:Deliberation:{context.DeliberationName}:Threshold");
    if (config.HasValue) return config.Value;

    // Priority 3  -  attribute default
    if (context.AttributeDefaultThreshold > 0)
        return context.AttributeDefaultThreshold;

    // Priority 4  -  framework default
    return 0.75f;
}
```

### 14.4 Routing Flow

```
[Deliberate] method returns DeliberateResult.Resolved(output)
        |
        v
ConfidenceThresholdDeliberationFilter
        |
        +-- Confidence >= threshold
        |       -> pass through -> caller receives DeliberateResult
        |
        +-- Confidence < threshold
                |
                v
        IHumanInTheLoopProvider.RequestAsync(HumanInTheLoopRequest)
                |
                +-- Approved    -> use LLM output, proceed
                +-- Overridden  -> use human answer, proceed
                +-- Rejected    -> EscalatedResult to Meta Agent
                +-- TimedOut    -> EscalatedResult to Meta Agent
```

### 14.5 Webhook Delivery Contract

```csharp
// Framework delivery  -  fixed, not developer-configurable
// IHttpClientFactory used  -  never raw HttpClient
public record WebhookDeliveryOptions
{
    public int MaxRetries { get; init; } = 3;
    public TimeSpan RetryBackoff { get; init; } = TimeSpan.FromSeconds(5);
    // HMAC-SHA256  -  framework signs payload automatically
    // Header: X-AgentCore-Signature: sha256=<hmac>
    public string SigningSecret { get; init; } = string.Empty;
}

public record AgentWebhookPayload
{
    public string WorkflowId { get; init; } = string.Empty;
    public string AgentId { get; init; } = string.Empty;
    public string CorrelationId { get; init; } = string.Empty;
    public string Output { get; init; } = string.Empty;
    public DateTimeOffset CompletedAt { get; init; }
}
```

### 14.6 Event Delivery Contract

```csharp
public record AgentEventEnvelope
{
    public string EventId { get; init; } = Guid.NewGuid().ToString();
    public string WorkflowId { get; init; } = string.Empty;
    public string AgentId { get; init; } = string.Empty;
    public string CorrelationId { get; init; } = string.Empty;
    public string Topic { get; init; } = string.Empty;
    public string Output { get; init; } = string.Empty;
    public DateTimeOffset PublishedAt { get; init; } = DateTimeOffset.UtcNow;
}

public interface IAgentEventBus
{
    Task PublishAsync(AgentEventEnvelope envelope, CancellationToken ct);
}
// Topic ownership  -  developer creates topics externally
// Framework publishes only, never creates topics
```

---

## 14a. HumanInTheLoop Provider

### 14a.1 IHumanInTheLoopProvider

```csharp
namespace AgentCore.HumanInTheLoop;

public interface IHumanInTheLoopProvider
{
    Task<HumanInTheLoopResult> RequestAsync(
        HumanInTheLoopRequest request,
        CancellationToken ct);
}

public record HumanInTheLoopRequest
{
    public string WorkflowId { get; init; } = string.Empty;
    public string DeliberationName { get; init; } = string.Empty;
    public string Question { get; init; } = string.Empty;
    public string Context { get; init; } = string.Empty;
    public float ActualConfidence { get; init; }
    public float RequiredThreshold { get; init; }
    public IReadOnlyList<string> Options { get; init; } = [];
    public TimeSpan? Timeout { get; init; }
}

public record HumanInTheLoopResult
{
    public HumanInTheLoopResultType Type { get; init; }
    public string? HumanDecision { get; init; }
    public string? HumanReasoning { get; init; }
    public string? ApprovedBy { get; init; }
    public DateTimeOffset? RespondedAt { get; init; }
}

public enum HumanInTheLoopResultType
{
    Approved,    // human approved LLM output  -  proceed as-is
    Overridden,  // human provided own answer  -  use it instead
    Rejected,    // human rejected  -  escalate to Meta Agent
    TimedOut     // no response within timeout  -  escalate to Meta Agent
}
```

### 14a.2 ConsoleHumanInTheLoopProvider  -  Default

```csharp
// Default  -  ships in AgentCore.Console, no extra package needed
// Pauses execution, presents decision to developer interactively
// Makes HITL visible and testable with zero infrastructure
internal class ConsoleHumanInTheLoopProvider : IHumanInTheLoopProvider
{
    public async Task<HumanInTheLoopResult> RequestAsync(
        HumanInTheLoopRequest request, CancellationToken ct)
    {
        Console.WriteLine();
        Console.WriteLine("+==========================================+");
        Console.WriteLine("|         HUMAN INPUT REQUIRED             |");
        Console.WriteLine("+==========================================+");
        Console.WriteLine($"Deliberation : {request.DeliberationName}");
        Console.WriteLine($"Confidence   : {request.ActualConfidence:P0} " +
                          $"(threshold: {request.RequiredThreshold:P0})");
        Console.WriteLine($"Question     : {request.Question}");
        Console.WriteLine($"Context      : {request.Context}");

        if (request.Options.Any())
        {
            Console.WriteLine("Options:");
            for (var i = 0; i < request.Options.Count; i++)
                Console.WriteLine($"  [{i + 1}] {request.Options[i]}");
        }

        Console.WriteLine();
        Console.WriteLine("Actions: (A)pprove  (O)verride  (R)eject");
        Console.Write("> ");

        var action = (Console.ReadLine() ?? "A").Trim().ToUpperInvariant();

        return action switch
        {
            "O" or "OVERRIDE" => await ReadOverrideAsync(ct),
            "R" or "REJECT"   => new HumanInTheLoopResult(
                                     Type: HumanInTheLoopResultType.Rejected,
                                     ApprovedBy: "console",
                                     RespondedAt: DateTimeOffset.UtcNow),
            _                 => new HumanInTheLoopResult(
                                     Type: HumanInTheLoopResultType.Approved,
                                     ApprovedBy: "console",
                                     RespondedAt: DateTimeOffset.UtcNow)
        };
    }

    private static async Task<HumanInTheLoopResult> ReadOverrideAsync(CancellationToken ct)
    {
        Console.WriteLine("Enter your decision:");
        Console.Write("> ");
        var decision = Console.ReadLine() ?? string.Empty;

        Console.WriteLine("Enter your reasoning (optional):");
        Console.Write("> ");
        var reasoning = Console.ReadLine();

        return new HumanInTheLoopResult(
            Type: HumanInTheLoopResultType.Overridden,
            HumanDecision: decision,
            HumanReasoning: string.IsNullOrWhiteSpace(reasoning) ? null : reasoning,
            ApprovedBy: "console",
            RespondedAt: DateTimeOffset.UtcNow);
    }
}
```

### 14a.3 DurableHumanInTheLoopProvider  -  Production

```csharp
// AgentCore.HumanInTheLoop.Durable
// Suspends workflow via IDurabilityEngine  -  durable, survives crash
// Human signals via management gateway:
//   POST /api/agent/{workflowId}/signal/HumanInTheLoopResponse
internal class DurableHumanInTheLoopProvider : IHumanInTheLoopProvider
{
    public async Task<HumanInTheLoopResult> RequestAsync(
        HumanInTheLoopRequest request, CancellationToken ct)
    {
        await _durabilityEngine.SuspendForSignalAsync(
            request.WorkflowId, "HumanInTheLoopResponse", ct);

        var payload = await _durabilityEngine
            .GetSignalPayloadAsync<HumanInTheLoopSignalPayload>(
                request.WorkflowId, "HumanInTheLoopResponse", ct);

        return new HumanInTheLoopResult(
            Type: payload.Type,
            HumanDecision: payload.Decision,
            HumanReasoning: payload.Reasoning,
            ApprovedBy: payload.ApprovedBy,
            RespondedAt: DateTimeOffset.UtcNow);
    }
}
```



## 15. Client Gateway (REST & WebSocket)

Clients talk to one stable surface  -  the Meta Agent gateway.
Developers write zero routing logic.

```csharp
// Program.cs  -  complete gateway setup
builder.Services.AddAgentCore();
app.MapAgentGateway("/api/agent");    // REST
app.MapAgentStream("/agent/stream");  // WebSocket
```

### REST  -  Request/Response

```
POST /api/agent
{
  "intent": "Process a refund of $120 for invoice INV-4421",
  "context": { "tenantId": "acme" }
}

-> 202 Accepted
{
  "workflowId": "wf_a1b2c3",
  "statusUrl": "/api/agent/wf_a1b2c3/status"
}
```

Client polls status URL. Result available at same URL on completion.
Durable engine internals never exposed to clients.

### WebSocket  -  Streaming

```
WS /agent/stream
-> Client connects
-> Sends intent as first message
-> Receives AgentStreamFrame sequence:
    { type: "Thinking",    content: "Classifying refund intent..." }
    { type: "ToolCalling", content: "CommitRefundToSapWorker" }
    { type: "Responding",  content: "Refund of $120.00 processed." }
    { type: "Completed",   content: "" }
-> HITL pause frames surfaced here for human approval
```

---

## 16. Agent Manifest & Dynamic Registration

### 16.1 AgentManifest

```csharp
public record AgentManifest
{
    public string AgentId { get; init; } = string.Empty;
    public string DisplayName { get; init; } = string.Empty;
    public string TaskQueue { get; init; } = string.Empty;
    public string Version { get; init; } = string.Empty;

    // Derived automatically from [Deliberate] and [ToolCall] descriptions
    // No separate capability declaration needed
    public IReadOnlyList<string> Capabilities { get; init; } = [];
    public IReadOnlyList<ToolDescriptor> Tools { get; init; } = [];
    public IReadOnlyList<string> RequiredPolicies { get; init; } = [];

    public TimeSpan HeartbeatInterval { get; init; } = TimeSpan.FromSeconds(30);
    public TimeSpan RegistryTtl { get; init; } = TimeSpan.FromSeconds(90);
}
```

### 16.2 Capabilities  -  Derived Automatically

```csharp
// Framework derives at Initialize() time  -  developer writes zero extra code
var capabilities = ToolRegistry.Descriptors
    .Concat(DeliberationRegistry.Descriptors)
    .Select(d => d.Description)
    .ToList();
```

### 16.3 Dynamic Registration Lifecycle

```
AgentBase.StartAsync() fires
        |
        v
Initialize()  -  ConfigureTools + ConfigureDeliberations
        |
        v
AgentManifest built from registries
        |
        v
IDistributedCache.SetAsync(manifest, TTL: 90s)
        |
        v
Heartbeat loop starts  -  refreshes TTL every 30s
        |
        v
Meta Agent includes agent on next routing call

Graceful shutdown:
IDistributedCache.RemoveAsync(agentId)

Crash (ungraceful):
TTL expires at 90s  -  manifest auto-removed
Meta Agent excludes agent automatically on next call
```

### 16.4 Hosts.Dev  -  Auto-Discovery

When multiple agents are loaded into one host, each `AddAgent<T>()`
registers an `IHostedService`. The host starts all services on `RunAsync()`.
Each `AgentBase.StartAsync()` publishes its manifest. The Meta Agent reads
all published manifests on the next routing call. Zero extra configuration.

```csharp
// Hosts.Dev/Program.cs
services.AddAgentCore(); // IDistributedCache -> MemoryDistributedCache (default)
services.AddAgent<SupportBillingAgent>(); // publishes manifest on start
services.AddAgent<OrderProcessingAgent>(); // publishes manifest on start
services.AddAgent<PayrollAgent>();         // publishes manifest on start
// All three immediately routable  -  Meta Agent discovers automatically
```

---

## 17. LiteLLM Proxy  -  Model Swapping

LiteLLM proxy sits behind `ICognitiveProvider` via MEAI. The framework
never references LiteLLM directly  -  it is one possible backing for the
MEAI abstraction.

```
Developer code -> ICognitiveProvider -> MEAI -> LiteLLM Proxy -> Model
                                                    |
                                          Dev:  Local model (Ollama etc.)
                                          Prod: Cloud model (Azure OpenAI etc.)
```

### Convention Over Configuration

```csharp
// Program.cs  -  environment drives model selection
// Pure .NET  -  builder.Environment, IConfiguration, MEAI
// Zero AgentCore-specific API

builder.Services.AddAgentCore();

if (builder.Environment.IsDevelopment())
{
    // LiteLLM proxy pointing at local model
    builder.Services.AddOpenAIChatClient(
        modelId: builder.Configuration["AgentCore:LLM:Model"],
        apiKey: "not-required",
        endpoint: new Uri(builder.Configuration["AgentCore:LLM:Endpoint"]));
}
else
{
    // LiteLLM proxy pointing at production model
    builder.Services.AddOpenAIChatClient(
        modelId: builder.Configuration["AgentCore:LLM:Model"],
        apiKey: builder.Configuration["AgentCore:LLM:ApiKey"],
        endpoint: new Uri(builder.Configuration["AgentCore:LLM:Endpoint"]));
}
```

Environment configuration  -  `IConfiguration` driven, no code changes:

```bash
# appsettings.Development.json
{
  "AgentCore": {
    "LLM": {
      "Endpoint": "http://localhost:4000",
      "Model": "ollama/llama3"
    }
  }
}

# appsettings.Production.json
{
  "AgentCore": {
    "LLM": {
      "Endpoint": "https://llm-proxy.internal",
      "Model": "azure/gpt-4o",
      "ApiKey": "" // from environment variable or secret store
    }
  }
}
```

### ICognitiveProvider.PingAsync Implementation

```csharp
// Uses IHttpClientFactory  -  never raw HttpClient
// LiteLLM exposes /health natively
internal class DefaultCognitiveProvider : ICognitiveProvider
{
    private readonly IHttpClientFactory _httpClientFactory;
    private readonly ILogger<DefaultCognitiveProvider> _logger;

    public async Task<bool> PingAsync(CancellationToken ct)
    {
        try
        {
            var client = _httpClientFactory.CreateClient(
                AgentCoreConstants.CognitiveHealthClient);
            var response = await client.GetAsync("/health", ct);
            return response.IsSuccessStatusCode;
        }
        catch (Exception ex)
        {
            _logger.LogWarning(ex,
                "Cognitive provider ping failed  -  " +
                "keyword fallback will activate in Meta Agent");
            return false;
        }
    }
}
```

---

## 18. Agent State Provider

### 18.1 Three State Scopes  -  One Interface

`TState` is the workflow execution state  -  persisted by `IDurabilityEngine`,
scoped to a single workflow instance. `IAgentStateProvider` provides
ambient state outside of workflow execution  -  three scopes, one interface,
one injection.

```csharp
namespace AgentCore.State;

public interface IAgentStateProvider
{
    // Scope 1  -  Agent-local
    // Scoped to this agent only  -  invisible to other agents
    // Survives agent restart  -  persisted in backing store
    // Key pattern: agentcore:local:{agentId}:{key}
    Task<T?> GetLocalAsync<T>(string key, CancellationToken ct = default);
    Task SetLocalAsync<T>(string key, T value, CancellationToken ct = default);
    Task DeleteLocalAsync(string key, CancellationToken ct = default);

    // Scope 2  -  Session
    // Scoped to the current workflow run
    // Visible to all agents participating in the same workflow
    // Torn down automatically by framework when workflow Completes or Faults
    // Key pattern: agentcore:session:{workflowId}:{key}
    Task<T?> GetSessionAsync<T>(string key, CancellationToken ct = default);
    Task SetSessionAsync<T>(string key, T value, CancellationToken ct = default);
    Task DeleteSessionAsync(string key, CancellationToken ct = default);

    // Scope 3  -  Global
    // Shared across all agents and all workflows
    // Persists indefinitely  -  developer owns lifecycle
    // Optional TTL per entry
    // Key pattern: agentcore:global:{key}
    Task<T?> GetGlobalAsync<T>(string key, CancellationToken ct = default);
    Task SetGlobalAsync<T>(string key, T value, TimeSpan? ttl = null,
        CancellationToken ct = default);
    Task DeleteGlobalAsync(string key, CancellationToken ct = default);
}
```

### 18.2 Key Scoping  -  Framework Enforced

Developer uses logical key names only. The framework derives the full
namespaced key from `IAgentContextAccessor` automatically. Cross-scope
and cross-agent leaks are structurally impossible:

| Scope | Developer Key | Framework Key |
|---|---|---|
| Local | `"refund_threshold"` | `agentcore:local:{agentId}:refund_threshold` |
| Session | `"fetched_invoices"` | `agentcore:session:{workflowId}:fetched_invoices` |
| Global | `"total_refunds"` | `agentcore:global:total_refunds` |

### 18.3 Lifetime Contracts

| Scope | Lifetime | Visibility | Teardown |
|---|---|---|---|
| Local | Survives restart | This agent only | Explicit delete or agent deregistration |
| Session | Workflow run | All agents in workflow | Framework  -  automatic on Completed/Faulted |
| Global | Indefinite | All agents always | Explicit delete or TTL expiry |

Session teardown is framework-owned  -  developer writes zero cleanup code:

```csharp
// Framework-internal  -  fires on workflow Completed or Faulted
internal class SessionStateTeardownHandler
{
    public async Task OnWorkflowEndedAsync(string workflowId, CancellationToken ct)
        // Removes all keys under agentcore:session:{workflowId}:*
        => await _stateProvider.TeardownSessionAsync(workflowId, ct);
}
```

### 18.4 Default Implementation

```csharp
// Registered automatically by AddAgentCoreDefaults()
// Backed by IDistributedCache  -  MemoryDistributedCache in dev
// Developer upgrades IDistributedCache  -  all three scopes upgrade automatically
services.AddSingleton<IAgentStateProvider, DistributedCacheAgentStateProvider>();
```

### 18.5 Usage in Agent

```csharp
// Scope 1  -  Agent-local: threshold configured per agent, survives restart
[Deliberate("Assess refund request")]
public async Task<DeliberateResult> AssessRefundIntent(
    CognitiveRequest request, CancellationToken ct)
{
    var threshold = await _state.GetLocalAsync<decimal>("refund_threshold", ct)
        ?? 10_000m;

    var prompt = await _prompts.GetAsync("AssessRefundIntent", new
    {
        threshold,
        customerMessage = request.Content.OfType<TextContent>().First().Text
    }, ct);

    var result = await _cognitive.ProcessAsync(
        CognitiveRequest.For(prompt).Build(), ct);
    return DeliberateResult.Resolved(result.Output);
}

// Scope 2  -  Session: invoice data shared across agents in this workflow
[ExternalToolCall("Fetches invoices for a customer")]
public async Task<InvoiceList> FetchInvoices(
    string customerId, CancellationToken ct)
{
    var invoices = await _invoiceService.GetAsync(customerId, ct);
    // Available to all agents participating in this workflow run
    await _state.SetSessionAsync("fetched_invoices", invoices, ct);
    return invoices;
}

// Scope 3  -  Global: total refunds across all agents and workflows
[EnterpriseToolCall("Commits refund to SAP")]
public async Task<RefundResult> CommitRefund(
    RefundRequest request, CancellationToken ct)
{
    var result = await _sap.CommitRefundAsync(request, ct);
    var total = await _state.GetGlobalAsync<decimal>(
        "total_refunds_processed", ct) ?? 0m;
    await _state.SetGlobalAsync(
        "total_refunds_processed", total + request.Amount, ct);
    return result;
}
```



## 19. Health & Readiness

### 19.1 Design  -  No HTTP on AgentBase

`AgentBase<TState>` is a pure `IHostedService`  -  no HTTP dependency.
Health state is reported via `IAgentHealthSource`. The optional
`AgentCore.Management` package surfaces this over HTTP if needed.

### 19.2 IAgentHealthSource

```csharp
namespace AgentCore.Health;

public interface IAgentHealthSource
{
    AgentHealthReport GetReport();
}

public record AgentHealthReport
{
    public string AgentId { get; init; } = string.Empty;
    public AgentHealthStatus Status { get; init; }
    public bool IsRegistered { get; init; }
    public bool DurabilityReachable { get; init; }
    public bool CognitiveReachable { get; init; }
    public bool KeywordFallbackActive { get; init; }
    public DateTimeOffset LastHeartbeat { get; init; }
    public int ActiveWorkflows { get; init; }
    public string? DegradedReason { get; init; }
}

public enum AgentHealthStatus { Healthy, Degraded, Unhealthy }
```

### 19.3 AgentBase Health State  -  Updated by Heartbeat

```csharp
// Framework-internal  -  inside AgentBase.StartAsync and heartbeat loop
private async Task UpdateHealthAsync(CancellationToken ct)
{
    var durabilityOk = await _durabilityEngine.PingAsync(ct);
    var cognitiveOk = await _cognitive.PingAsync(ct);

    _healthReport = new AgentHealthReport
    {
        AgentId = AgentId,
        IsRegistered = true,
        DurabilityReachable = durabilityOk,
        CognitiveReachable = cognitiveOk,
        KeywordFallbackActive = !cognitiveOk,
        LastHeartbeat = DateTimeOffset.UtcNow,

        // Durability down -> Unhealthy (agent cannot process work)
        // Cognitive down -> Degraded (keyword fallback active, still processing)
        Status = !durabilityOk
            ? AgentHealthStatus.Unhealthy
            : !cognitiveOk
                ? AgentHealthStatus.Degraded
                : AgentHealthStatus.Healthy,

        DegradedReason = !cognitiveOk
            ? "Cognitive provider unreachable  -  keyword fallback active"
            : null
    };
}
```

### 19.4 AgentHealthFileWriter  -  Kubernetes Exec Probes

Kubernetes probes via `exec`  -  no HTTP server required:

```csharp
// Framework-internal  -  written on every heartbeat update
internal class AgentHealthFileWriter
{
    private const string LivePath = "/tmp/agentcore-healthy";
    private const string ReadyPath = "/tmp/agentcore-ready";

    public void Update(AgentHealthReport report)
    {
        // Liveness  -  process is alive (file exists = alive)
        if (!File.Exists(LivePath))
            File.WriteAllText(LivePath, "alive");

        // Readiness  -  agent ready to receive work
        if (report.Status == AgentHealthStatus.Unhealthy)
        {
            if (File.Exists(ReadyPath)) File.Delete(ReadyPath);
        }
        else
        {
            File.WriteAllText(ReadyPath, report.Status.ToString());
        }
    }
}
```

### 19.5 Kubernetes Probe Configuration

```yaml
livenessProbe:
  exec:
    command: ["cat", "/tmp/agentcore-healthy"]
  initialDelaySeconds: 10
  periodSeconds: 15
  failureThreshold: 3

readinessProbe:
  exec:
    command: ["cat", "/tmp/agentcore-ready"]
  initialDelaySeconds: 15
  periodSeconds: 10
  failureThreshold: 3

# Agent removed from routing when:
#   Durability unreachable -> Unhealthy -> ready file deleted -> probe fails
# Agent stays in routing when:
#   Cognitive unreachable -> Degraded -> ready file present -> probe passes
#   Keyword fallback handles routing transparently
```

### 19.6 Optional HTTP Surface  -  AgentCore.Management

```csharp
// Install only when HTTP management surface is needed
// dotnet add package AgentCore.Management

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddAgentCore();
builder.Services.AddAgent<SupportBillingAgent>();
builder.Services.AddAgentManagement();

var app = builder.Build();
app.MapAgentManagement("/agent");
// Exposes:
//   GET  /agent/health          -  AgentHealthReport as JSON
//   GET  /agent/workflows        -  active workflow list
//   GET  /agent/workflows/{id}   -  workflow state inspection
//   POST /agent/workflows/{id}/signal  -  HITL signal
await app.RunAsync();
```

---

## 20. Solution Structure & Deployment Topology

### 20.1 Solution Layout

```
solution/
  AgentCore/                        Framework  -  future NuGet package
                                    No concrete library references

  Agents/                           Pure class libraries
    Agents.Billing/                 References AgentCore only
      SupportBillingAgent.cs
      CommitRefundToSapWorker.cs
      BillingState.cs
      Prompts/                      Agent-specific Mustache templates
        AssessRefundIntent.mustache
        FormatCurrency.mustache
    Agents.Orders/                  References AgentCore only
      OrderProcessingAgent.cs
      RequestInvoiceWorker.cs
      OrderState.cs
      Prompts/
        ClassifyOrder.mustache
    Agents.Payroll/                 References AgentCore only
      PayrollAgent.cs
      DisbursePayrollWorker.cs
      PayrollState.cs
      Prompts/
        ProcessPayroll.mustache

  Hosts/                            Thin worker service projects
    Hosts.Dev/                      All agents, all defaults
      Prompts/
        Shared/                     Shared templates  -  all agents
          SystemInstructions.mustache
          ErrorResponse.mustache
    Hosts.Finance/                  Billing + Payroll
    Hosts.Operations/               Orders
    Hosts.All/                      All agents  -  integration test host

  Tests/
    AgentCore.Tests/
    Agents.Billing.Tests/
    Agents.Orders.Tests/
```

### 20.2 The Critical Constraint

`Agents/` projects reference `AgentCore` only  -  never durability packages,
broker packages, or domain infrastructure packages. This constraint is
structural  -  agent code cannot take a concrete engine dependency because
those packages are not referenced in `Agents/` projects.

```
Agents.Billing  ->  AgentCore           [yes]
Agents.Billing  ->  AgentCore.Temporal  [no]  -  not permitted
Agents.Billing  ->  ISapBillingService  [no]  -  domain service goes in worker
```

### 20.3 Host as Thin Wiring Layer

```csharp
// Hosts.Finance/Program.cs  -  complete file, no business logic
var builder = Host.CreateDefaultBuilder(args)
    .ConfigureServices((context, services) =>
    {
        services.AddAgentCore(options =>
            options.UseDistributedDurability(
                context.Configuration["AgentCore:Durability:Endpoint"]));

        // Grouping decision  -  one line per agent
        services.AddAgent<SupportBillingAgent>();
        services.AddAgent<PayrollAgent>();

        services.AddAuthentication().AddJwtBearer(...);
        services.AddAuthorization(options => { ... });

        // Infrastructure services  -  consumed by workers, not agents
        services.AddScoped<ISapBillingService, SapBillingService>();
    });

await builder.Build().RunAsync();
```

### 20.4 Three Deployment Strategies  -  Same Code

**Strategy 1  -  One Host Per Agent (maximum isolation)**

```
Hosts.Billing/    -> SupportBillingAgent only  -  scale independently
Hosts.Orders/     -> OrderProcessingAgent only  -  scale independently
Hosts.Payroll/    -> PayrollAgent only  -  scale independently
```

**Strategy 2  -  Grouped by Domain (balanced)**

```
Hosts.Finance/    -> SupportBillingAgent + PayrollAgent
Hosts.Operations/ -> OrderProcessingAgent + FulfillmentAgent
```

**Strategy 3  -  All in One (dev / early production)**

```
Hosts.Dev/        -> all agents, InMemory durability
Hosts.All/        -> all agents, distributed durability
```

Changing strategy = adding or removing one `AddAgent<T>()` line.
Agent code never changes.

---

## 21. Kubernetes Scale Architecture

### 21.1 Scaling Unit  -  Task Queue per Agent Type

Each agent type has its own task queue. HPA scales on queue depth.
Agents scale completely independently  -  one agent under load never
affects another.

### 21.2 State Under Scale  -  Stateless Replicas

```
Replica 1 picks up workflow wf_001
Replica 1 crashes mid-execution
Replica 2 picks up wf_001 from IDurabilityEngine state store
Execution continues  -  no data loss, no developer intervention
```

This works because `TState` is always in the durable engine state store  - 
never in process memory. Replicas are fully stateless.

### 21.3 HPA Configuration  -  Per Agent Type

```yaml
# Independent HPA per agent  -  framework-agnostic metric name
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: support-billing-agent-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: support-billing-agent
  minReplicas: 1
  maxReplicas: 20
  metrics:
    - type: External
      external:
        metric:
          # agentcore_task_queue_depth  -  implementation package
          # adapts this to engine-native metric
          name: agentcore_task_queue_depth
          selector:
            matchLabels:
              agentcore_queue: billing
        target:
          type: AverageValue
          averageValue: "10"
```

`agentcore_task_queue_depth` is the canonical metric name. Each
`IDurabilityEngine` implementation package provides the adapter
that maps this to its native metric. Developer always references
the canonical name  -  never the engine-specific one.

### 21.4 Deployment Configuration

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: support-billing-agent
spec:
  replicas: 3
  template:
    spec:
      containers:
        - name: agent
          image: acme/hosts-finance:v1
          env:
            - name: AgentCore__LLM__Endpoint
              value: "https://llm-proxy.internal"
            - name: AgentCore__LLM__Model
              value: "azure/gpt-4o"
            - name: AgentCore__Durability__Endpoint
              value: "durability-service:7233"
          livenessProbe:
            exec:
              command: ["cat", "/tmp/agentcore-healthy"]
            initialDelaySeconds: 10
            periodSeconds: 15
          readinessProbe:
            exec:
              command: ["cat", "/tmp/agentcore-ready"]
            initialDelaySeconds: 15
            periodSeconds: 10
```

---

## 22. Developer Experience (Templates, Console REPL & Testing)

### 22.1 Project Scaffolding  -  dotnet new Templates

AgentCore ships a `dotnet new` template pack via `AgentCore.Templates`.
Templates enforce the spec's structural constraints at project creation
time  -  the generated `.csproj` files reference only what they should.
No developer guessing about constructor arguments, base classes, or
folder conventions.

**Install:**

```bash
dotnet new install AgentCore.Templates
```

**Solution template  -  full Agents/ + Hosts/ structure:**

```bash
dotnet new agentcore-solution -n MyAgentPlatform

# Scaffolds:
# MyAgentPlatform/
#   Agents/
#     Agents.Core/               <- shared domain models
#   Hosts/
#     Hosts.Dev/                 <- pre-wired AddAgentCore() + AddAgentCoreDefaults()
#   Tests/
#     AgentCore.Tests/
#   MyAgentPlatform.sln
```

**Agent item template  -  class library with correct constraints:**

```bash
dotnet new agentcore-agent -n SupportBilling -o Agents/Agents.Billing

# Scaffolds:
# Agents/Agents.Billing/
#   SupportBillingAgent.cs       <- correct constructor + abstract members stubbed
#   BillingState.cs              <- empty TState record
#   Prompts/
#     AssessRefundIntent.mustache <- starter prompt template
#   Agents.Billing.csproj        <- references AgentCore only  -  constraint enforced
```

**Worker item template:**

```bash
dotnet new agentcore-worker -n CommitRefundToSap -o Agents/Agents.Billing

# Scaffolds:
# CommitRefundToSapWorker.cs     <- extends correct EnterpriseToolCallBase<TReq,TResp>
```

**Host item template:**

```bash
dotnet new agentcore-host -n Finance -o Hosts/Hosts.Finance

# Scaffolds:
# Hosts/Hosts.Finance/
#   Program.cs         <- AddAgentCore() + AddAgentCoreDefaults() pre-wired
#   appsettings.json   <- AgentCore:* configuration sections stubbed
#   Hosts.Finance.csproj  <- references AgentCore.Hosting only
```

The generated `SupportBillingAgent.cs` matches the spec exactly:

```csharp
// Generated by: dotnet new agentcore-agent -n SupportBilling
[Authorize]
public class SupportBillingAgent : AgentBase<BillingState>
{
    private readonly ICognitiveProvider _cognitive;
    private readonly IPromptProvider _prompts;

    public SupportBillingAgent(
        ICognitiveProvider cognitive,
        IPromptProvider prompts)
    {
        _cognitive = cognitive;
        _prompts = prompts;
    }

    public override string AgentId => "support.billing.v1";
    public override string TaskQueue => "billing";

    protected override void ConfigureTools(IAgentToolBuilder builder)
        => builder.AddLocalAttributes();

    protected override void ConfigureDeliberations(IAgentDeliberationBuilder builder)
        => builder.AddLocalAttributes();

    // TODO: Add [Deliberate] methods here
    // TODO: Add [InternalToolCall] / [ExternalToolCall] / [EnterpriseToolCall] methods here
}
```

### 22.2 Console REPL

```csharp
// Hosts.Dev/Program.cs
var host = Host.CreateDefaultBuilder(args)
    .ConfigureServices((context, services) =>
    {
        services.AddAgentCore();
        services.AddAgent<SupportBillingAgent>();
        services.AddAgent<OrderProcessingAgent>();

        services.AddAuthentication().AddJwtBearer(...);
        services.AddAuthorization(options =>
        {
            options.AddPolicy(AgentCoreConstants.MetaAgentRootPolicy,
                p => p.RequireAuthenticatedUser());
            options.AddPolicy("BillingManager",
                p => p.RequireRole("BillingManager"));
        });
    })
    .Build();

var console = host.Services.GetRequiredService<IAgentConsoleRunner>();
await console.RunAsync();
```

```
AgentCore Console [InMemory | Auth: JWT]

> send "Process a refund of $120 for INV-4421"
[MetaAgent]          Root gate -> GRANTED
[MetaAgent]          Routing via LLM...
[MetaAgent]          -> SupportBillingAgent (High confidence)
[SupportBillingAgent] Deliberating: AssessRefundIntent
[SupportBillingAgent] Confidence: 0.91 >= 0.85 -> Resolved
[SupportBillingAgent] Tool: CommitRefundToSapWorker -> Success
Result: Refund of $120.00 processed for INV-4421.

> state wf_a1b2c3
{ "invoiceId": "INV-4421", "refundAmount": 120.00, "status": "Completed" }

> workflows
wf_a1b2c3  SupportBillingAgent  Completed  2.3s

> signal wf_x1y2z3 RefundApproval
Signal sent.

> agents
support.billing.v1  SupportBillingAgent  [billing]  Healthy
  Capabilities: Assess refund request, Formats currency, Commits refund to SAP
order.processing.v1  OrderProcessingAgent  [orders]  Healthy

> health
support.billing.v1  Healthy  Durability: OK  Cognitive: OK  Last: 00:00:12 ago
order.processing.v1  Healthy  Durability: OK  Cognitive: OK  Last: 00:00:08 ago

> help
  send "<intent>"          dispatch intent through Meta Agent
  state <workflowId>       inspect workflow state
  workflows                list all workflow instances
  signal <id> <name>       send HITL signal to suspended workflow
  agents                   list registered agents and capabilities
  health                   show health report for all agents
  replay <workflowId>      replay workflow from history (debug)
  exit
```

### 22.3 Testing

```csharp
public class SupportBillingAgentTests
{
    private readonly IAgentTestHarness _harness;

    public SupportBillingAgentTests()
    {
        _harness = AgentTestHarness.Create(services =>
        {
            services.AddAgentCore();
            services.AddAgent<SupportBillingAgent>();

            services.AddTestDouble<CommitRefundToSapWorker>(
                req => new RefundResult { Success = true });
        });
    }

    [Fact]
    public async Task BillingManager_Can_Process_Standard_Refund()
    {
        var result = await _harness
            .WithIdentity(i => i
                .UserId("test-001")
                .Roles("BillingManager")
                .Claims(("tenantId", "acme"), ("agentcore_access", "true")))
            .SendAsync("Process refund of $120 for INV-4421");

        result.ShouldBeCompleted();
        result.State<BillingState>().Status.ShouldBe("Completed");
        result.ToolCalls.ShouldContain("CommitRefundToSapWorker");
    }

    [Fact]
    public async Task BillingAgent_Cannot_Process_Large_Refund()
    {
        var result = await _harness
            .WithIdentity(i => i
                .UserId("test-002")
                .Roles("BillingAgent")) // Missing SeniorBillingManager
            .SendAsync("Process large refund of $50,000 for INV-9999");

        result.ShouldBeForbidden();
        result.ForbiddenReason.ShouldContain("SeniorBillingManager");
    }

    [Fact]
    public async Task Should_Suspend_For_HumanInTheLoop_On_Large_Refund()
    {
        var result = await _harness
            .WithIdentity(i => i.Roles("BillingManager", "SeniorBillingManager"))
            .SendAsync("Process refund of $50,000 for INV-9999");

        result.ShouldBeSuspended();
        result.PendingSignal.ShouldBe("RefundApproval");

        await _harness.SignalAsync(result.WorkflowId, "RefundApproval",
            new ApprovalPayload { Approved = true, ApprovedBy = "manager@acme.com" });

        var final = await _harness.WaitForCompletionAsync(result.WorkflowId);
        final.ShouldBeCompleted();
    }

    [Fact]
    public async Task Missing_Identity_Throws_At_Setup()
    {
        var act = () => _harness.SendAsync("Process refund");
        await act.ShouldThrowAsync<AgentCoreConfigurationException>();
    }
}
```

---

## 23. Error Taxonomy

Framework-defined exceptions  -  behavior is fixed, not developer-configurable.

```csharp
namespace AgentCore.Exceptions;

// [Deliberate]  -  ICognitiveProvider call failed
// Behavior: retry with backoff -> after limit: AgentRoutingException
public class AgentDeliberationException : AgentCoreException
{
    public string DeliberationName { get; }
    public AgentDeliberationException(
        string name, string reason, Exception? inner = null)
        : base($"Deliberation '{name}' failed: {reason}", inner)
        => DeliberationName = name;
}

// Meta Agent could not route  -  no agent matched or all failed RBAC
// Behavior: surface immediately, publish CapabilityGapEvent, no retry
public class AgentRoutingException : AgentCoreException
{
    public AgentIntent Intent { get; }
    public AgentRoutingException(AgentIntent intent, string reason)
        : base($"Routing failed: {reason}") => Intent = intent;
}

// [Authorize] evaluation failed at any layer
// Behavior: halt immediately, emit OTel audit event, no retry, never swallowed
public class AgentAuthorizationException : AgentCoreException
{
    public string PolicyName { get; }
    public string AgentOrToolName { get; }
    public AgentAuthorizationException(string name, string policy)
        : base($"Authorization failed on '{name}' for policy '{policy}'")
    {
        AgentOrToolName = name;
        PolicyName = policy;
    }
}

// A2A hop limit exceeded  -  routing loop suspected
// Behavior: halt entire chain, surface to originating caller, no retry
public class AgentHopLimitException : AgentCoreException
{
    public int HopCount { get; }
    public AgentHopLimitException(int hopCount)
        : base($"Agent hop limit of {hopCount} exceeded. Possible routing loop.")
        => HopCount = hopCount;
}

// Tool execution failed
// Behavior: retry via ResiliencePipeline -> after limit: AgentStateException
public class AgentToolException : AgentCoreException
{
    public string ToolName { get; }
    public string ToolTier { get; }
    public AgentToolException(
        string name, string tier, string reason, Exception? inner = null)
        : base($"Tool '{name}' ({tier}) failed: {reason}", inner)
    {
        ToolName = name;
        ToolTier = tier;
    }
}

// Workflow state unrecoverable  -  retries exhausted or state corrupted
// Behavior: halt workflow, emit alert, require human signal to resume
public class AgentStateException : AgentCoreException
{
    public string WorkflowId { get; }
    public AgentStateException(string workflowId, string reason)
        : base($"Workflow '{workflowId}' unrecoverable: {reason}")
        => WorkflowId = workflowId;
}
```

### Behavior Matrix

| Exception | Retry | Surface to Caller | Audit Event | Resume |
|---|---|---|---|---|
| `AgentDeliberationException` | Yes  -  backoff | After limit | No | Automatic |
| `AgentRoutingException` | No | Immediately | No | N/A |
| `AgentAuthorizationException` | No | Immediately | Yes  -  always | N/A |
| `AgentHopLimitException` | No | Immediately | Yes | N/A |
| `AgentToolException` | Yes  -  Resilience | After limit | No | Automatic |
| `AgentStateException` | No | Immediately | Yes  -  alert | Human signal |

---

## 24. Observability Contract

### 24.1 Design Principle

AgentCore uses `System.Diagnostics.ActivitySource`  -  pure .NET.
The framework emits traces, metrics, and logs via .NET platform
abstractions only. Telemetry backends are plugged in via
`AgentCore.Telemetry.[Implementation]` packages  -  never referenced
in core.

```
Framework emits ->  ActivitySource (traces)
                   ILogger (structured logs)
                   System.Diagnostics.Metrics (meters)

Backend packages ->  AgentCore.Telemetry.Prometheus
                    AgentCore.Telemetry.OpenTelemetry
                    AgentCore.Telemetry.AzureMonitor
                    AgentCore.Telemetry.Datadog
```

### 24.2 IAgentTelemetry  -  Framework Abstraction

```csharp
namespace AgentCore.Telemetry;

// Framework emits telemetry through this abstraction
// Implementation packages provide the backend
public interface IAgentTelemetry
{
    // Traces  -  wraps System.Diagnostics.ActivitySource
    IDisposable StartActivity(string name, ActivityKind kind = ActivityKind.Internal);

    // Metrics  -  wraps System.Diagnostics.Metrics
    void RecordMetric(string name, double value, KeyValuePair<string, object?>[]? tags = null);
    void IncrementCounter(string name, KeyValuePair<string, object?>[]? tags = null);

    // Structured log  -  wraps ILogger
    void LogEvent(string eventName, LogLevel level, string message,
        params object?[] args);
}
```

Default implementation  -  `System.Diagnostics.ActivitySource` +
`System.Diagnostics.Metrics` + `ILogger`. Zero external dependency.
Backend packages add exporters without touching framework code.

### 24.3 Wiring in Host  -  Convention Over Configuration

```csharp
// Hosts project  -  developer wires backend of choice
// AgentCore never references any of these packages

// Option 1  -  OpenTelemetry (most common)
builder.Services.AddAgentCore();
builder.Services.AddAgentCoreTelemetry<OpenTelemetryAgentTelemetry>();
// AgentCore.Telemetry.OpenTelemetry package

// Option 2  -  Prometheus
builder.Services.AddAgentCoreTelemetry<PrometheusAgentTelemetry>();
// AgentCore.Telemetry.Prometheus package

// Option 3  -  Azure Monitor
builder.Services.AddAgentCoreTelemetry<AzureMonitorAgentTelemetry>();
// AgentCore.Telemetry.AzureMonitor package

// InMemory default  -  zero config, dev/test (auto-registered by AddAgentCore)
// AgentCore.Telemetry.InMemory  -  logs to ILogger only
```

Same `AddAgentCoreTelemetry<T>()` shape across all backends.

### 24.4 Canonical Trace Span Names

```
agentcore.meta.auth.granted
agentcore.meta.auth.denied
agentcore.meta.routing
agentcore.meta.routing.fallback      keyword router activated
agentcore.meta.gap_detected
agentcore.agent.dispatch
agentcore.agent.deliberation
agentcore.agent.health.degraded      cognitive provider unreachable
agentcore.filter.executing           pipeline filter fired
agentcore.tool.execute
agentcore.tool.retry
agentcore.workflow.start
agentcore.workflow.suspend
agentcore.workflow.resume
agentcore.workflow.complete
agentcore.workflow.fault
agentcore.state.local.read               IAgentStateProvider local scope read
agentcore.state.local.write              IAgentStateProvider local scope write
agentcore.state.session.read             IAgentStateProvider session scope read
agentcore.state.session.write            IAgentStateProvider session scope write
agentcore.state.session.teardown         session state torn down on workflow end
agentcore.state.global.read              IAgentStateProvider global scope read
agentcore.state.global.write             IAgentStateProvider global scope write
agentcore.a2a.call                   A2A intent dispatched
agentcore.a2a.suspended              caller durably suspended (SendAsync)
agentcore.a2a.resumed                caller resumed after signal
agentcore.a2a.published              event-driven dispatch (PublishAsync)
agentcore.a2a.result.delivered       callee result written to event bus + session
agentcore.deliberation.hitl.approved     human approved LLM output
agentcore.deliberation.hitl.overridden   human provided own answer
agentcore.deliberation.hitl.rejected     human rejected  -  escalating
agentcore.deliberation.hitl.timedout     no human response within timeout
agentcore.deliberation.threshold.resolved  effective threshold resolved
agentcore.trace.event.written            decision trace event written
```

### 24.5 Canonical Span Attributes

```
agentcore.agent.id
agentcore.agent.version
agentcore.tool.name
agentcore.tool.tier              (Internal | External | Enterprise)
agentcore.deliberation.name
agentcore.deliberation.confidence
agentcore.deliberation.threshold.source  (Attribute | Config | State | FrameworkDefault)
agentcore.workflow.id
agentcore.workflow.correlation_id
agentcore.auth.policy
agentcore.auth.principal_id
agentcore.hop.count
agentcore.routing.confidence     (High | Medium | Low)
agentcore.routing.strategy       (LLM | Keyword)
agentcore.filter.name
agentcore.filter.order
agentcore.health.status          (Healthy | Degraded | Unhealthy)
agentcore.hitl.provider
agentcore.hitl.result_type       (Approved | Overridden | Rejected | TimedOut)
agentcore.trace.event_type       (IntentReceived | RoutingDecision | ... )

### 24.6 Canonical Metrics

```
agentcore.workflow.started.count          Counter  -  workflows started
agentcore.workflow.completed.count        Counter  -  workflows completed
agentcore.workflow.faulted.count          Counter  -  workflows faulted
agentcore.workflow.duration.ms            Histogram  -  end-to-end duration
agentcore.tool.execution.count            Counter  -  tool invocations by tier
agentcore.tool.execution.duration.ms      Histogram  -  tool execution time
agentcore.deliberation.confidence.value   Histogram  -  confidence score distribution
agentcore.routing.strategy.count          Counter  -  LLM vs Keyword routing
agentcore.meta.gap.count                  Counter  -  unhandled intents
agentcore.agent.health.status             Gauge  -  0=Unhealthy 1=Degraded 2=Healthy
agentcore.state.read.duration.ms          Histogram  -  state read latency by scope
agentcore.state.write.duration.ms         Histogram  -  state write latency by scope
agentcore.state.session.teardown.count    Counter  -  session teardowns on workflow end
agentcore.hitl.request.count             Counter  -  HITL requests raised
agentcore.hitl.response.duration.ms      Histogram  -  human response time
agentcore.hitl.result.count              Counter  -  HITL outcomes by type
agentcore.trace.event.count              Counter  -  decision trace events written
```

All telemetry emitted automatically. Developer agent code adds zero
instrumentation. Backend packages export to their respective systems
via standard .NET `ActivitySource` and `Meter` APIs.

---

## 25. NuGet Package Structure & Hosting

### 25.1 Naming Convention

```
AgentCore.[AspectName].[Implementation]
```

Every package name declares exactly what aspect it implements and with
what technology. No ambiguity.

### 25.2 Full Package Taxonomy

```
AgentCore                              Core abstractions  -  no implementation
                                         ILogger, IDistributedCache
                                         IAuthorizationService, IHttpClientFactory
                                         IDurabilityEngine, IAgentEventBus
                                         IAgentStreamChannel, ICognitiveProvider
                                         IAgentStateProvider, IAgentHealthSource
                                         IContextProvider, IPromptProvider
                                         IAgentCaller, IAgentRoutingStrategy
                                         IHumanInTheLoopProvider
                                         IDecisionTraceWriter, IDecisionTraceReader
                                         IKeywordRouter (internal)
                                         Microsoft.Extensions.AI (MEAI)
                                         Microsoft.Extensions.Resilience
                                         System.Diagnostics.ActivitySource
                                         System.Diagnostics.Metrics

-- Hosting ------------------------------------------------------------------
AgentCore.Hosting                      AddAgentCore() + AddAgentCoreDefaults()
                                         All aspect extension methods
                                         Single package for all host wiring
                                         References all default implementations

-- Routing ------------------------------------------------------------------
AgentCore.Routing.Centralized          IAgentRoutingStrategy  -  Meta Agent LLM (default)
                                         IMetaAgentDispatcher is internal here
                                         Keyword fallback + circuit breaker included
AgentCore.Routing.Decentralized        IAgentRoutingStrategy  -  event bus capability lookup
AgentCore.Routing.Direct               IAgentRoutingStrategy  -  explicit target declaration

-- Durability ---------------------------------------------------------------
AgentCore.Durability.InMemory          IDurabilityEngine  -  in-memory
AgentCore.Durability.Sqlite            IDurabilityEngine  -  SQLite
AgentCore.Durability.Temporal          IDurabilityEngine  -  Temporal
AgentCore.Durability.Dapr             IDurabilityEngine  -  Dapr

-- State --------------------------------------------------------------------
AgentCore.State.InMemory      IAgentStateProvider  -  all three scopes
                               Local    -  in-memory (cleared on process restart)
                               Session  -  in-memory (torn down on workflow end)
                               Global   -  in-memory (process lifetime)

AgentCore.State.Sqlite        IAgentStateProvider  -  all three scopes
                               Local    -  SQLite (survives restart)
                               Session  -  SQLite (torn down on workflow end)
                               Global   -  SQLite (persists indefinitely)

AgentCore.State.Redis         IAgentStateProvider  -  all three scopes
                               Local    -  Redis (survives restart)
                               Session  -  Redis (torn down on workflow end)
                               Global   -  Redis (persists indefinitely)

AgentCore.State.Postgres      IAgentStateProvider  -  all three scopes
                               Local    -  PostgreSQL (survives restart)
                               Session  -  PostgreSQL (torn down on workflow end)
                               Global   -  PostgreSQL (persists indefinitely)

AgentCore.State.SqlServer     IAgentStateProvider  -  all three scopes (SQL Server)

-- Streaming ----------------------------------------------------------------
AgentCore.Streaming.InMemory           IAgentStreamChannel  -  in-memory
AgentCore.Streaming.Redis              IAgentStreamChannel  -  Redis Pub/Sub
AgentCore.Streaming.SignalR            IAgentStreamChannel -> SignalR bridge

-- Eventing -----------------------------------------------------------------
AgentCore.Eventing.InMemory            IAgentEventBus  -  in-memory
AgentCore.Eventing.Kafka               IAgentEventBus  -  Kafka
AgentCore.Eventing.AzureEventHub       IAgentEventBus  -  Azure Event Hub
AgentCore.Eventing.Dapr               IAgentEventBus  -  Dapr pub/sub

-- Cognitive ----------------------------------------------------------------
AgentCore.Cognitive.LiteLLM            ICognitiveProvider  -  LiteLLM proxy
AgentCore.Cognitive.InMemory           ICognitiveProvider  -  in-memory (testing)

-- Context ------------------------------------------------------------------
AgentCore.Context.Compaction           IContextProvider  -  LLM summarisation
AgentCore.Context.SlidingWindow        IContextProvider  -  last N turns verbatim
AgentCore.Context.Rag                  IContextProvider  -  vector retrieval

-- Prompts ------------------------------------------------------------------
AgentCore.Prompts.Mustache             IPromptProvider  -  filesystem + Mustache
AgentCore.Prompts.Database             IPromptProvider  -  database store + Mustache
AgentCore.Prompts.BlobStorage          IPromptProvider  -  blob storage + Mustache
AgentCore.Prompts.InMemory             IPromptProvider  -  in-memory (testing)

-- Telemetry -----------------------------------------------------------------
AgentCore.Telemetry.InMemory           IAgentTelemetry  -  ILogger only
AgentCore.Telemetry.OpenTelemetry      IAgentTelemetry  -  OpenTelemetry SDK
AgentCore.Telemetry.Prometheus         IAgentTelemetry  -  Prometheus metrics
AgentCore.Telemetry.AzureMonitor       IAgentTelemetry  -  Azure Monitor
AgentCore.Telemetry.Datadog            IAgentTelemetry  -  Datadog

-- HumanInTheLoop ------------------------------------------------------------------
AgentCore.HumanInTheLoop.Console     IHumanInTheLoopProvider  -  console stdin/stdout (default)
                             Ships inside AgentCore.Console  -  no extra install
AgentCore.HumanInTheLoop.Durable     IHumanInTheLoopProvider  -  IDurabilityEngine suspend + signal
AgentCore.HumanInTheLoop.Email       IHumanInTheLoopProvider  -  email notification + response link
AgentCore.HumanInTheLoop.Slack       IHumanInTheLoopProvider  -  Slack message + approval button
AgentCore.HumanInTheLoop.Teams       IHumanInTheLoopProvider  -  Teams adaptive card approval

-- Tracing ------------------------------------------------------------------
AgentCore.Tracing.InMemory  IDecisionTraceWriter + IDecisionTraceReader (default)
                              ConcurrentDictionary  -  process lifetime
AgentCore.Tracing.Postgres  IDecisionTraceWriter + IDecisionTraceReader
AgentCore.Tracing.SqlServer IDecisionTraceWriter + IDecisionTraceReader
AgentCore.Tracing.MongoDb   IDecisionTraceWriter + IDecisionTraceReader
AgentCore.Tracing.AzureTable IDecisionTraceWriter + IDecisionTraceReader

-- Gateway ------------------------------------------------------------------
AgentCore.Gateway.Rest                 REST gateway  -  MapAgentGateway
AgentCore.Gateway.WebSocket            WebSocket gateway  -  MapAgentStream
AgentCore.Gateway.Management           HTTP management  -  MapAgentManagement
                                         Install only when HTTP surface needed

-- Developer Tooling --------------------------------------------------------
AgentCore.Templates                    dotnet new template pack
                                         agentcore-solution  -  full solution scaffold
                                         agentcore-agent     -  agent class library
                                         agentcore-worker    -  worker class
                                         agentcore-host      -  thin host project
                                         install: dotnet new install AgentCore.Templates
AgentCore.Testing                      AgentTestHarness, test doubles
                                         ShouldBeCompleted, ShouldBeForbidden
                                         ShouldBeSuspended, ShouldBeGap
                                         WithIdentity (mandatory)
                                         AddTestPrompts (seeded templates)
AgentCore.Console                      IAgentConsoleRunner REPL
```

### 25.3 Day-One Installation

```bash
dotnet add package AgentCore
dotnet add package AgentCore.Hosting
```

Two packages. `AgentCore.Hosting` references all default implementations.
`AddAgentCoreDefaults()` wires everything in one call. Zero external
infrastructure required.

### 25.4 AddAgentCoreDefaults  -  The Wiring Method

```csharp
namespace AgentCore.Hosting;

public static class AgentCoreHostingExtensions
{
    // Registers abstractions only  -  no implementations wired
    public static IServiceCollection AddAgentCore(
        this IServiceCollection services) { ... }

    // Wires all sensible in-memory defaults  -  one call
    // No environment check  -  developer decides when to call this
    // Override individual aspects after this call as needed
    // Standard .NET DI last-registration-wins applies
    public static IServiceCollection AddAgentCoreDefaults(
        this IServiceCollection services)
    {
        services
            .AddAgentCoreDurability<InMemoryDurabilityEngine>()
            .AddAgentCoreState<InMemoryAgentStateProvider>()
            .AddAgentCoreStreaming<InMemoryAgentStreamChannel>()
            .AddAgentCoreEventing<InMemoryAgentEventBus>()
            .AddAgentCoreCognitive<InMemoryCognitiveProvider>()
            .AddAgentCoreContext<CompactionContextProvider>()
            .AddAgentCorePrompts<MustacheFileSystemPromptProvider>()
            .AddAgentCoreTelemetry<InMemoryAgentTelemetry>()
            .AddAgentCoreHumanInTheLoop<ConsoleHumanInTheLoopProvider>()
            .AddAgentCoreTracing<InMemoryDecisionTraceWriter>()
            .AddAgentCoreRouting<CentralizedMetaAgentRoutingStrategy>();

        return services;
    }

    // Individual aspect methods  -  consistent shape across all aspects
    // IConfigurationSection overload for production configuration
    public static IServiceCollection AddAgentCoreDurability<TEngine>(
        this IServiceCollection services,
        IConfigurationSection? config = null)
        where TEngine : class, IDurabilityEngine { ... }

    public static IServiceCollection AddAgentCoreState<TProvider>(
        this IServiceCollection services,
        IConfigurationSection? config = null)
        where TProvider : class, IAgentStateProvider { ... }

    public static IServiceCollection AddAgentCoreStreaming<TChannel>(
        this IServiceCollection services,
        IConfigurationSection? config = null)
        where TChannel : class, IAgentStreamChannel { ... }

    public static IServiceCollection AddAgentCoreEventing<TBus>(
        this IServiceCollection services,
        IConfigurationSection? config = null)
        where TBus : class, IAgentEventBus { ... }

    public static IServiceCollection AddAgentCoreCognitive<TProvider>(
        this IServiceCollection services,
        IConfigurationSection? config = null)
        where TProvider : class, ICognitiveProvider { ... }

    public static IServiceCollection AddAgentCoreContext<TProvider>(
        this IServiceCollection services,
        IConfigurationSection? config = null)
        where TProvider : class, IContextProvider { ... }

    public static IServiceCollection AddAgentCorePrompts<TProvider>(
        this IServiceCollection services,
        IConfigurationSection? config = null)
        where TProvider : class, IPromptProvider { ... }

    public static IServiceCollection AddAgentCoreTelemetry<TProvider>(
        this IServiceCollection services,
        IConfigurationSection? config = null)
        where TProvider : class, IAgentTelemetry { ... }

    public static IServiceCollection AddAgentCoreHumanInTheLoop<TProvider>(
        this IServiceCollection services,
        IConfigurationSection? config = null)
        where TProvider : class, IHumanInTheLoopProvider { ... }

    public static IServiceCollection AddAgentCoreTracing<TWriter>(
        this IServiceCollection services,
        IConfigurationSection? config = null)
        where TWriter : class, IDecisionTraceWriter { ... }

    public static IServiceCollection AddAgentCoreRouting<TStrategy>(
        this IServiceCollection services,
        IConfigurationSection? config = null)
        where TStrategy : class, IAgentRoutingStrategy { ... }
}
```

### 25.5 Program.cs  -  Complete Examples

```csharp
// Hosts.Dev/Program.cs  -  all defaults, zero config, zero infrastructure
var builder = Host.CreateDefaultBuilder(args)
    .ConfigureServices((context, services) =>
    {
        services.AddAgentCore();
        services.AddAgentCoreDefaults();

        services.AddAgent<SupportBillingAgent>();
        services.AddAgent<OrderProcessingAgent>();

        services.AddAuthentication().AddJwtBearer(...);
        services.AddAuthorization(options => { ... });
    });

await builder.Build().RunAsync();

// Hosts.Finance/Program.cs  -  defaults then override what differs
var builder = Host.CreateDefaultBuilder(args)
    .ConfigureServices((context, services) =>
    {
        services.AddAgentCore();
        services.AddAgentCoreDefaults();

        // Override only what differs  -  last registration wins, pure .NET DI
        services.AddAgentCoreDurability<DistributedDurabilityEngine>(
            context.Configuration.GetSection("AgentCore:Durability"));

        services.AddAgentCoreState<PostgresAgentStateProvider>(
            context.Configuration.GetSection("AgentCore:State"));

        services.AddAgentCorePrompts<DatabasePromptProvider>(
            context.Configuration.GetSection("AgentCore:Prompts"));

        services.AddAgentCoreTelemetry<OpenTelemetryAgentTelemetry>(
            context.Configuration.GetSection("AgentCore:Telemetry"));

        services.AddAgent<SupportBillingAgent>();
        services.AddAgent<PayrollAgent>();

        services.AddAuthentication().AddJwtBearer(...);
        services.AddAuthorization(options => { ... });
    });

await builder.Build().RunAsync();
```

### 25.6 Agents/ Project References  -  Enforced Constraint

```
Agents.Billing  ->  AgentCore only                      [yes]
Agents.Billing  ->  AgentCore.Hosting                   [no] host concern
Agents.Billing  ->  AgentCore.Durability.Temporal        [no] host concern
Agents.Billing  ->  ISapBillingService (domain)          [no] goes in worker
```

`AgentCore.Hosting` is referenced only by `Hosts/` projects. `Agents/`
class libraries reference `AgentCore` only. Agent definitions are
portable  -  same class library drops into any host without modification.

---

## 26. Context Provider (Context Window Management)

### 26.1 The Problem

LLM context windows are finite. Long-running agentic workflows accumulate:

```
System prompt + conversation history + tool results
+ deliberation outputs + current intent = exceeds context window
```

This is not an edge case  -  any production agent running multi-step
workflows will hit this. The framework handles it transparently.
Developer never thinks about it.

### 26.2 IContextProvider  -  Storage-Agnostic Abstraction

```csharp
namespace AgentCore.Context;

public interface IContextProvider
{
    // Prepares a context-window-safe CognitiveRequest
    // Applies strategy when token budget is exceeded
    // Transparent to agent  -  called internally by ContextAwareCognitiveProvider
    Task<CognitiveRequest> PrepareAsync(
        CognitiveRequest request,
        ContextProviderOptions options,
        CancellationToken ct);

    // Current utilisation  -  consumed by observability
    ContextUtilisation GetUtilisation();
}

public record ContextProviderOptions
{
    // Read automatically from ICognitiveProvider.GetMaxTokensAsync
    // Developer never sets this manually
    public int MaxTokens { get; init; }
    public int ResponseReserve { get; init; } = 1000;
}

public record ContextUtilisation
{
    public int TotalTokens { get; init; }
    public int UsedTokens { get; init; }
    public int AvailableTokens { get; init; }
    public float UtilisationRatio { get; init; }
    public string StrategyApplied { get; init; } = string.Empty;
}
```

### 26.3 Placement  -  Decorator on ICognitiveProvider

`IContextProvider` sits transparently inside `ICognitiveProvider` as
a decorator. Agent code never references it directly:

```
Agent calls _cognitive.ProcessAsync(request, ct)
        |
        v
ContextAwareCognitiveProvider  <- framework decorator  -  auto-registered
        |
        v
IContextProvider.PrepareAsync  <- strategy applied if over budget
        |
        +-- Within budget -> request passes through unchanged
        +-- Over budget   -> strategy applied -> safe request
                |
                v
        Inner ICognitiveProvider -> LLM call
```

```csharp
// Framework-internal  -  developer never references this class
internal class ContextAwareCognitiveProvider : ICognitiveProvider
{
    private readonly ICognitiveProvider _inner;
    private readonly IContextProvider _contextProvider;

    public async Task<CognitiveResult> ProcessAsync(
        CognitiveRequest request, CancellationToken ct)
    {
        var options = new ContextProviderOptions
        {
            // Read from model  -  developer never sets token budgets manually
            MaxTokens = await _inner.GetMaxTokensAsync(ct),
            ResponseReserve = 1000
        };

        var prepared = await _contextProvider.PrepareAsync(request, options, ct);
        return await _inner.ProcessAsync(prepared, ct);
    }

    public Task<bool> PingAsync(CancellationToken ct) => _inner.PingAsync(ct);
    public Task<int> GetMaxTokensAsync(CancellationToken ct)
        => _inner.GetMaxTokensAsync(ct);
    public IAsyncEnumerable<string> ProcessStreamAsync(
        CognitiveRequest request, CancellationToken ct)
        => _inner.ProcessStreamAsync(request, ct);
}
```

### 26.4 Token Estimation  -  Pure .NET, No External Tokenizer

```csharp
// Internal  -  conservative approximation, no external dependency
// Errs toward overestimation  -  safer for budget decisions
// Implementation packages can provide exact tokenizers via ITokenEstimator
internal static class TokenEstimator
{
    private const float CharsPerToken = 3.5f; // conservative English approximation

    public static int Estimate(CognitiveRequest request)
    {
        var totalChars =
            request.SystemPrompt.Length +
            request.Content
                .OfType<TextContent>()
                .Sum(t => t.Text.Length);

        return (int)Math.Ceiling(totalChars / CharsPerToken);
    }
}
```

### 26.5 CompactionContextProvider  -  Sensible Default

```csharp
// AgentCore.Context.Compaction  -  default, zero infrastructure
// Uses ICognitiveProvider to summarise history  -  no new dependency
internal class CompactionContextProvider : IContextProvider
{
    private readonly ICognitiveProvider _cognitive;
    private ContextUtilisation _utilisation = new();

    public async Task<CognitiveRequest> PrepareAsync(
        CognitiveRequest request,
        ContextProviderOptions options,
        CancellationToken ct)
    {
        var estimated = TokenEstimator.Estimate(request);
        var budget = options.MaxTokens - options.ResponseReserve;

        // Within budget  -  pass through unchanged
        if (estimated <= budget)
        {
            _utilisation = new ContextUtilisation
            {
                TotalTokens = options.MaxTokens,
                UsedTokens = estimated,
                AvailableTokens = budget - estimated,
                UtilisationRatio = (float)estimated / options.MaxTokens,
                StrategyApplied = "None"
            };
            return request;
        }

        // Over budget  -  summarise history via LLM
        var summaryRequest = CognitiveRequest
            .For("Summarise this conversation history into a concise factual " +
                 "summary. Preserve all decisions, tool results, and key facts. " +
                 "Discard pleasantries and repetition.")
            .WithText(BuildHistoryText(request))
            .Build();

        var summary = await _cognitive.ProcessAsync(summaryRequest, ct);

        var compacted = request with
        {
            Content =
            [
                new TextContent($"[Conversation Summary]\n{summary.Output}"),
                // Keep most recent content verbatim
                ..request.Content.TakeLast(3)
            ]
        };

        var compactedTokens = TokenEstimator.Estimate(compacted);
        _utilisation = new ContextUtilisation
        {
            TotalTokens = options.MaxTokens,
            UsedTokens = compactedTokens,
            AvailableTokens = budget - compactedTokens,
            UtilisationRatio = (float)compactedTokens / options.MaxTokens,
            StrategyApplied = "Compaction"
        };

        return compacted;
    }

    public ContextUtilisation GetUtilisation() => _utilisation;
}
```

### 26.6 Future Strategy Extension Path

Same `IContextProvider` interface  -  swapped via `AddAgentCoreContext<T>()`:

```csharp
// AgentCore.Context.SlidingWindow  -  last N turns verbatim, no LLM call
// AgentCore.Context.Rag  -  vector retrieval of relevant history chunks
// AgentCore.Context.Hierarchical  -  recent verbatim + older compacted

// Registration  -  same pattern as all other aspects
services.AddAgentCoreContext<RagContextProvider>(
    context.Configuration.GetSection("AgentCore:Context"));
```

Agent code unchanged. Prompt templates unchanged. Only `Program.cs` differs.

---

## 27. Prompt Provider

### 27.1 Design Principle

Prompts are never hardcoded in agent method bodies. `IPromptProvider`
decouples prompt content from agent logic  -  templates are resolved by
name from any storage backend. Format, storage location, and rendering
engine are entirely implementation concerns.

### 27.2 IPromptProvider  -  Storage-Agnostic Abstraction

```csharp
namespace AgentCore.Prompts;

// Two methods only  -  storage and format agnostic
// Filesystem, database, blob  -  all valid implementations
// Mustache, Liquid, plain text  -  all valid renderers
public interface IPromptProvider
{
    // Resolve and render a named template with optional variables
    Task<string> GetAsync(
        string templateName,
        object? variables = null,
        CancellationToken ct = default);

    // Existence check  -  used by startup validation
    // Never throws  -  returns false if not found
    Task<bool> ExistsAsync(
        string templateName,
        CancellationToken ct = default);
}
```

### 27.3 IPromptStore + IPromptRenderer  -  Internal Composition

Storage and rendering are separated internally  -  a database store can
use any renderer. Developer never references either interface directly:

```csharp
// Storage  -  how templates are retrieved (internal)
internal interface IPromptStore
{
    Task<PromptTemplate?> GetTemplateAsync(string name, CancellationToken ct);
    Task<bool> ExistsAsync(string name, CancellationToken ct);
}

// Rendering  -  how variables are merged (internal)
internal interface IPromptRenderer
{
    string Render(string templateContent, object? variables);
}

// Storage-agnostic template record
public record PromptTemplate
{
    public string Name { get; init; } = string.Empty;
    public string Content { get; init; } = string.Empty;
    public string? Description { get; init; }
    public DateTimeOffset? LastModified { get; init; }
}

// Base  -  composes store + renderer  -  implementation packages extend this
internal abstract class PromptProviderBase : IPromptProvider
{
    private readonly IPromptStore _store;
    private readonly IPromptRenderer _renderer;

    protected PromptProviderBase(IPromptStore store, IPromptRenderer renderer)
    {
        _store = store;
        _renderer = renderer;
    }

    public async Task<string> GetAsync(
        string templateName,
        object? variables = null,
        CancellationToken ct = default)
    {
        var template = await _store.GetTemplateAsync(templateName, ct)
            ?? throw new AgentPromptNotFoundException(templateName);

        return variables is null
            ? template.Content
            : _renderer.Render(template.Content, variables);
    }

    public Task<bool> ExistsAsync(string templateName, CancellationToken ct = default)
        => _store.ExistsAsync(templateName, ct);
}
```

### 27.4 MustacheFileSystemPromptProvider  -  Sensible Default

```csharp
// AgentCore.Prompts.Mustache
// Store  = FileSystemPromptStore
// Renderer = MustachePromptRenderer (Stubble behind abstraction)

// Template resolution order  -  convention over configuration
// 1. Prompts/{AgentId}/{templateName}.mustache   -  agent-specific
// 2. Prompts/Shared/{templateName}.mustache       -  shared across agents
// 3. Prompts/{templateName}.mustache              -  host root fallback
// First match wins
```

### 27.5 DatabasePromptProvider  -  Future Implementation

```csharp
// AgentCore.Prompts.Database
// Store  = DatabasePromptStore (reads from agent_prompts table)
// Renderer = MustachePromptRenderer (same renderer, different store)
// Schema: (name, content, description, last_modified)
// Connection string from IConfiguration  -  never hardcoded

// Registration  -  same pattern as all other aspects
services.AddAgentCorePrompts<DatabasePromptProvider>(
    context.Configuration.GetSection("AgentCore:Prompts"));
```

Same `IPromptProvider` contract. Same template names. Agent code
unchanged when switching from filesystem to database.

### 27.6 Usage in Agent

```csharp
[Deliberate("Assess refund request")]
public async Task<DeliberateResult> AssessRefundIntent(
    CognitiveRequest request, CancellationToken ct)
{
    // Template resolved from provider  -  never hardcoded
    var prompt = await _prompts.GetAsync("AssessRefundIntent", new
    {
        customerMessage = request.Content.OfType<TextContent>().First().Text
    }, ct);

    var cognitive = CognitiveRequest
        .For(prompt)
        .WithContent(request.Content)
        .Build();

    var result = await _cognitive.ProcessAsync(cognitive, ct);
    return DeliberateResult.Resolved(result.Output);
}
```

Template file (`Prompts/support.billing.v1/AssessRefundIntent.mustache`):

```mustache
{{! Classify refund intent and determine routing }}
You are a billing classification agent.

Analyse the following customer message and determine:
1. Whether this is a standard refund, dispute, or chargeback
2. The refund amount if mentioned
3. The invoice reference if mentioned

Customer message:
{{customerMessage}}

Respond in JSON only. No prose.
```

### 27.7 Startup Validation

At `Initialize()` time, the framework validates all `[Deliberate]`
methods have a corresponding template. Fails fast  -  clear error,
exact expected path, before any LLM call is attempted:

```csharp
// Inside AgentBase.Initialize()  -  after ConfigureDeliberations
internal async Task ValidatePromptsAsync(CancellationToken ct)
{
    foreach (var descriptor in DeliberationRegistry.Descriptors)
    {
        if (!await _prompts.ExistsAsync(descriptor.MethodName, ct))
            throw new AgentCoreConfigurationException(
                $"Prompt template '{descriptor.MethodName}.mustache' " +
                $"not found for deliberation on agent '{AgentId}'. " +
                $"Expected at: Prompts/{AgentId}/{descriptor.MethodName}.mustache");
    }
}
```

### 27.8 Testing  -  InMemory Prompt Provider

```csharp
// AgentTestHarness  -  seeded templates, no filesystem dependency
_harness = AgentTestHarness.Create(services =>
{
    services.AddAgentCore();
    services.AddAgentCoreDefaults();

    // Seed templates inline  -  no files needed in tests
    services.AddTestPrompts(prompts =>
    {
        prompts.Add("AssessRefundIntent",
            "Classify this refund: {{customerMessage}}");
        prompts.Add("FormatCurrency",
            "Format {{amount}} in locale {{locale}}");
    });
});
```

---

## 28. Decision Trace

### 28.1 Design Principle

The Decision Trace is a first-class framework concern  -  not left to
individual agent implementations or filtered through OTel spans. Every
deliberation, routing decision, tool call, HITL interaction, and LLM
outcome is captured automatically as a structured, queryable event graph.
Developer agent code writes zero tracing code.

### 28.2 IDecisionTraceWriter + IDecisionTraceReader

```csharp
namespace AgentCore.Tracing;

// Framework writes  -  developer never calls directly
public interface IDecisionTraceWriter
{
    Task WriteAsync(DecisionTraceEvent traceEvent, CancellationToken ct);
}

// Framework and management surface reads  -  console REPL, gateway, tests
public interface IDecisionTraceReader
{
    Task<DecisionTrace> GetAsync(string workflowId, CancellationToken ct);
    Task<IReadOnlyList<DecisionTrace>> GetByCorrelationAsync(
        string correlationId, CancellationToken ct);
}
```

### 28.3 Trace Root

```csharp
// One per workflow instance  -  links all events
public record DecisionTrace
{
    public string WorkflowId { get; init; } = string.Empty;
    public string CorrelationId { get; init; } = string.Empty;
    public string AgentId { get; init; } = string.Empty;
    public string IntentText { get; init; } = string.Empty;
    public DateTimeOffset StartedAt { get; init; }
    public DateTimeOffset? CompletedAt { get; init; }
    public DecisionTraceStatus Status { get; init; }
    public IReadOnlyList<DecisionTraceEvent> Events { get; init; } = [];
}

public enum DecisionTraceStatus { Running, Completed, Faulted, Suspended }
```

### 28.4 Event Hierarchy  -  Sealed, Composable

```csharp
// Base  -  shared fields only, links events into a graph via ParentEventId
public abstract record DecisionTraceEvent
{
    public string EventId { get; init; } = Guid.NewGuid().ToString();
    public string WorkflowId { get; init; } = string.Empty;
    public string CorrelationId { get; init; } = string.Empty;
    public DateTimeOffset OccurredAt { get; init; } = DateTimeOffset.UtcNow;
    public string? ParentEventId { get; init; }
}

// Intent received  -  always first event in trace
public sealed record IntentReceivedEvent(
    string IntentText,
    string PrincipalId,
    string? TenantId) : DecisionTraceEvent;

// Meta Agent routing decision
public sealed record RoutingDecisionEvent(
    string RoutingStrategy,      // LLM | Keyword
    string TargetAgentId,
    RouteConfidence Confidence,
    string ReasoningTrace) : DecisionTraceEvent;

// Deliberation started  -  full prompt captured
public sealed record DeliberationStartedEvent(
    string DeliberationName,
    string PromptTemplateName,
    string RenderedPrompt,
    float EffectiveThreshold,
    string ThresholdSource)      // Attribute | Config | State | FrameworkDefault
    : DecisionTraceEvent;

// LLM response received
public sealed record LLMResponseEvent(
    string DeliberationName,
    string RawOutput,
    float Confidence,
    string? RefinedIntent,
    int TokensUsed,
    string ContextStrategy)      // None | Compaction | SlidingWindow | RAG
    : DecisionTraceEvent;

// Threshold evaluation outcome
public sealed record ThresholdEvaluationEvent(
    string DeliberationName,
    float ActualConfidence,
    float EffectiveThreshold,
    bool Passed,
    string NextAction)           // Resolved | HumanInTheLoop | Escalated | Forwarded
    : DecisionTraceEvent;

// HumanInTheLoop raised
public sealed record HumanInTheLoopRequestedEvent(
    string DeliberationName,
    string Question,
    string Context,
    float ActualConfidence,
    float RequiredThreshold,
    string HumanInTheLoopProvider) : DecisionTraceEvent;

// HumanInTheLoop resolved by human
public sealed record HumanInTheLoopResolvedEvent(
    HumanInTheLoopResultType ResultType,
    string? HumanDecision,
    string? HumanReasoning,
    string ApprovedBy,
    TimeSpan ResponseTime) : DecisionTraceEvent;

// Tool invoked
public sealed record ToolInvokedEvent(
    string ToolName,
    string ToolTier,
    string SerializedInput,
    string? PolicyEnforced) : DecisionTraceEvent;

// Tool completed
public sealed record ToolCompletedEvent(
    string ToolName,
    string SerializedOutput,
    TimeSpan Duration,
    bool Succeeded,
    string? FailureReason) : DecisionTraceEvent;

// A2A dispatched
public sealed record A2ACallEvent(
    string CallerAgentId,
    string IntentText,
    int HopCount) : DecisionTraceEvent;

// Caller suspended waiting for A2A signal
public sealed record A2ASuspendedEvent(
    string CallerWorkflowId,
    string CalleeAgentId,
    string SignalName,
    string CorrelationId) : DecisionTraceEvent;

// Caller resumed  -  CallerRestarted shows if process restarted mid-wait
public sealed record A2AResumedEvent(
    string CallerWorkflowId,
    string SignalName,
    string CorrelationId,
    bool CallerRestarted,
    TimeSpan SuspendedFor) : DecisionTraceEvent;

// Final deliberate result
public sealed record DeliberateResultEvent(
    string ResultType,           // Resolved | Escalated | Forwarded | HumanInTheLoop
    string? Output,
    string? TargetAgentId) : DecisionTraceEvent;

// Error occurred
public sealed record ErrorEvent(
    string ExceptionType,
    string Message,
    string? ToolOrDeliberationName) : DecisionTraceEvent;
```

### 28.5 Framework Writes  -  Developer Writes Zero

Every event is written by the framework pipeline automatically:

```
IntentReceivedEvent         -  Meta Agent on intent arrival
RoutingDecisionEvent        -  Meta Agent after LLM or keyword routing
DeliberationStartedEvent    -  ConfidenceThresholdDeliberationFilter before LLM call
LLMResponseEvent            -  ConfidenceThresholdDeliberationFilter after LLM call
ThresholdEvaluationEvent    -  ConfidenceThresholdDeliberationFilter after evaluation
HumanInTheLoopRequestedEvent          -  ConfidenceThresholdDeliberationFilter on HITL trigger
HumanInTheLoopResolvedEvent           -  IHumanInTheLoopProvider after human responds
ToolInvokedEvent            -  AgentToolDispatcher before tool execution
ToolCompletedEvent          -  AgentToolDispatcher after tool execution
A2ACallEvent                -  IAgentCaller on A2A send
A2ASuspendedEvent           -  IDurabilityEngine on durable suspension (SendAsync)
A2AResumedEvent             -  IDurabilityEngine on signal receipt (SendAsync)
DeliberateResultEvent       -  framework after final result determined
ErrorEvent                  -  any exception in any pipeline stage
```

### 28.6 Console REPL  -  trace Command

```
> trace wf_a1b2c3

Decision Trace  -  wf_a1b2c3
Correlation: corr_001  Agent: support.billing.v1  Status: Completed

[00:00:00.000] IntentReceived
               "Process refund of $95,000 for INV-9999"
               Principal: siva@acme.com  Tenant: acme

[00:00:00.042] RoutingDecision
               Strategy: LLM  Target: support.billing.v1  Confidence: High
               Reasoning: "Intent matches Process refunds capability"

[00:00:00.103] DeliberationStarted
               Method: AssessRefundIntent  Template: AssessRefundIntent.mustache
               Threshold: 0.75 (source: State)

[00:00:00.891] LLMResponse
               Confidence: 0.61  Tokens: 412  Context: None

[00:00:00.892] ThresholdEvaluation
               Actual: 0.61  Required: 0.75  Passed: false  Next: HumanInTheLoop

[00:00:00.893] HumanInTheLoopRequested
               Provider: ConsoleHumanInTheLoopProvider
               Question: "Is this a legitimate large refund request?"

[00:00:18.441] HumanInTheLoopResolved
               Type: Overridden  ApprovedBy: console  ResponseTime: 17.5s
               Decision: "Route to disputes team"

[00:00:18.442] ToolInvoked
               Tool: CommitRefundToSapWorker  Tier: Enterprise
               Policy: SeniorBillingManager [ok]

[00:00:19.103] ToolCompleted
               Duration: 661ms  Succeeded: true

[00:00:19.104] DeliberateResult
               Type: Resolved  Output: "Routed to disputes team"
```

### 28.7 Test Assertions

```csharp
[Fact]
public async Task Should_Raise_HumanInTheLoop_When_Confidence_Below_Threshold()
{
    var result = await _harness
        .WithIdentity(i => i.Roles("BillingManager"))
        .SendAsync("Process refund of $95,000 for INV-9999");

    var trace = result.DecisionTrace;

    trace.ShouldContainEvent<DeliberationStartedEvent>(e =>
        e.DeliberationName == "AssessRefundIntent");

    trace.ShouldContainEvent<ThresholdEvaluationEvent>(e =>
        !e.Passed && e.NextAction == "HumanInTheLoop");

    trace.ShouldContainEvent<HumanInTheLoopRequestedEvent>(e =>
        e.HumanInTheLoopProvider == "ConsoleHumanInTheLoopProvider");

    trace.ShouldContainEvent<HumanInTheLoopResolvedEvent>(e =>
        e.ResultType == HumanInTheLoopResultType.Approved);
}
```

### 28.8 Package Group

```
-- Tracing ------------------------------------------------------------------
AgentCore.Tracing.InMemory      IDecisionTraceWriter + IDecisionTraceReader
                                  ConcurrentDictionary  -  process lifetime (default)
                                  Queryable from REPL and tests immediately

AgentCore.Tracing.Postgres      IDecisionTraceWriter + IDecisionTraceReader
                                  Persisted  -  full audit history

AgentCore.Tracing.SqlServer     IDecisionTraceWriter + IDecisionTraceReader

AgentCore.Tracing.MongoDb       IDecisionTraceWriter + IDecisionTraceReader
                                  Document model  -  natural fit for trace graph

AgentCore.Tracing.AzureTable    IDecisionTraceWriter + IDecisionTraceReader
```



---

*AgentCore Framework Specification v0.3.8  -  May 18, 2026*
