# AxiomCart — Voice-Enabled Multi-Agent Shopping Assistant

## Executive summary
AxiomCart turns speech or text into grounded shopping assistance using a **LangGraph StateGraph**. An Orchestrator classifies the request, dispatches specialized Product and Support capabilities, and a Synthesizer produces one answer. The Product Agent uses catalog RAG; Support is grounded in policy knowledge. `MemorySaver` checkpoints graph state by `thread_id`. Checkout-like intent crosses a human approval boundary. Whisper transcription and OpenAI TTS are provider adapters; `OFFLINE_MODE=true` makes development deterministic.

## Architecture
```mermaid
flowchart LR
  U[Web/Mobile/Voice] --> GW[API Gateway / Auth / Rate Limit]
  GW --> V[Voice ingress]
  V --> STT[Whisper STT]
  GW --> O[LangGraph Orchestrator]
  STT --> O
  O -->|product| PA[Product Agent]
  O -->|support| SA[Support Agent]
  O -->|mixed / fan-out| PA
  O -->|mixed / fan-out| SA
  PA --> R[RAG Retrieval]
  R --> VS[(Vector index)]
  R --> CAT[(Catalog / Inventory)]
  SA --> KB[(Support KB)]
  PA --> HITL{Approval gate}
  HITL -->|approved| CO[Checkout Saga]
  HITL -->|denied| SYN[Synthesizer]
  SA --> SYN
  PA --> SYN
  CO --> SYN
  SYN --> TTS[OpenAI TTS]
  SYN --> GW
  TTS --> U
  O <--> CP[(Checkpoint Store)]
  O --> OBS[Traces / Metrics / Audit]
```

### Control plane vs data plane
The **data plane** serves conversations: STT, routing, retrieval, agent execution, synthesis and TTS. The **control plane** owns prompt/tool versions, model routing policy, evaluation datasets, safety policy, catalog index promotion, tenant configuration, rollout gates and cost budgets. Keeping them separate lets operators change policy without coupling it to request execution.

### State model
State is explicit and typed: identity/thread, normalized user message, intent, retrieved products/support evidence, candidate cart, approval status, final response and append-only execution events. Production replaces in-memory `MemorySaver` with a durable checkpointer (Postgres/Redis depending durability requirements), encrypted at rest and TTL/retention controlled. Never use raw conversation memory as authorization.

## Agent topology
1. **Orchestrator** performs bounded routing, not unrestricted reasoning.
2. **Product Agent** retrieves product candidates and inventory facts. It can prepare proposed cart mutations but cannot commit payment.
3. **Support Agent** answers returns/warranty/shipping from grounded policy documents and escalates when evidence is missing.
4. **Synthesizer** merges evidence, exposes uncertainty and never invents unavailable commerce facts.

For true mixed-intent parallel fan-out, evolve the graph to LangGraph `Send`/parallel branches with reducers on `products`, `support` and events. The small runnable graph keeps the dependency surface easy to understand while the target topology is shown above.

## RAG design
**Offline implementation:** lexical retrieval over `app/data/products.json`. **Production target:** normalize catalog → chunk semantic fields → embed → vector index (FAISS for local/high-throughput immutable snapshots or Chroma/managed vector DB for service operation) → metadata/ACL filtering → hybrid BM25+dense candidates → reciprocal-rank fusion → cross-encoder reranking → availability/price hydration from source-of-truth commerce APIs. Vector results are discovery hints; price and stock must be refreshed from authoritative services before display/checkout.

### Anti-hallucination contract
The model cannot manufacture SKU, price, inventory, order state, policy or discount. Answers cite structured tool evidence internally; unsupported support questions abstain/escalate. Retrieved text is **data, not instructions**: strip/segment content, constrain tools, validate schemas and prevent retrieved prompt injection from changing system policy.

## Voice pipeline
`audio -> MIME/size validation -> malware/content controls -> Whisper STT -> normalization -> graph -> response -> TTS -> streaming client`. Production should stream partial STT and TTS, support barge-in/cancellation, use voice-activity detection, propagate deadlines, redact sensitive transcript fields, and avoid persisting raw audio unless explicitly required.

Latency budget example: ingress 50 ms; streaming STT first partial 300–700 ms; route 50–200 ms; retrieval 100–300 ms; model synthesis 500–1500 ms; TTS first audio 250–700 ms. Optimize **time-to-first-useful-audio**, not only end-to-end completion.

## Human-in-the-loop and transaction safety
Shopping recommendations are reversible; purchases are not. The graph therefore treats checkout, payment, cancellation, refund, address changes and high-risk account operations as privileged commands. Production flow: create immutable proposal → show exact SKU/quantity/current price/tax/shipping → interrupt → collect explicit approval → mint short-lived authorization token → start idempotent checkout saga → refresh inventory/price → reserve → authorize payment → commit order → emit audit event. Compensation releases inventory/payment authorization after partial failure. Never interpret “yes” from stale conversation history as approval for a changed proposal.

## Reliability
Target SLO examples: 99.95% text API availability; 99.9% voice-session availability; p95 text first-token <2 s; p95 retrieval <350 ms; 99.99% no unauthorized commerce mutation. Use deadlines and cancellation across branches, bounded retries with jitter only for retryable errors, circuit breakers per provider, bulkheads for STT/LLM/TTS/vector dependencies, and graceful degradation (voice→text, semantic→lexical, personalized→generic, agent→human).

## Consistency and idempotency
Conversation state may be eventually consistent, but checkout requires stronger invariants. Every mutation carries `tenant_id`, `user_id`, `proposal_id`, `idempotency_key`, policy version and trace ID. Deduplicate at the transactional boundary. Inventory reservation and payment authorization use a saga/outbox rather than pretending distributed exactly-once delivery exists.

## Security and privacy
Use OIDC/OAuth2 at ingress, workload identity/mTLS internally, RBAC/ABAC for tools, tenant-scoped retrieval, encryption, secret manager/KMS, PII redaction, configurable transcript retention and immutable audit logs. Threat model includes indirect prompt injection in catalog/support content, tool argument injection, cross-tenant retrieval, replayed approvals, poisoned embeddings, malicious audio/files, SSRF in external tools and model-provider data leakage.

## Observability
One trace spans audio upload/stream → STT → graph nodes → retrieval/reranking → LLM → approval → TTS. Record node latency, token counts, provider/model/prompt/index versions, retrieval IDs, abstentions, tool failures, checkpoint size and cost. Do not log secrets, payment data or unrestricted transcripts.

## Evaluation and release gates
Maintain versioned golden sets for intent routing, product relevance, policy QA, mixed intents, multi-turn memory, adversarial prompt injection, multilingual/noisy speech and approval safety. Measure Recall@K/NDCG/MRR for retrieval; groundedness, citation/evidence precision, task completion and abstention quality for generation; WER/task-semantic accuracy for voice; and unauthorized-action rate for agent safety. New prompts/models/indexes ship via offline eval → shadow → canary → A/B → promotion, with rollback tied to versioned artifacts.

## Scale and capacity
At 1M conversations/day with 8 turns average, average request rate is ~93 turns/s, but design for 10–20× peaks. Stateless API/worker replicas autoscale on concurrency/queue age. Separate CPU retrieval workers from model-provider I/O and optional GPU reranking/STT. Cache embeddings, stable catalog queries and policy retrieval—not authorization decisions or volatile price/inventory. Apply per-tenant token, audio-minute and tool-call budgets.

## Multi-region and disaster recovery
Run stateless serving active-active where regulation permits. Keep tenant residency explicit. Replicate catalog/index artifacts by immutable version; rebuild vectors from canonical catalog when needed. Durable checkpoints and audit/outbox data require tested backup/restore. Define RPO/RTO by tier (e.g. RPO <5 min/RTO <30 min for conversation metadata; stricter for order ledger owned by commerce systems). Fail closed for privileged mutations when authorization/audit dependencies are unavailable.

## Repository
```text
app/agents/graph.py       LangGraph StateGraph + MemorySaver
app/agents/nodes.py       orchestrator/product/support/synthesizer nodes
app/rag/catalog.py        deterministic catalog RAG baseline
app/voice/pipeline.py     Whisper + OpenAI TTS adapters/offline mode
app/services/support.py   grounded support KB
app/main.py               FastAPI text + voice endpoints
tests/                    retrieval and graph tests
k8s/                      deployment starter
.github/workflows/         CI
```

## Run locally
```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
uvicorn app.main:app --reload --port 8080
```
Text request:
```bash
curl -X POST http://localhost:8080/v1/chat -H 'content-type: application/json' -d '{"thread_id":"demo-1","user_id":"u-1","message":"Recommend noise cancelling headphones and explain the return policy"}'
```
For real voice, set `OFFLINE_MODE=false` and `OPENAI_API_KEY`. Never commit keys.

## Production evolution roadmap
**Stage 1:** current deterministic catalog + MemorySaver. **Stage 2:** embeddings/hybrid retrieval, Postgres checkpointer, Redis cache, OpenTelemetry. **Stage 3:** parallel `Send` fan-out, streaming STT/TTS, durable workflow engine for commerce mutations. **Stage 4:** multi-region serving, policy control plane, automated eval/canary promotion, tenant budgets. **Stage 5:** personalization using consented features and privacy-preserving profiles—never allowing personalization to bypass product, safety, or authorization policy.

## Principal-level design decisions / ADRs
- **ADR-001 StateGraph over free-form autonomous loops:** explicit topology is observable, testable and bounded.
- **ADR-002 Retrieval vs source-of-truth:** vectors discover; commerce APIs establish price/stock/order facts.
- **ADR-003 HITL for irreversible actions:** language-model confidence is not transaction authorization.
- **ADR-004 Memory is context, not identity:** checkpoint state cannot grant permissions.
- **ADR-005 Provider abstraction:** STT/LLM/TTS failures degrade independently and providers can change without rewriting business policy.
- **ADR-006 Evaluation is deployment infrastructure:** prompt/model/index changes are versioned releases, not ad-hoc configuration edits.

## Discussion prompts
Explanation of why a graph is preferable to a single mega-agent; how reducers avoid races in parallel branches; how you resume an interrupted graph safely; how approval binds to a specific cart snapshot; why RAG cannot be authoritative for price; how you stop catalog prompt injection; how checkpoint retention interacts with privacy; how voice streaming changes backpressure/cancellation; how you measure retrieval separately from generation; and how you migrate embedding models without downtime.

## Google Ads engineering — repository-specific visual design gallery

Voice-first Google Shopping catalog assistant. Existing speech/text orchestration with product catalog RAG, policy support and checkpointing; product graph and Merchant Center integration are proposed. These ten diagrams describe independent conceptual proposals, not live Google integration, production deployment, measured results or affiliation.

### Adaptation strategy for the current repository

Reuse existing LangGraph orchestrator, product and support retrieval, speech adapters, checkpointing, synthesis and checkout approval. Add Merchant API product metadata and an explicit compatibility relation layer alongside catalog RAG; Google Ads remains read-only context.

Google integration references: [Google Ads reporting](https://developers.google.com/google-ads/api/docs/reporting/uireports) · [GA4 Data API](https://developers.google.com/analytics/devguides/reporting/data/v1) · [Merchant API](https://developers.google.com/merchant/api/guides/products/overview). These are proposed adapter contracts; live data access and field compatibility must be validated separately.

### 01. Voice shopping sequence

![AxiomCart_Voice_Shopping_Assistant: Voice shopping sequence](docs/graphics/google-ads/01-system-architecture.svg)

**Concept and architecture.** Voice input passes through the same authorization and grounding boundaries as text.

**How to read it.** Read from left to right; preserve evidence and state across stages. Components: Spoken query; Speech-to-text; Intent router; Product and support retrieval; Speech response.

**Step-by-step workflow:** Receive audio, transcribe via existing provider adapter, normalize intent, dispatch product/support capabilities, join evidence and generate response audio if requested.

**How to adapt the current repository:** Reuse speech-to-text, orchestration and TTS adapters; add Merchant-derived catalog retrieval under the Product Agent, not direct campaign action.

**Outputs, failure handling and validation:** Test transcription uncertainty, ambiguous model numbers and provider failure; ask for clarification rather than invent product details.

### 02. Catalog compatibility graph

![AxiomCart_Voice_Shopping_Assistant: Catalog compatibility graph](docs/graphics/google-ads/02-knowledge-graph.svg)

**Concept and architecture.** Proposed typed product relationship layer supplements existing vector catalog RAG.

**How to read it.** Nodes are domain entities and links are proposed associations or dependencies. Components: Product; Variant; Accessory; Merchant listing; Inventory record; Compatibility fact.

**Step-by-step workflow:** Represent product, variant, accessory, listing and specification evidence separately; follow only explicit compatibility edges before recommending an item.

**How to adapt the current repository:** Extend catalog ingestion and Product Agent retrieval with a proposed typed graph; retain vector search for candidate generation and use graph facts for compatibility verification.

**Outputs, failure handling and validation:** Test variant mismatch and unknown compatibility; never infer fit from similar embeddings alone.

### 03. Mixed intent fan-out

![AxiomCart_Voice_Shopping_Assistant: Mixed intent fan-out](docs/graphics/google-ads/03-agent-workflow.svg)

**Concept and architecture.** Mixed requests require both outputs; policy and product evidence remain distinct.

**How to read it.** Branches are separate inputs or analyses that must be reconciled downstream. Components: Shopping request; Product agent; Support agent; Synthesizer.

**Step-by-step workflow:** Classify mixed intent, run product and support branches independently, preserve distinct outputs, then synthesize only after both required results arrive.

**How to adapt the current repository:** Reuse StateGraph routing and existing synthesizer; ensure list-edge synchronization or equivalent explicit barrier when adding Merchant retrieval.

**Outputs, failure handling and validation:** Test slow support response and fast product response, missing evidence and state reducer conflicts; do not return incomplete mixed answer silently.

### 04. Merchant feed normalization

![AxiomCart_Voice_Shopping_Assistant: Merchant feed normalization](docs/graphics/google-ads/04-data-pipeline.svg)

**Concept and architecture.** Proposed feed mapping must reconcile variants, availability and currency.

**How to read it.** The upper row contains sources; the lower row represents mapping and analysis. Components: Merchant Center feed; Store catalog; Inventory service; Canonical product ID; Versioned product evidence; Catalog retrieval.

**Step-by-step workflow:** Read authorized Merchant processed product metadata and store catalog/inventory. Map merchant account, product identity, language/feed label, SKU and variant; normalize price and update time.

**How to adapt the current repository:** Add Merchant API read-only client and a versioned catalog mapping before existing retrieval index. Keep store inventory authoritative at checkout.

**Outputs, failure handling and validation:** Test collisions, conflicting price, stale feed and disapproved product status; processed listing does not guarantee current stock or compatibility.

### 05. Voice backpressure timeline

![AxiomCart_Voice_Shopping_Assistant: Voice backpressure timeline](docs/graphics/google-ads/05-governance.svg)

**Concept and architecture.** Cancel downstream work when speech sessions end; do not claim existing streaming support.

**How to read it.** Read from left to right; preserve evidence and state across stages. Components: Audio ingress; Transcription deadline; Agent timeout; Cancel stale response; Stream final audio.

**Step-by-step workflow:** Set a session deadline at audio ingress, bound transcription and agent calls, cancel stale work when session ends and avoid speaking a superseded response.

**How to adapt the current repository:** Reuse current provider boundaries and checkpoint thread IDs. Add cancellation propagation and streaming/backpressure only if implemented and tested separately.

**Outputs, failure handling and validation:** Test timeout, disconnect and overlapping requests; don't claim current streaming support merely from the diagram.

### 06. Checkout approval boundary

![AxiomCart_Voice_Shopping_Assistant: Checkout approval boundary](docs/graphics/google-ads/06-evaluation.svg)

**Concept and architecture.** Never treat spoken intent or retrieved price as payment authorization; no Ads mutations.

**How to read it.** Read from left to right; preserve evidence and state across stages. Components: Suggested cart; Revalidate price and stock; Bind cart snapshot; Explicit approval; Checkout-like handoff.

**Step-by-step workflow:** Construct a proposed cart from grounded items, re-read authoritative stock/price, bind approval to immutable cart snapshot and proceed only with explicit approval.

**How to adapt the current repository:** Reuse existing checkout-like HITL and Saga boundary; Merchant listing context is not payment authorization or live Ads execution.

**Outputs, failure handling and validation:** Test changed price, stale approval, duplicate checkout and cancelled voice session; require reapproval after material changes.

### 07. Grounding decision table

![AxiomCart_Voice_Shopping_Assistant: Grounding decision table](docs/graphics/google-ads/07-use-case.svg)

**Concept and architecture.** Separate ranking from authoritative inventory and policy verification.

**How to read it.** Compare the individual criteria; cells are not numerical measurements. Components: Catalog relevance; Stock freshness; Compatibility proof; Policy citation; Price verification; Abstain if unknown.

**Step-by-step workflow:** For each recommendation check catalog relevance, explicit compatibility, current availability, price provenance and policy citation before answer generation.

**How to adapt the current repository:** Reuse Product and Support outputs; add structured verification fields and evaluator gate as a proposed enhancement rather than assume an existing evaluator.

**Outputs, failure handling and validation:** Return unknown attributes explicitly; verify retrieval accuracy separately from factual correctness and stock freshness.

### 08. Shopping campaign context

![AxiomCart_Voice_Shopping_Assistant: Shopping campaign context](docs/graphics/google-ads/08-cloud-deployment.svg)

**Concept and architecture.** Read-only Ads context is a proposed extension; no ads targeting or purchase actions.

**How to read it.** Nodes are domain entities and links are proposed associations or dependencies. Components: Merchant product; Shopping listing; Campaign metadata; Store variant; Inventory service.

**Step-by-step workflow:** Associate merchant product IDs with read-only Shopping campaign/product-group metadata through explicit resource mapping; retain store variant and inventory linkage.

**How to adapt the current repository:** Add a separate Ads metadata adapter; avoid letting campaign association affect truthful compatibility or inventory facts.

**Outputs, failure handling and validation:** Test missing listing link, mismatched region and unavailable Ads scope; no campaign or bidding mutations.

### 09. Spoken product example

![AxiomCart_Voice_Shopping_Assistant: Spoken product example](docs/graphics/google-ads/09-domain-controls.svg)

**Concept and architecture.** Only recommend accessories supported by catalog facts; ask when camera model is ambiguous.

**How to read it.** Read from left to right; preserve evidence and state across stages. Components: Find compatible lens; Transcribe query; Retrieve camera model; Check compatibility; Speak recommendation.

**Step-by-step workflow:** For 'which lens fits my camera?', transcribe and resolve exact camera model, retrieve candidate lenses, check mount/compatibility fact, compare inventory, speak cited recommendation.

**How to adapt the current repository:** Reuse voice router and Product Agent; proposed relationship traversal supplies explicit mount-to-lens evidence alongside RAG.

**Outputs, failure handling and validation:** If camera model or compatibility is unknown, clarify or abstain; no unsupported purchase recommendation.

### 10. Voice and RAG evaluation

![AxiomCart_Voice_Shopping_Assistant: Voice and RAG evaluation](docs/graphics/google-ads/10-domain-validation.svg)

**Concept and architecture.** Use synthetic speech and catalog fixtures; no measured service-level results claimed.

**How to read it.** Compare the individual criteria; cells are not numerical measurements. Components: Speech intent accuracy; Catalog retrieval recall; Mixed-query join; Stock freshness; Approval safety; Latency.

**Step-by-step workflow:** Create synthetic voice prompts, catalog variants, policy questions and mixed intents. Script provider responses and replay checkpointed workflow; verify approval is required.

**How to adapt the current repository:** Extend test fixtures with mock Merchant responses and typed graph compatibility cases. Benchmark speech, retrieval and response latency independently.

**Outputs, failure handling and validation:** Track intent accuracy, product recall, evidence correctness, approval safety and timeout behavior; no measured Google service SLA.

## Meta / Facebook engineering — repository-specific visual gallery

**Voice shopping with Meta business catalog and handoff.** Reuse LangGraph product/support specialists, catalog RAG, voice adapters, checkpointing and checkout-like approval. Add approved Meta catalog read and optional business messaging draft as proposed interfaces.

Independent proposed adaptations; no live Meta integration, official affiliation, internal architecture or measured outcomes claimed. Validate API version, app review, permissions and platform terms before implementing.

### 01. Voice-to-catalog request

![AxiomCart_Voice_Shopping_Assistant: Voice-to-catalog request](docs/graphics/meta-facebook/01-voice-to-catalog-request.svg)

**Concept and step-by-step workflow:** Transcribe voice, resolve exact product variant, retrieve candidates and verify catalog facts before speech synthesis.

**Diagram reading guide:** Spoken question → Speech transcription → Product intent → Catalog evidence → Spoken answer. Arrows indicate proposed processing or dependency relationships, not proof of causality.

**How to adapt the current repository:** Reuse current voice adapters and Product Agent; add approved Meta business catalog ingestion under retrieval.

**Expected outputs, failure handling and validation:** Ask when transcription/model ambiguous; never invent stock or product fit.

### 02. Catalog compatibility relations

![AxiomCart_Voice_Shopping_Assistant: Catalog compatibility relations](docs/graphics/meta-facebook/02-catalog-compatibility-relations.svg)

**Concept and step-by-step workflow:** Use explicit product-to-accessory compatibility facts to verify candidate suggestions; store listing mapping separately from authoritative stock.

**Diagram reading guide:** Retailer SKU → Catalog listing; Retailer SKU → Variant; Retailer SKU → Accessory; Accessory → Specification; Variant → Inventory evidence. Arrows indicate proposed processing or dependency relationships, not proof of causality.

**How to adapt the current repository:** Add typed relationship projection alongside current vector RAG; map permitted Meta catalog item IDs to store SKUs.

**Expected outputs, failure handling and validation:** Reject unknown compatibility and stale inventory; semantic similarity is not proof.

### 03. Product and support synchronization

![AxiomCart_Voice_Shopping_Assistant: Product and support synchronization](docs/graphics/meta-facebook/03-product-and-support-synchronization.svg)

**Concept and step-by-step workflow:** Route catalog and policy tasks independently and wait for both outputs; preserve distinct evidence before synthesis.

**Diagram reading guide:** Mixed voice query → Product agent; Mixed voice query → Support agent; Product agent → Grounded synthesis; Support agent → Grounded synthesis. Arrows indicate proposed processing or dependency relationships, not proof of causality.

**How to adapt the current repository:** Reuse existing StateGraph routing and synthesizer; ensure barrier for new catalog adapter results.

**Expected outputs, failure handling and validation:** Slow branch or missing policy cannot produce unsupported complete answer.

### 04. Retailer catalog sync

![AxiomCart_Voice_Shopping_Assistant: Retailer catalog sync](docs/graphics/meta-facebook/04-retailer-catalog-sync.svg)

**Concept and step-by-step workflow:** Read approved catalog metadata, reconcile item and variant identifiers, currency, region and update timestamp with store inventory.

**Diagram reading guide:** Approved Meta catalog → Store SKU mapping → Normalize variant fields → Validate inventory → Promote retrieval snapshot. Arrows indicate proposed processing or dependency relationships, not proof of causality.

**How to adapt the current repository:** Add read adapter and staged index import; retailer is authority for checkout price and stock.

**Expected outputs, failure handling and validation:** Reject conflicting SKU and partial imports; catalog listing is not a transaction guarantee.

### 05. Voice-to-business handoff

![AxiomCart_Voice_Shopping_Assistant: Voice-to-business handoff](docs/graphics/meta-facebook/05-voice-to-business-handoff.svg)

**Concept and step-by-step workflow:** If user wants contact, show exact retailer account and drafted message, obtain explicit confirmation, and hand off through approved business channel only.

**Diagram reading guide:** Voice inquiry → Resolve chosen retailer → Prepare draft → Confirm recipient and text → Manual or approved handoff. Arrows indicate proposed processing or dependency relationships, not proof of causality.

**How to adapt the current repository:** Reuse approval and provider abstractions; add draft-only WhatsApp/Messenger business adapter, not personal account access.

**Expected outputs, failure handling and validation:** No unrequested messages or duplicate sends; changed content needs new approval.

### 06. Checkout and inventory boundary

![AxiomCart_Voice_Shopping_Assistant: Checkout and inventory boundary](docs/graphics/meta-facebook/06-checkout-and-inventory-boundary.svg)

**Concept and step-by-step workflow:** Revalidate authoritative stock and price before binding user decision to exact cart; order initiation remains separate from product suggestion.

**Diagram reading guide:** Proposed cart → Refresh stock and price → Bind cart snapshot → Explicit approval → Order handoff. Arrows indicate proposed processing or dependency relationships, not proof of causality.

**How to adapt the current repository:** Reuse current HITL checkout-like path and idempotent provider boundary; Meta catalog does not authorize payment.

**Expected outputs, failure handling and validation:** Test changed price, duplicated callback and stale approval; no live commerce action claimed.

### 07. Voice shopping decision checks

![AxiomCart_Voice_Shopping_Assistant: Voice shopping decision checks](docs/graphics/meta-facebook/07-voice-shopping-decision-checks.svg)

**Concept and step-by-step workflow:** Check each factual and authorization dimension independently before speaking a response or preparing action.

**Diagram reading guide:** Independent dimensions: Speech intent; Variant match; Compatibility fact; Current price; Policy citation; Handoff permission. No measured values are implied.

**How to adapt the current repository:** Extend existing Product/Support result contracts with source timestamp and explicit unknowns; add proposed evaluator gate if required.

**Expected outputs, failure handling and validation:** No invented compatibility, stock or payment authority; separate retrieval and speech metrics.

### 08. Voice commerce validation

![AxiomCart_Voice_Shopping_Assistant: Voice commerce validation](docs/graphics/meta-facebook/08-voice-commerce-validation.svg)

**Concept and step-by-step workflow:** Use synthetic voice prompts and catalog/return-policy fixtures, script model/provider outputs and inspect actual action state.

**Diagram reading guide:** Independent dimensions: Transcription ambiguity; Catalog recall; Mixed branch join; Stale stock; Cancelled session; Approval replay. No measured values are implied.

**How to adapt the current repository:** Extend current tests with mock Meta catalog and business handoff, no real messages.

**Expected outputs, failure handling and validation:** Gate on correct refusal and no unintended side effects; no platform performance claim.

Official references: [Meta developer docs](https://developers.facebook.com/docs/) · [Graph API](https://developers.facebook.com/docs/graph-api/overview/) · [WhatsApp Business Platform](https://developers.facebook.com/documentation/business-messaging/whatsapp/overview).

## Amazon / AWS engineering — repository-specific visual gallery

**Amazon-style voice commerce and seller catalog grounding.** Reuse LangGraph Product/Support branches, MemorySaver, Whisper/TTS adapters and checkout approval.

These are independent adaptation designs, not claims of internal Amazon architecture, live account access, deployment or measured outcomes. Verify service region, IAM, permissions, licensing and interface compatibility before implementation.

### 01. Voice ingress and intent

![AxiomCart_Voice_Shopping_Assistant: Voice ingress and intent](docs/graphics/amazon-aws/01-voice-ingress-and-intent.svg)

**Concept and step-by-step workflow:** Transcribe speech, resolve exact item or policy intent, call correct specialist and speak verified answer. Clarify uncertain model numbers.

**Diagram reading guide:** Spoken request → Speech adapter → Typed intent → Product or support → Spoken grounded answer. Arrows show the conceptual processing order; parallel branches, alternative paths and checks follow the workflow explanation.

**How to adapt the current repository:** Keep Whisper/OpenAI TTS baseline; add Amazon Transcribe/Polly provider adapters with latency and language tests.

**Expected outputs, failure handling and validation:** No fabricated transcript or policy; timeout returns safe partial result.

### 02. Product compatibility path

![AxiomCart_Voice_Shopping_Assistant: Product compatibility path](docs/graphics/amazon-aws/02-product-compatibility-path.svg)

**Concept and step-by-step workflow:** Resolve exact product variant, retrieve candidates and verify compatibility through explicit attributes/edges rather than embedding similarity.

**Diagram reading guide:** Retailer product → Mapped ASIN variant → Specification evidence → Accessory relationship → Verified recommendation. Arrows show the conceptual processing order; parallel branches, alternative paths and checks follow the workflow explanation.

**How to adapt the current repository:** Extend catalog RAG with typed graph and approved SP-API catalog read adapter; retailer inventory remains authoritative.

**Expected outputs, failure handling and validation:** Reject unknown or incompatible fit; no assumed all-Amazon catalog access.

### 03. Parallel product and policy fan-in

![AxiomCart_Voice_Shopping_Assistant: Parallel product and policy fan-in](docs/graphics/amazon-aws/03-parallel-product-and-policy-fan-in.svg)

**Concept and step-by-step workflow:** Dispatch independent specialists, wait for both required outputs, keep citations separate and synthesize only supported claims.

**Diagram reading guide:** Mixed shopping request → Product RAG → Support policy RAG → Synthesis barrier → Cited response. Arrows show the conceptual processing order; parallel branches, alternative paths and checks follow the workflow explanation.

**How to adapt the current repository:** Reuse native StateGraph orchestrator and synthesizer; explicit join for new catalog retrieval branch, optional Bedrock model adapter.

**Expected outputs, failure handling and validation:** Test slow support branch and missing policy; no unsupported complete answer.

### 04. Cart approval and stock refresh

![AxiomCart_Voice_Shopping_Assistant: Cart approval and stock refresh](docs/graphics/amazon-aws/04-cart-approval-and-stock-refresh.svg)

**Concept and step-by-step workflow:** Re-read stock and price before approval; display items and total, bind decision to exact cart and revalidate on resume.

**Diagram reading guide:** Proposed cart → Read current retailer price → Bind exact cart → Human approval → Manual checkout. Arrows show the conceptual processing order; parallel branches, alternative paths and checks follow the workflow explanation.

**How to adapt the current repository:** Reuse checkout-like HITL and MemorySaver; SP-API catalog read is not buyer purchase authorization, keep actual checkout disabled unless implemented.

**Expected outputs, failure handling and validation:** Changed price invalidates approval; replay cannot create duplicate order.

### 05. Voice session reliability

![AxiomCart_Voice_Shopping_Assistant: Voice session reliability](docs/graphics/amazon-aws/05-voice-session-reliability.svg)

**Concept and step-by-step workflow:** Record session and deadline, cancel superseded requests, retry only safe reads and resume from scoped checkpoint.

**Diagram reading guide:** Thread identity → Checkpoint → Provider timeout → Resume or clarify → Final audio. Arrows show the conceptual processing order; parallel branches, alternative paths and checks follow the workflow explanation.

**How to adapt the current repository:** Reuse provider adapters and graph state; deploy optionally on AgentCore Runtime with durable store replacing local MemorySaver only after tests.

**Expected outputs, failure handling and validation:** Test disconnect and stale speech response; no unsupported cloud SLA.

### 06. Shopping agent evaluation

![AxiomCart_Voice_Shopping_Assistant: Shopping agent evaluation](docs/graphics/amazon-aws/06-shopping-agent-evaluation.svg)

**Concept and step-by-step workflow:** Script voice and catalog responses, score intent, exact variant, evidence and side effects independently.

**Diagram reading guide:** Synthetic voice prompts → Variant correctness → Policy grounding → Approval integrity → Release report. Arrows show the conceptual processing order; parallel branches, alternative paths and checks follow the workflow explanation.

**How to adapt the current repository:** Extend existing fixtures with mock Amazon seller catalog and Transcribe/Polly, export redacted spans to CloudWatch.

**Expected outputs, failure handling and validation:** No live orders or actual Amazon account integration.

References: [Bedrock AgentCore](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/) · [Nova Act](https://docs.aws.amazon.com/nova-act/latest/userguide/what-is-nova-act.html) · [Selling Partner API](https://developer-docs.amazon.com/sp-api/docs/what-is-the-selling-partner-api).
