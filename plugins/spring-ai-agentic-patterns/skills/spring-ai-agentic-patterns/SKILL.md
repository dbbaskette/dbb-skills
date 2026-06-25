---
name: spring-ai-agentic-patterns
description: Use when building LLM agents or multi-step AI workflows in Java with Spring AI / ChatClient — choosing among chain, parallelization, routing, orchestrator-workers, and evaluator-optimizer (or deciding none is needed), and matching the canonical spring-ai-examples class, method, and record names. Covers structured output via .entity() and model portability.
metadata:
  origin: dbb-skills
  source: https://docs.spring.io/spring-ai/reference/api/effective-agents.html
  verifiedAgainst: spring-ai-examples@main (2026-06)
---

# Spring AI Agentic Patterns

Reference for Spring AI's five agentic workflow patterns (from Anthropic's [Building Effective Agents](https://www.anthropic.com/research/building-effective-agents)), grounded in the canonical [`spring-projects/spring-ai-examples`](https://github.com/spring-projects/spring-ai-examples/tree/main/agentic-patterns) `agentic-patterns` modules.

## Start simple — most tasks need no pattern

A single `ChatClient` call with structured output handles extract / classify / transform / summarize-one-thing. Reach for a *workflow* pattern only when the task's shape demands it. Reach for an *autonomous agent* (open-ended tool loop) only when no fixed path exists. Over-reaching for orchestration is the most common mistake.

```java
// No pattern needed — one bounded call, typed result:
Order o = chatClient.prompt().user(email).call().entity(Order.class);
```

## Which pattern when

| If the task… | Use | Canonical entry point |
|---|---|---|
| is one bounded request (extract / classify / transform), even with typed output | **No pattern** — single call + `.entity(T.class)` | `chatClient.prompt()…call().entity(T.class)` |
| is a fixed, linear pipeline where each step's output feeds the next | **Chain** (prompt chaining) | `ChainWorkflow.chain(String)` |
| fans out to a *known, fixed* set of independent subtasks | **Parallelization** (sectioning / voting) | `ParallelizationlWorkflow.parallel(prompt, inputs, nWorkers)` |
| must classify input, then dispatch to a specialized prompt | **Routing** | `RoutingWorkflow.route(input, routes)` |
| fans out to subtasks *not known until runtime* (LLM decides the breakdown) | **Orchestrator-Workers** | `OrchestratorWorkers.process(String)` |
| needs generate → critique → refine against criteria, looped | **Evaluator-Optimizer** | `EvaluatorOptimizer.loop(String)` |
| has no fixed path: model picks tools + order, loops until satisfied | **Autonomous agent** (not in this module set) | tool-calling `ChatClient` loop |

**Confusable distinctions (where pattern choice goes wrong):**
- **Chain vs Parallelization** — sequential, each step depends on the last → chain; independent subtasks, no dependency → parallelization.
- **Parallelization vs Orchestrator-Workers** — subtask set is *fixed and known up front* → parallelization; *discovered at runtime by the LLM* → orchestrator-workers.
- **Orchestrator-Workers vs Autonomous agent** — decompose-then-delegate-then-synthesize plan → orchestrator-workers; open-ended reason-act loop with no plan → agent.

## Canonical implementations

All five live in package `com.example.agentic`. **Two `ChatClient` idioms** appear, and the modules are not uniform:
- **Positional string + `.content()`** (string in / string out): chain, parallelization, routing's *execution* leg.
- **Fluent `.prompt().user(u -> u.text(p).param(k, v)).call().entity(Record.class)`** (structured output): orchestrator-workers, evaluator-optimizer, routing's *selection* leg.

```java
// 1. Chain  —  no records
new ChainWorkflow(chatClient, systemPrompts).chain(userInput);          // String
// internal: chatClient.prompt(step + "\n" + response).call().content()

// 2. Parallelization  —  NOTE the canonical class name has a typo (extra "l")
new ParallelizationlWorkflow(chatClient)
    .parallel("Analyze impact on this stakeholder group.",
              List.of("Customers: …", "Employees: …", "Investors: …", "Suppliers: …"),
              4);                                                        // List<String>
// internal: Executors.newFixedThreadPool(nWorkers) + CompletableFuture; prompt(…).call().content()

// 3. Routing  —  record RoutingResponse(String reasoning, String selection)
Map<String,String> routes = Map.of(
    "billing",   "You are a billing specialist. …",
    "technical", "You are a technical support engineer. …",
    "general",   "You are a customer service representative. …");
new RoutingWorkflow(chatClient).route("My account was charged twice", routes);  // String
// selection leg: .call().entity(RoutingResponse.class)   execution leg: .call().content()

// 4. Orchestrator-Workers  —  process() returns FinalResponse
FinalResponse r = new OrchestratorWorkers(chatClient)
    .process("Generate technical and user-friendly docs for a REST endpoint");
r.analysis(); r.workerResponses();
// records: Task(String type, String description)
//          OrchestratorResponse(String analysis, List<Task> tasks)
//          FinalResponse(String analysis, List<String> workerResponses)

// 5. Evaluator-Optimizer  —  loop() returns RefinedResponse (bounded internally)
RefinedResponse r = new EvaluatorOptimizer(chatClient)
    .loop("Create a thread-safe counter in Java");
r.solution(); r.chainOfThought();
// records: Generation(String thoughts, String response)
//          EvaluationResponse(Evaluation evaluation, String feedback)
//          enum Evaluation { PASS, NEEDS_IMPROVEMENT, FAIL }
//          RefinedResponse(String solution, List<Generation> chainOfThought)
```

Each class also takes a `(ChatClient)` constructor; orchestrator/evaluator/chain add a second constructor accepting custom prompt(s).

## Spring AI leverage

- **Structured output** — `.entity(SomeRecord.class)` injects format instructions and deserializes JSON. Use it whenever control flow *branches* on the model's output (routing selection, evaluator verdict) instead of parsing a `String`.
- **Model portability** — swap the `spring-ai-starter-model-*` dependency; the `ChatClient` API is unchanged. The examples target `spring-ai-starter-model-anthropic` (OpenAI/Ollama starters commented out).
- **Always bound loops** — `EvaluatorOptimizer.loop()` caps iterations internally; preserve that guardrail in any reimplementation.

## Common mistakes

- Building an orchestrator/agent when a single `.entity()` call would do.
- Choosing parallelization when subtasks are discovered at runtime (→ orchestrator-workers), or orchestrator-workers when the set is fixed (→ parallelization).
- Parsing a `String` when a decision depends on the output — use `.entity(record)`.
- Copying the reference doc's older `spring-ai-starter-model-openai` snippets and expecting them to match current API.

## Source & version

- Concept: Anthropic — https://www.anthropic.com/research/building-effective-agents
- Spring AI guide: https://docs.spring.io/spring-ai/reference/api/effective-agents.html
- Canonical code: https://github.com/spring-projects/spring-ai-examples/tree/main/agentic-patterns
- **Verified against `spring-ai-examples@main`, June 2026:** Spring AI `2.0.0`, Spring Boot `4.0.0`, Java 17. Re-check class/record names and versions against the repo before relying on exact signatures — the examples evolve.
