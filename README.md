# AgentCore

AgentCore is a .NET 10 framework for building production-grade AI agent systems. It targets Clean Architecture and SOLID principles, depending exclusively on .NET platform abstractions. No concrete library is referenced in the core package.

## Governing Principles

| Principle | Rule |
|---|---|
| Framework-Agnostic | Core depends only on .NET abstractions (`ILogger`, `IDistributedCache`, `IAuthorizationService`, MEAI, etc.) |
| Zero Infrastructure on Day One | `AddAgentCore()` + `AddAgentCoreDefaults()` gives a fully working system with no Docker, no external services |
| RBAC Everywhere | Authorization enforced in all environments. No anonymous mode, no dev escape hatch |
| Meta Agent is Infrastructure | Ships with AgentCore, always active. Developers register agents; the Meta Agent routes |
| Four Constructor Services | Agents accept only `ICognitiveProvider`, `IPromptProvider`, `IAgentStateProvider`, `IAgentCaller` |
| Four Attributes, Zero Ambiguity | `[Deliberate]`, `[InternalToolCall]`, `[ExternalToolCall]`, `[EnterpriseToolCall]` |

## Quick Start

```bash
dotnet add package AgentCore
dotnet add package AgentCore.Hosting
```

```csharp
// Program.cs - fully working in under 10 lines
var builder = Host.CreateDefaultBuilder(args)
    .ConfigureServices((ctx, services) =>
    {
        services.AddAgentCore();
        services.AddAgentCoreDefaults();   // InMemory everything
        services.AddAgent<MyFirstAgent>();

        services.AddAuthentication().AddJwtBearer(...);
        services.AddAuthorization(options =>
        {
            options.AddPolicy(AgentCoreConstants.MetaAgentRootPolicy,
                p => p.RequireAuthenticatedUser());
        });
    });

await builder.Build().RunAsync();
```

```bash
# dotnet new templates - scaffold correct structure immediately
dotnet new install AgentCore.Templates

dotnet new agentcore-solution -n MyAgentPlatform
dotnet new agentcore-agent  -n SupportBilling   -o Agents/Agents.Billing
dotnet new agentcore-worker -n CommitRefundToSap -o Agents/Agents.Billing
dotnet new agentcore-host   -n Finance           -o Hosts/Hosts.Finance
```

## The Four Attributes

```csharp
// LLM reasoning via ICognitiveProvider - returns DeliberateResult
[Deliberate("Assess refund request and route to appropriate handler")]
public async Task<DeliberateResult> AssessRefundIntent(
    CognitiveRequest request, CancellationToken ct) { ... }

// Pure computation - in-memory, no LLM, no network
[InternalToolCall("Formats currency into localized string")]
public Task<string> FormatCurrency(decimal amount, string locale) { ... }

// Deterministic external API call - resilience pipeline applied automatically
[ExternalToolCall("Fetches customer invoices from billing API")]
public async Task<InvoiceList> FetchInvoices(string customerId, CancellationToken ct) { ... }

// Critical system action - machine identity (OAuth2 CC), idempotency and audit automatic
[Authorize(Roles = "SeniorBillingManager")]
[EnterpriseToolCall("Commits refund to SAP billing system")]
public async Task<RefundResult> CommitRefund(RefundRequest request, CancellationToken ct) { ... }
```

## Agent Anatomy

```csharp
[Authorize(Policy = "BillingManager")]
public class SupportBillingAgent : AgentBase<BillingState>
{
    private readonly ICognitiveProvider _cognitive;
    private readonly IPromptProvider _prompts;
    private readonly IAgentStateProvider _state;  // optional
    private readonly IAgentCaller _caller;         // optional - A2A

    // Four permitted framework services - nothing else
    public SupportBillingAgent(
        ICognitiveProvider cognitive,
        IPromptProvider prompts,
        IAgentStateProvider state,
        IAgentCaller caller)
    {
        _cognitive = cognitive;
        _prompts   = prompts;
        _state     = state;
        _caller    = caller;
    }

    public override string AgentId   => "support.billing.v1";
    public override string TaskQueue => "billing";

    protected override void ConfigureTools(IAgentToolBuilder builder)
    {
        builder.AddLocalAttributes();
        builder.AddEnterpriseWorker<CommitRefundToSapWorker>(); // worker owns ISapBillingService
    }

    protected override void ConfigureDeliberations(IAgentDeliberationBuilder builder)
        => builder.AddLocalAttributes();

    [Deliberate("Assess refund request and route to appropriate handler")]
    public async Task<DeliberateResult> AssessRefundIntent(
        CognitiveRequest request, CancellationToken ct)
    {
        var prompt = await _prompts.GetAsync("AssessRefundIntent", new
        {
            customerMessage = request.Content.OfType<TextContent>().First().Text
        }, ct);

        var result = await _cognitive.ProcessAsync(
            CognitiveRequest.For(prompt).WithContent(request.Content).Build(), ct);

        return DeliberateResult.Resolved(result.Output);
    }

    [InternalToolCall("Formats currency into localized string")]
    public Task<string> FormatCurrency(decimal amount, string locale)
        => Task.FromResult(amount.ToString("C", CultureInfo.GetCultureInfo(locale)));
}
```

## Repository Structure

```
AgentCore/
  src/
    core/
      AgentCore/                          Interfaces, attributes, base classes - no concrete code

    defaults/                             Zero-infrastructure implementations; what AddAgentCoreDefaults() wires
      AgentCore.Hosting/                  AddAgentCore() and AddAgentCoreDefaults()
      AgentCore.Cognitive.InMemory/       ICognitiveProvider - scripted responses for testing
      AgentCore.Context.Compaction/       IContextProvider - LLM summarisation (default)
      AgentCore.Context.SlidingWindow/    IContextProvider - last N turns verbatim
      AgentCore.Durability.InMemory/      IDurabilityEngine - in-process dev/test
      AgentCore.Eventing.InMemory/        IAgentEventBus - in-process dev/test
      AgentCore.HumanInTheLoop.Console/   IHumanInTheLoopProvider - console stdin/stdout (default)
      AgentCore.Prompts.InMemory/         IPromptProvider - in-process testing
      AgentCore.Prompts.Mustache/         IPromptProvider - filesystem + Mustache (default)
      AgentCore.Routing.Centralized/      IAgentRoutingStrategy - Meta Agent LLM routing (default)
      AgentCore.Routing.Direct/           IAgentRoutingStrategy - deterministic known-at-design-time
      AgentCore.State.InMemory/           IAgentStateProvider - in-process dev/test
      AgentCore.Streaming.InMemory/       IAgentStreamChannel - in-process dev/test
      AgentCore.Telemetry.InMemory/       IAgentTelemetry - ILogger only (default)
      AgentCore.Tracing.InMemory/         IDecisionTraceWriter/Reader - ConcurrentDictionary (default)

    concrete/                             Implementations that require external infrastructure
      AgentCore.Cognitive.LiteLLM/        ICognitiveProvider - production via LiteLLM proxy
      AgentCore.Context.Rag/              IContextProvider - vector retrieval
      AgentCore.Durability.Sqlite/        IDurabilityEngine - integration/CI
      AgentCore.Gateway.Management/       MapAgentManagement - HTTP management surface
      AgentCore.Gateway.Rest/             MapAgentGateway - REST
      AgentCore.Gateway.WebSocket/        MapAgentStream - WebSocket streaming
      AgentCore.HumanInTheLoop.Durable/   IHumanInTheLoopProvider - durable suspension via IDurabilityEngine
      AgentCore.Routing.Decentralized/    IAgentRoutingStrategy - event bus capability lookup
      AgentCore.State.Redis/              IAgentStateProvider - production
      AgentCore.State.Sqlite/             IAgentStateProvider - integration/CI
      AgentCore.Streaming.Redis/          IAgentStreamChannel - production
      AgentCore.Telemetry.OpenTelemetry/  IAgentTelemetry - OpenTelemetry SDK

    tests/
      AgentCore.Tests/                    Framework unit tests
      AgentCore.Testing/                  AgentTestHarness and test doubles for consumers

    examples/
      AgentCore.Console/                  IAgentConsoleRunner interactive REPL
      AgentCore.Templates/                dotnet new template pack

  docs/
    AgentCore-Spec.md                     Full technical specification v0.3.8
```

### Consumer Solution Structure (generated by `dotnet new agentcore-solution`)

When consuming AgentCore, the `dotnet new` templates scaffold this layout in your own solution:

```
YourSolution/
  Agents/                               Pure class libraries - reference AgentCore only
    Agents.Billing/
      SupportBillingAgent.cs
      CommitRefundToSapWorker.cs
      BillingState.cs
      Prompts/support.billing.v1/
        AssessRefundIntent.mustache
    Agents.Orders/ ...

  Hosts/                                Thin wiring projects
    Hosts.Dev/                          All agents, InMemory defaults
    Hosts.Finance/                      SupportBillingAgent and PayrollAgent
    Hosts.All/                          Integration test host
```

Agent class libraries reference `AgentCore` only. They never reference durability packages, broker packages, or domain infrastructure. Domain services belong exclusively in worker classes.

```
Agents.Billing -> AgentCore             (correct)
Agents.Billing -> AgentCore.Hosting     (not permitted - host concern)
Agents.Billing -> ISapBillingService    (not permitted - goes in worker)
```

## Graduation Path

```
Day 1   AddAgentCore() + AddAgentCoreDefaults()                    InMemory, zero Docker
Day 30  AddAgentCoreDurability<SqliteDurabilityEngine>()           Integration testing
Day 90  AddAgentCoreDurability<TemporalDurabilityEngine>()         Production durability
```

```csharp
// Program.cs - override only what differs from defaults
services.AddAgentCore();
services.AddAgentCoreDefaults();   // start with all InMemory

// Override individual aspects - last registration wins
services.AddAgentCoreDurability<DistributedDurabilityEngine>(
    ctx.Configuration.GetSection("AgentCore:Durability"));
services.AddAgentCoreState<PostgresAgentStateProvider>(
    ctx.Configuration.GetSection("AgentCore:State"));
services.AddAgentCoreTelemetry<OpenTelemetryAgentTelemetry>(
    ctx.Configuration.GetSection("AgentCore:Telemetry"));

services.AddAgent<SupportBillingAgent>();
services.AddAgent<PayrollAgent>();
```

## RBAC - Three Enforcement Layers

```
Layer 1 - Root Gate (Centralized routing only)
          "Are you allowed to use AgentCore at all?"
          Failure: 403, no routing, no manifest exposed

Layer 2 - Agent [Authorize]  (always enforced)
          "Are you allowed to use this specific agent?"
          Failure: 403, agent not dispatched

Layer 3 - Tool / Deliberation [Authorize]  (always enforced)
          "Are you allowed to invoke this specific method?"
          Failure: 403, audit event emitted
```

## Agent-to-Agent Communication

```csharp
// Durable synchronous - caller suspends until callee completes
var response = await _caller.SendAsync(
    AgentIntent.For("Generate invoice for order {id}").Build(), ct);

// Event-driven - caller continues immediately, retrieves result later
var correlationId = await _caller.PublishAsync(
    AgentIntent.For("Send shipping notification").Build(), ct);
```

`CallerAgentId` and `HopCount` are set by the framework, never by the developer.
Loop prevention is a hard framework constraint. The Meta Agent filters the caller from candidates automatically.

## Human-in-the-Loop (HITL)

When a `[Deliberate]` method returns with confidence below the configured threshold,
`IHumanInTheLoopProvider` is invoked automatically by `ConfidenceThresholdDeliberationFilter`.
The developer never writes threshold or HITL logic in method bodies.

```
Confidence >= threshold    Resolved - pass through to caller
Confidence <  threshold    IHumanInTheLoopProvider.RequestAsync(HumanInTheLoopRequest)
    Approved      use LLM output, proceed
    Overridden    use human answer, proceed
    Rejected      EscalatedResult - Meta Agent re-routes
    TimedOut      EscalatedResult - Meta Agent re-routes
```

Default: `ConsoleHumanInTheLoopProvider` (interactive, zero infrastructure).
Production: `AgentCore.HumanInTheLoop.Durable` (durable suspension via `IDurabilityEngine`).

## Testing

```csharp
_harness = AgentTestHarness.Create(services =>
{
    services.AddAgentCore();
    services.AddAgentCoreDefaults();
    services.AddAgent<SupportBillingAgent>();

    services.AddTestDouble<CommitRefundToSapWorker>(
        req => new RefundResult { Success = true });
    services.AddTestPrompts(p =>
        p.Add("AssessRefundIntent", "Classify: {{customerMessage}}"));
});

var result = await _harness
    .WithIdentity(i => i.UserId("u-001").Roles("BillingManager")
        .Claims(("tenantId", "acme"), ("agentcore_access", "true")))
    .SendAsync("Process refund of $120 for INV-4421");

result.ShouldBeCompleted();
result.State<BillingState>().Status.ShouldBe("Completed");
result.ToolCalls.ShouldContain("CommitRefundToSapWorker");
```

## Console REPL

```
AgentCore Console [InMemory | Auth: JWT]

> send "Process a refund of $120 for INV-4421"
[MetaAgent]           Root gate GRANTED
[MetaAgent]           Routing via LLM -> SupportBillingAgent (High)
[SupportBillingAgent] Deliberating: AssessRefundIntent
[SupportBillingAgent] Confidence: 0.91 >= 0.85 -> Resolved
[SupportBillingAgent] Tool: CommitRefundToSapWorker -> Success
Result: Refund of $120.00 processed for INV-4421.

> trace wf_a1b2c3          inspect decision trace
> state wf_a1b2c3          inspect workflow state
> workflows                list all workflow instances
> agents                   list registered agents and capabilities
> health                   show health report
> signal <id> HumanInTheLoopResponse  send HITL signal to suspended workflow
> replay <id>              replay workflow from history (debug)
```

## NuGet Package Taxonomy

| Package | Interface | Notes |
|---|---|---|
| `AgentCore` | (abstractions only) | Core - no implementation |
| `AgentCore.Hosting` | `AddAgentCore()` + `AddAgentCoreDefaults()` | Install on day one |
| `AgentCore.Routing.Centralized` | `IAgentRoutingStrategy` | Meta Agent LLM routing - default |
| `AgentCore.Routing.Decentralized` | `IAgentRoutingStrategy` | Event bus capability lookup |
| `AgentCore.Routing.Direct` | `IAgentRoutingStrategy` | Deterministic routing |
| `AgentCore.Durability.InMemory` | `IDurabilityEngine` | Dev/test |
| `AgentCore.Durability.Sqlite` | `IDurabilityEngine` | Integration/CI |
| `AgentCore.Durability.Temporal` | `IDurabilityEngine` | Production |
| `AgentCore.Durability.Dapr` | `IDurabilityEngine` | Production |
| `AgentCore.State.InMemory` | `IAgentStateProvider` | Dev/test |
| `AgentCore.State.Sqlite` | `IAgentStateProvider` | Integration/CI |
| `AgentCore.State.Redis` | `IAgentStateProvider` | Production |
| `AgentCore.State.Postgres` | `IAgentStateProvider` | Production |
| `AgentCore.State.SqlServer` | `IAgentStateProvider` | Production |
| `AgentCore.Streaming.InMemory` | `IAgentStreamChannel` | Dev/test |
| `AgentCore.Streaming.Redis` | `IAgentStreamChannel` | Production |
| `AgentCore.Streaming.SignalR` | `IAgentStreamChannel` | Production |
| `AgentCore.Eventing.InMemory` | `IAgentEventBus` | Dev/test |
| `AgentCore.Eventing.Kafka` | `IAgentEventBus` | Production |
| `AgentCore.Eventing.AzureEventHub` | `IAgentEventBus` | Production |
| `AgentCore.Cognitive.InMemory` | `ICognitiveProvider` | Testing |
| `AgentCore.Cognitive.LiteLLM` | `ICognitiveProvider` | Production via LiteLLM proxy |
| `AgentCore.Context.Compaction` | `IContextProvider` | Default - LLM summarisation |
| `AgentCore.Context.SlidingWindow` | `IContextProvider` | Last N turns verbatim |
| `AgentCore.Context.Rag` | `IContextProvider` | Vector retrieval |
| `AgentCore.Prompts.Mustache` | `IPromptProvider` | Filesystem and Mustache - default |
| `AgentCore.Prompts.Database` | `IPromptProvider` | Database-backed |
| `AgentCore.Prompts.InMemory` | `IPromptProvider` | Testing |
| `AgentCore.Telemetry.InMemory` | `IAgentTelemetry` | ILogger only - default |
| `AgentCore.Telemetry.OpenTelemetry` | `IAgentTelemetry` | OpenTelemetry SDK |
| `AgentCore.Telemetry.Prometheus` | `IAgentTelemetry` | Prometheus metrics |
| `AgentCore.Telemetry.AzureMonitor` | `IAgentTelemetry` | Azure Monitor |
| `AgentCore.Telemetry.Datadog` | `IAgentTelemetry` | Datadog |
| `AgentCore.HumanInTheLoop.Console` | `IHumanInTheLoopProvider` | Interactive console - default |
| `AgentCore.HumanInTheLoop.Durable` | `IHumanInTheLoopProvider` | Durable suspend and signal |
| `AgentCore.HumanInTheLoop.Slack` | `IHumanInTheLoopProvider` | Slack approval |
| `AgentCore.HumanInTheLoop.Teams` | `IHumanInTheLoopProvider` | Teams adaptive card |
| `AgentCore.Tracing.InMemory` | `IDecisionTraceWriter/Reader` | ConcurrentDictionary - default |
| `AgentCore.Tracing.Postgres` | `IDecisionTraceWriter/Reader` | Persisted audit history |
| `AgentCore.Tracing.MongoDb` | `IDecisionTraceWriter/Reader` | Document model |
| `AgentCore.Gateway.Rest` | REST gateway | `MapAgentGateway` |
| `AgentCore.Gateway.WebSocket` | WebSocket gateway | `MapAgentStream` |
| `AgentCore.Gateway.Management` | HTTP management | `MapAgentManagement` |
| `AgentCore.Testing` | `AgentTestHarness` | Test doubles and fluent assertions |
| `AgentCore.Console` | `IAgentConsoleRunner` | Interactive REPL |
| `AgentCore.Templates` | dotnet new templates | agentcore-solution / agent / worker / host |

## LiteLLM - Model Swapping

```csharp
// Convention over configuration - environment drives model selection
if (builder.Environment.IsDevelopment())
{
    builder.Services.AddOpenAIChatClient(
        modelId: configuration["AgentCore:LLM:Model"],    // "ollama/llama3"
        apiKey: "not-required",
        endpoint: new Uri(configuration["AgentCore:LLM:Endpoint"]));  // "http://localhost:4000"
}
else
{
    builder.Services.AddOpenAIChatClient(
        modelId: configuration["AgentCore:LLM:Model"],    // "azure/gpt-4o"
        apiKey: configuration["AgentCore:LLM:ApiKey"],
        endpoint: new Uri(configuration["AgentCore:LLM:Endpoint"]));  // "https://llm-proxy.internal"
}
```

## Kubernetes

Each agent type has its own task queue and scales independently via HPA on `agentcore_task_queue_depth`.
Probes use exec, so no HTTP server is required on the agent process.

```yaml
livenessProbe:
  exec:
    command: ["cat", "/tmp/agentcore-healthy"]
readinessProbe:
  exec:
    command: ["cat", "/tmp/agentcore-ready"]
```

- Agent Unhealthy (durability down): ready file deleted, removed from routing
- Agent Degraded (cognitive down): ready file present, keyword fallback active, still routing

## Observability

Zero developer instrumentation required. The framework emits all telemetry via
`System.Diagnostics.ActivitySource`, `System.Diagnostics.Metrics`, and `ILogger`.
Plug in a backend package:

```csharp
services.AddAgentCoreTelemetry<OpenTelemetryAgentTelemetry>(
    ctx.Configuration.GetSection("AgentCore:Telemetry"));
```

Key canonical metrics: `agentcore.workflow.duration.ms`, `agentcore.deliberation.confidence.value`,
`agentcore.routing.strategy.count`, `agentcore.meta.gap.count`, `agentcore.hitl.request.count`.

## Error Taxonomy

| Exception | Retry | Audit | Notes |
|---|---|---|---|
| `AgentDeliberationException` | Yes - backoff | No | ICognitiveProvider call failed |
| `AgentRoutingException` | No | No | No agent matched or all failed RBAC |
| `AgentAuthorizationException` | No | Yes - always | Any [Authorize] layer |
| `AgentHopLimitException` | No | Yes | A2A hop limit exceeded |
| `AgentToolException` | Yes - Resilience | No | Tool execution failed |
| `AgentStateException` | No | Yes - alert | Workflow unrecoverable, requires human signal |

## Specification

Full technical specification: [docs/AgentCore-Spec.md](docs/AgentCore-Spec.md) - v0.3.8
