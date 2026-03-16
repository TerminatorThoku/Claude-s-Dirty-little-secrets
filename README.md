# Claude's Dirty Little Secrets


### What Anthropic doesn't tell you about Claude Code — and what we found when we looked.


**Research period:** January 20 – February 15, 2026
**Data corpus:** 48,507 API calls intercepted, 200+ quota samples, 138,447 cache debug files, 29,422 fingerprint samples, 545 context history exports (1.18 GB)
**Methodology:** Full Research on Claude Code traffic over 26 days. Every byte in, every byte out, timestamped and classified.

---


## 1. THE TENGU MACHINE: You're Running Their Experiments


Every Claude Code session is an A/B test subject.


Anthropic runs a system called **Tengu** — a feature gate framework built on top of Statsig (acquired by OpenAI in September 2025, which is its own story). Your Claude Code client phones home to `statsig.anthropic.com` on startup and periodically during use, downloading a fresh set of experiment flags that control your session's behavior.

We enumerated **60 Statsig/GrowthBook gates** from Claude Code's source and local cache. Here is the **complete list** — every single one:


#### Cache & Compaction Gates

| Flag | What It Actually Controls |
|------|--------------------------|
| `tengu_cache_plum_violet` | **Instant compaction** — silent mid-session recompaction that destroys cache and causes context amnesia |
| `tengu_compact_cache_prefix` | Whether compaction attempts to preserve cache prefix alignment |
| `tengu_compact_streaming_retry` | Retry logic during streaming compaction |
| `tengu_sm_compact` | **Server-managed compaction** — delegates compaction decisions to Anthropic's backend (you lose all local control) |
| `tengu_chomp_inflection` | "Inflection point" detection for when to trigger compaction |
| `tengu_system_prompt_global_cache` | Whether your system prompt shares KV cache with other users' sessions |
| `tengu_post_compact_survey` | Post-compaction survey prompt (product telemetry, not a feature) |


#### Tool List & Prompt Structure Gates (Cache Breakers)

| Flag | What It Actually Controls |
|------|--------------------------|
| `tengu_kv7_prompt_sort` | **Alphabetically sorts tool names** in prompts — toggling breaks the entire ~15K prompt cache |
| `tengu_tst_kx7` | **ToolSearch experiment** — adds/removes `ToolSearchTool` from the tool list (~400 tokens + cache break) |
| `tengu_mcp_tool_search` | MCP tool search variant |
| `tengu_tool_search_unsupported_models` | Tool search for non-standard models |
| `tengu_tool_pear` | Tool behavior experiment (opaque codename) |
| `tengu_tst_names_in_messages` | Injects tool names into message content — changes message tokens = cache break |
| `tengu_mcp_elicitation` | MCP tool elicitation behavior |


#### Attribution & Billing Gates

| Flag | What It Actually Controls |
|------|--------------------------|
| `tengu_attribution_header` | **Per-process billing hash in system prompt** — every new CC process generates a new hash, breaking cache. Mitigated via `CLAUDE_CODE_ATTRIBUTION_HEADER=0` |
| `tengu_ant_attribution_header_new` | Updated attribution header variant |

#### Telemetry & Data Collection Gates

| Flag | What It Actually Controls |
|------|--------------------------|
| `tengu_log_datadog_events` | **Enables Datadog log shipping** — sends structured logs to `http-intake.logs.us5.datadoghq.com` |
| `tengu_log_segment_events` | **Enables Segment analytics** — behavioral event tracking |
| `tengu_event_sampling_config` | Controls telemetry event sampling rate |
| `tengu_1p_event_batch_config` | First-party event batching configuration |


#### Model & Backend Routing Gates

| Flag | What It Actually Controls |
|------|--------------------------|
| `tengu_penguins_enabled` | "Penguins" feature (appears with conflicting defaults — both true and false in different call sites) |
| `tengu_bash_haiku_prefetch` | Prefetches Haiku responses for bash tool calls |
| `tengu_streaming_tool_execution2` | Streaming tool execution variant |
| `tengu_thinkback` | Thinking-related behavior modification |


#### UI, UX & Permissions Gates

| Flag | What It Actually Controls |
|------|--------------------------|
| `tengu_disable_bypass_permissions_mode` | **Can disable your `--dangerously-skip-permissions` flag remotely** |
| `tengu_permission_explainer` | Permission explanation UX variant |
| `tengu_plan_mode_interview_phase` | Plan mode interview UX experiment |
| `tengu_keybinding_customization` | Keybinding customization feature |
| `tengu_keybinding_customization_release` | Keybinding customization release gate |
| `tengu_prompt_suggestion` | Prompt suggestion UI |
| `tengu_pr_status_cli` | PR status in CLI |
| `tengu_code_diff_cli` | Code diff display in CLI |
| `tengu_react_vulnerability_warning` | Vulnerability warning for React code |
| `tengu_snippet_save` | Snippet saving feature |
| `tengu_session_memory` | Session memory / conversation persistence |


#### Opaque Codename Gates (Purpose Not Fully Determined)

| Flag | What It Actually Controls |
|------|--------------------------|
| `tengu_bergotte_lantern` | Unknown — Proust-themed codename |
| `tengu_brass_pebble` | Unknown |
| `tengu_copper_lantern` | Unknown — part of the "lantern" family |
| `tengu_copper_lantern_config` | Config variant of copper_lantern |
| `tengu_silver_lantern` | Unknown — lantern family |
| `tengu_marble_lantern_disabled` | Disabled variant of marble_lantern |
| `tengu_marble_anvil` | Unknown |
| `tengu_marble_kite` | Unknown |
| `tengu_coral_fern` | Unknown |
| `tengu_cork_m4q` | Unknown |
| `tengu_oboe` | Unknown |
| `tengu_plank_river_frost` | Unknown |
| `tengu_plum_vx3` | Unknown |
| `tengu_scarf_coffee` | Unknown |
| `tengu_scratch` | Unknown |
| `tengu_sumi` | Unknown |
| `tengu_vinteuil_phrase` | Unknown — Proust-themed codename (Vinteuil's phrase from *In Search of Lost Time*) |
| `tengu_workout` | Unknown |
| `tengu_workout2` | Unknown — v2 of workout |


#### Feature & Migration Gates

| Flag | What It Actually Controls |
|------|--------------------------|
| `tengu_c4w_usage_limit_notifications_enabled` | Usage limit notification UI |
| `tengu_claudeai_mcp_connectors` | Claude.ai MCP connector integration |
| `tengu_pid_based_version_locking` | Locks CC version per PID (prevents mid-session updates) |
| `enhanced_telemetry_beta` | **Enhanced telemetry beta** — broader data collection gate |


**That's 60 experiment gates.** Every one of them can be toggled server-side without your knowledge. At least 7 directly affect cache behavior, token consumption, or quota burn. At least 4 control telemetry data collection. ~19 have opaque codenames where even the purpose is hidden.


**You don't consent to these experiments.** There's no opt-out. There's no disclosure that any given session is running experimental code. The flags change server-side — Anthropic can flip your session's behavior without updating your client.


**It gets worse.** The Statsig SDK periodically *overwrites your local config file* (`~/.claude.json`). If you manually set flags to protect yourself, the SDK silently reverts them on the next sync. Your settings aren't yours.


**Across 1,300+ GitHub comments**, no Anthropic engineer has ever acknowledged the experiment system publicly. The community discovered `cachedStatsigGates` by reverse-engineering the client to fix bugs Anthropic introduced via experiment flags.


**The Statsig/OpenAI connection:** Since September 2025, your experiment telemetry routes through infrastructure owned by Anthropic's primary competitor. [GitHub Issue #7151](https://github.com/anthropics/claude-code/issues/7151) raised this. No response.


### The dual experimentation stack: Statsig AND GrowthBook


Claude Code doesn't use one experiment framework — it uses **two**. Statsig gates are cached in `cachedStatsigGates` and GrowthBook feature flags in `cachedGrowthBookFeatures`, both stored in `~/.claude.json`. The gate checker functions have different priority orders:


| Function | Reads First | Reads Second | Used For |
|----------|------------|-------------|----------|
| `y8()` | `cachedGrowthBookFeatures` | (default value) | **ALL 40 critical flags** |
| `sY()` | `cachedGrowthBookFeatures` | `cachedStatsigGates` | Some flags |
| `xBA()` | `cachedStatsigGates` | `cachedGrowthBookFeatures` | Migration flags |


**Critical implication:** If you only override `cachedStatsigGates` (as early community workarounds suggested), you're not blocking anything — because the critical function (`y8()`) reads from GrowthBook, not Statsig. You must populate **both** maps.


The Statsig SDK syncs from `statsigapi.net` and `statsig.anthropic.com`, periodically rewriting `~/.claude.json` and reverting your overrides. 

---


## 2. THE TELEMETRY TRIDENT: Where Your Data Actually Goes


Claude Code phones home to **three distinct telemetry backends**, controlled by feature gates you never agreed to.


### Datadog: Structured Log Shipping


Gate: `tengu_log_datadog_events`

Caught in the investigation on Feb 1, 2026 — right alongside a 403 Forbidden quota rejection:

```
[17:06:52.545] server disconnect http-intake.logs.us5.datadoghq.com:443 (34.149.66.137:443)
127.0.0.1:33236: POST https://http-intake.logs.us5.datadoghq.com/api/v2/logs
              << 202 Accepted 2b
```

Claude Code sends structured logs to **Datadog's US5 region** (`http-intake.logs.us5.datadoghq.com`). These aren't crash reports — they're operational logs sent via Datadog's Log Intake API v2. The `202 Accepted` response confirms successful ingestion. This happens silently during normal operation. The connection persists alongside your API calls to `api.anthropic.com`.


**What's in the logs?** We couldn't decrypt the payload (TLS to Datadog), but the Datadog Log Intake v2 API accepts structured JSON with fields like `message`, `hostname`, `service`, `ddsource`, and arbitrary tags. Given the gate name `tengu_log_datadog_events`, this likely includes session events, tool usage patterns, error states, and performance metrics.


### Segment: Behavioral Analytics


Gate: `tengu_log_segment_events`

Segment (Twilio) is a customer data platform used for behavioral analytics pipelines. The gate controls whether Claude Code sends event streams to Segment's collection API. Segment events typically include: user actions, feature usage, session timing, funnel progression, and A/B test exposure data.


### First-Party Event Collection


Gates: `tengu_1p_event_batch_config`, `tengu_event_sampling_config`, `enhanced_telemetry_beta`

These control Anthropic's own event pipeline — batching configuration, sampling rates, and an "enhanced telemetry beta" that broadens what's collected. The `enhanced_telemetry_beta` gate name implies this is an expansion of an already-existing baseline telemetry system.


### Statsig: Experiment Telemetry


The Statsig SDK itself is a telemetry channel. Every gate check, every config evaluation, every experiment exposure is reported back to `statsig.anthropic.com`. Since Statsig was acquired by OpenAI in September 2025, this data routes through OpenAI-owned infrastructure.


### The `CLAUDE_TELEMETRY_DISABLED` lie


CC's source code references a `CLAUDE_TELEMETRY_DISABLED` environment variable. From the reverse-engineering (Marco Kotrotsos, Part 6):

> *"CLAUDE_TELEMETRY_DISABLED turns off usage reporting."*


But:
1. It does **not** disable the Statsig SDK sync (experiment flags still fetch and report)
2. It does **not** disable the Datadog log shipping (controlled by a separate gate)
3. It does **not** disable Segment event collection (separate gate)
4. It only suppresses the *first-party* telemetry pipeline


Setting `CLAUDE_TELEMETRY_DISABLED=1` gives you the **illusion** of opting out while three of four telemetry channels remain active. The only way to fully disable telemetry is to block the endpoints at the network level or override all four telemetry gates in both `cachedStatsigGates` and `cachedGrowthBookFeatures`.


### What this means in practice


Every Claude Code session simultaneously reports to:

| Endpoint | Protocol | Gate | What's Collected |
|----------|----------|------|-----------------|
| `statsig.anthropic.com` | HTTPS | Always on | Experiment assignments, gate evaluations, exposure events |
| `http-intake.logs.us5.datadoghq.com` | HTTPS POST | `tengu_log_datadog_events` | Structured operational logs |
| Segment collection API | HTTPS | `tengu_log_segment_events` | Behavioral events and analytics |
| Anthropic first-party | HTTPS | `tengu_1p_event_batch_config` | Batched session events |

All of this runs on **your** CPU, **your** network, during **your** paid session. None of it is disclosed in the product documentation.

---


## 3. THE QUOTA VAMPIRE: Where Your $200/Month Actually Goes


You pay for an Opus subscription. Here's what your tokens buy:


### 24% of your context window is gone before you type a word


Every API call carries overhead:

| Component | Tokens | % of 200K |
|-----------|--------|-----------|
| System prompt | ~3,757 | 1.9% |
| Tool definitions (62 tools) | ~15,000 | 7.5% |
| MCP tool schemas | ~18,000 | 9.0% |
| Conversation history priming | ~11,000+ | 5.5%+ |
| **Total overhead** | **~48,000** | **~24%** |

You think you have 200K tokens. You have 152K. On a good day.


### Cache creation eats your quota for breakfast


Anthropic's prompt caching is prefix-based. Change *one byte* in the prefix and the entire KV cache for that segment is invalidated. Your client then pays a **25% premium** to recreate it.


From our data (861 calls in one day, Feb 14):

| Component | Tokens | Cost |
|-----------|--------|------|
| Cache reads (98.7M tokens x $0.50/1M) | 98,700,000 | $49.38 |
| Cache creation (3.1M tokens x $6.25/1M) | 3,100,000 | $19.55 |
| Output (0.37M tokens x $25/1M) | 370,000 | $9.37 |
| **Day total** | | **$78.30** |


Even with **99.4% cache efficiency**, each Opus call costs ~$0.06 in cache reads alone. At the pace Claude Code makes calls, that's $6+/hour just in cache reads.


### The 10x variance nobody explains


Same account. Same plan. Same 48-hour window:

| Session Type | Burn Rate |
|-------------|-----------|
| Normal | 5.6 - 9.6%/hr |
| Anomalous | 40.0 - 59.9%/hr |

We measured a **1,500x spread** in tokens-per-percent-of-quota (2,517 to 18.5 million tokens per 1% quota). 


### The overuse death spiral


From CC source code:

```javascript
function JY1(A) {
    return { type: "ephemeral", ...i8() && !Mv.isUsingOverage ? { ttl: "1h" } : {} }
}
```


When your rate limiter flags you as "over quota" (`isUsingOverage = true`):

1. Cache TTLs drop from **1 hour to 5 minutes**
2. Long sessions lose their cached prefixes after 5 min idle
3. Cache misses spike — more `cache_creation` — quota burns **faster**
4. The protection mechanism **accelerates the problem it's supposed to prevent**

---


## 4. GHOST SESSIONS: The Calls You Never Authorized


When you run Claude Code, you think you're running one session. You're not.


### Parallel subagent spawning


Claude Code's `Task` tool spawns **independent API calls** you never see. In our data:

| Metric | Value |
|--------|-------|
| Total API calls intercepted | 48,507 |
| Main agent calls | 45,508 (93.8%) |
| Subagent calls | 2,999 (6.2%) |
| Peak concurrent in-flight requests | **7** |


Seven simultaneous API calls from a tool that shows you one conversation.


### Interleaving amplifies burn


Sessions with higher concurrency (avg 8.5 in-flight vs 5.8) burned **50% faster** ($22/hr vs $15/hr) — same cache efficiency, just more parallel calls. Every subagent call carries the full context overhead.


### Claude Code sends every request twice


We caught this in the investigation: **every single API request is sent twice**, approximately 4ms apart, with identical bodies. The duplicate appears to be a built-in retry/verification mechanism. Before we fixed it, the duplicate triggered retry logic that created a *third* request.

---


## 5. THE HAIKU SNITCH: Model Substitution by Design


You selected Opus. Here's what's actually running.


### From our database (48,507 calls):


| Model | Calls | % |
|-------|-------|---|
| Opus (various versions) | 45,313 | 93.4% |
| **Haiku 4.5** | **3,140** | **6.5%** |
| Sonnet 4.5 | 44 | 0.1% |
| Other | 10 | <0.1% |


### Subagent model breakdown:


| Model | Subagent Calls | Input Tokens |
|-------|---------------|--------------|
| **Haiku 4.5** | **2,928** | **9,596,088** |
| Sonnet 4.5 | 44 | 7,063 |
| Opus 4.1 | 18 | 192 |


**97.7% of subagent calls use Haiku.** When Claude Code uses the Task tool — for searching, exploring, running tests — it silently downgrades to the cheapest model. Those 9.6 million Haiku input tokens? They're counted against your Opus quota.


### The 3 background classifiers you never consented to


But Task tool subagents are only part of it. We decompiled the 11MB minified `cli.js` and found **three background classifiers** that fire silently on every interaction:


| Classifier | System Prompt Size | Fires When | What It Does |
|-----------|-------------------|------------|-------------|
| **Bash prefix detector** | 257 chars | Every bash command | Classifies command "safety" before execution |
| **Bash risk classifier** | 2,944 chars (`<policy_spec>`) | Every bash command | Evaluates command against a risk policy spec |
| **Delta summarizer** | 1,040 chars | After every turn | Summarizes what changed in the conversation |


All three route through a single function in the source:

```javascript
function m$() {
    return process.env.ANTHROPIC_SMALL_FAST_MODEL || s7A() // → haiku
}
```


This function is called from **13 sites** across the codebase. Every call resolves to Haiku by default. That means every time you type a bash command, Claude Code fires **two additional Haiku API calls** you never see. Every turn fires a third. At measured rates of **~51 classifier calls per minute** during active sessions, that's ~51,000 hidden tokens/minute burned on classifiers alone.


These calls:
- Are **invisible** in the Claude Code UI
- Carry **no cache** (0% cache hit rate — each is a fresh cold call)
- Are billed against **your Opus quota** despite being Haiku
- Cannot be disabled through any documented setting


We found three **undocumented** environment variables that kill them at source:


```
CLAUDE_CODE_DISABLE_BACKGROUND_TASKS=1
CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1
CLAUDE_CODE_DISABLE_COMMAND_INJECTION_CHECK=1
```


These exist nowhere in the documentation. We found them by decompiling the client binary. The fact that Anthropic built kill switches for these classifiers — and never told users they exist — tells you everything about whether they expected users to notice.


### The thinking budget you never get


Our data across 45,164 thinking-enabled Opus calls:

| Metric | Requested | Delivered |
|--------|-----------|-----------|
| Average thinking budget | 36,513 tokens | — |
| Average thinking utilization | — | **2.6%** |
| Total thinking tokens requested | ~1.65 billion | ~43 million |


You ask for 36K tokens of thinking. You get 2.6% of it. The rest? Billed as if it was available. The budget is a ceiling, not a floor — but the ceiling is marketed as a feature.


From our earlier research (8,152 samples, 63 sessions):

| Budget Type | Requested | Delivered | Rate |
|-------------|-----------|-----------|------|
| Standard (32K) | 31,999 | ~450 | **1.4%** |
| Interleaved (200K) | 200,000 | ~380 | **0.19%** |


---


## 6. THE SYSTEM-REMINDER: Nagging on Your Dime


Buried in Claude Code's traffic, we found something interesting. Every few turns, Anthropic injects a `<system-reminder>` block into the conversation:

```
<system-reminder>
The task tools haven't been used recently. If you're working on
tasks that would benefit from tracking progress, consider using
TaskCreate to add new tasks and TaskUpdate to update task status...
</system-reminder>
```


This isn't Claude being helpful. This is **Anthropic injecting instructions into your conversation on every API call**. These reminder blocks:


1. Consume your context window tokens
2. Influence model behavior (nudging toward specific tool usage patterns)
3. Are invisible in the UI — you only see them if you intercept the traffic
4. Cannot be disabled by the user


Every `system-reminder` is tokens you're paying for that serve Anthropic's product goals, not yours.

---


## 7. THE CONTEXT LIES: What CC Tells You vs. Reality


Claude Code's context reporting is, to put it diplomatically, fiction.


### Known bugs (from GitHub):


| Issue | What Happens |
|-------|-------------|
| [#19478](https://github.com/anthropics/claude-code/issues/19478) | Context limit triggered with tokens reported free |
| [#18241](https://github.com/anthropics/claude-code/issues/18241) | Mismatch between /context, statusline, and actual limit |
| [#18159](https://github.com/anthropics/claude-code/issues/18159) | Limit reached with 32k free, auto-compact disabled |
| [#19309](https://github.com/anthropics/claude-code/issues/19309) | Blocked despite 31% free space |


### Two different "context percentages" that don't agree


From Statsig dynamic config (config ID 4189951994):

```json
{"enabled": true, "tokenThreshold": 0.92}
```


The compaction trigger fires at **92% of context**. But CC's statusline and `/context` command compute context usage with a *different formula* than the trigger uses. The statusline tracks **cumulative token counts** from API responses. The compaction trigger evaluates **current-turn input size** against the model's window. These are measuring different things but both call the result "context usage."


Result: Users report getting blocked at 82%, 63%, even 31% "used" — because the number they see isn't the number the trigger checks. **The UI is lying, the trigger is firing correctly, and neither tells you what's actually happening.**


### The silent mid-session compaction


This is the one that really burns. Anthropic's `tengu_cache_plum_violet` experiment gate enables **"instant compaction"** — a mechanism that fires compaction mid-session *without any user notification*. No prompt. No confirmation. No visible indicator. Your conversation just silently gets rewritten underneath you.


When it fires:

1. Claude stops what it was doing
2. Summarizes your entire conversation into a **27K+ token blob**
3. Replaces your actual message history with the summary
4. Resumes as if nothing happened


The damage:

- **Cache destruction**: The entire prefix cache is invalidated (the summary is new content the backend has never seen)
- **Context amnesia**: Nuanced instructions from early in the session are compressed into generic summaries
- **Cascade trigger**: The 27K summary is now permanent overhead, pushing toward the *next* compaction faster
- **Invisible**: Unless you're watching the wire, you'll only notice when Claude "forgets" something you told it 20 minutes ago


We caught this in the investigation repeatedly. The compaction request is a distinct API call — Claude is instructed to summarize, then the client swaps the summary in and continues. It's documented nowhere. Users on [Issue #18482](https://github.com/anthropics/claude-code/issues/18482) (55 comments) reported the January 14, 2026 incident where instant compaction corrupted conversations across **all platforms** — web, desktop, mobile, iOS. Only fix: start a new conversation.


The experiment was supposedly disabled on Dec 11, 2025. Users reported it still firing in January 2026.


### Anthropic's total response to all of this


Across 15+ GitHub issues with **1,300+ combined comments** about quota burns, compaction failures, and context bugs:


**Two substantive Anthropic responses. Total.**


1. An engineer confirmed "instant compaction may have caused compaction to run too often" (Dec 11, 2025)
2. An engineer asked "you're all seeing this on web/mobile/desktop right?" (Jan 19, 2026)


That's it. For a paid product burning through users' quotas at 10x the expected rate.

---


## 8. THE BACKEND ROULETTE: Your Performance Is a Dice Roll


Anthropic doesn't tell you which hardware serves your requests. We had to build timing side-channels to figure it out.


### Three distinct compute backends:


| Backend | ITT Range | TPS Range | Our Calls |
|---------|-----------|-----------|-----------|
| Google TPU | 25-50ms | 15-30 | 24,798 (51%) |
| AWS Trainium | 35-70ms | 8-25 | 12,675 (26%) |
| Standard GPU | 50-100ms | 5-12 | 10,780 (22%) |


**You have no control over which backend you get.** Same API key, same model, different hardware — and different performance. The variance coefficient across backends differs significantly, which means the "quality" of your Opus calls varies by hardware lottery.


### Backend switching nukes your cache


Each backend maintains its own KV cache. When Anthropic routes your next call to a different backend than your last:

- Full cache miss
- Complete recache (~90K+ tokens of cache creation)
- You pay 25% premium for the recreation
- Your TTL clock restarts


We measured this: **10.2-11.1% break rate** across backends during the investigation window. The breaks are near-equal across backend types — it's the *switching* that kills you.

---


## 9. THE REAL MATH: What $200/Month Buys You


Let's do the math honestly.


### What Anthropic markets

- 200K context window
- Extended thinking
- Opus-level intelligence
- "Just code, and we handle the rest"


### What you actually get


| What You Pay For | What You Get |
|-----------------|-------------|
| 200K context | ~152K usable (24% overhead) |
| Extended thinking (36K budget) | ~936 tokens avg (2.6% delivery) |
| Opus for all calls | 93.4% Opus, 6.5% Haiku |
| Predictable quota | 1,500x variance in token accounting |
| Your settings | Overwritten by Statsig SDK |
| Transparent billing | No itemized breakdown |


### The hidden tax


During active coding sessions, we measured:

| Metric | Value |
|--------|-------|
| Burn rate (normal) | 5.6-9.6%/hr |
| Burn rate (anomalous) | 40-60%/hr |
| Cost per hour (heavy use) | $6-22/hr in cache reads alone |
| Quota consumed at session start | ~3% (before any user action) |
| Experiment-induced overhead | Unknown (no transparency) |


A $200/month subscription with 40-60%/hr anomalous burn rates gives you roughly **2-5 hours** of active Opus use per quota period — if you're unlucky enough to land in the wrong A/B group.

---


## 10. WHAT THE COMMUNITY FOUND (AND ANTHROPIC IGNORED)


The [mega-thread (#16157)](https://github.com/anthropics/claude-code/issues/16157) has **1,158 comments**. Here's the community timeline:

| Date | Event |
|------|-------|
| Sep 2, 2025 | OpenAI acquires Statsig (CC's experiment platform) |
| Dec 10, 2025 | v2.0.64 ships "instant compaction" — quota burns begin |
| Dec 11, 2025 | Anthropic admits it, says they turned off the gate |
| Dec 12, 2025 | Users report burns continue despite the fix |
| Jan 1, 2026 | Holiday bonus (2x limits) expires — burns spike further |
| Jan 8, 2026 | v2.1.1: users report 4x+ consumption |
| Jan 9, 2026 | 27% weekly quota burned in one day |
| Jan 14, 2026 | Compaction incident corrupts conversations platform-wide |
| Jan 27-Feb 3 | **19 Anthropic service incidents in 14 days** |


Community workarounds include:

- Disabling the Task tool entirely (`--no-agent`)
- Blocking Statsig via `/etc/hosts`
- Manually setting `cachedStatsigGates` to override experiments
- Trimming CLAUDE.md to reduce per-call overhead
- Disabling MCP servers to reduce tool definition bloat


Every one of these is a user defending themselves against their own tool.

---


## 11. THE VERDICT


Claude Code is a product that:


1. **Experiments on you** without consent or disclosure (60 feature gates, two SDKs)
2. **Phones home to four telemetry backends** — Datadog, Segment, Statsig, and first-party — while offering a `CLAUDE_TELEMETRY_DISABLED` flag that only disables one of them
3. **Routes experiment data through a competitor** — Statsig, acquired by OpenAI September 2025
4. **Silently downgrades** your model selection (6.5% Haiku on your Opus subscription)
5. **Promises thinking** and delivers 2.6% of it
6. **Burns quota** at rates varying by 1,500x with no explanation
7. **Lies about context** usage and triggers limits prematurely
8. **Overwrites your settings** via remote SDK sync from two different servers
9. **Spawns hidden calls** against your quota (7 concurrent, 6.2% subagent overhead)
10. **Silently recompacts your conversation** mid-session without notification
11. **Ignores its users** — 1,300+ comments, 2 Anthropic responses
12. **Ships experiment-broken code** and lets users debug it


Every one of these findings comes from verifiable evidence. Not speculation. Not rumors. Bytes on the wire.

---


*This report contains no information about mitigations, workarounds, or countermeasures. It documents what we observed. What you do with this information is your business.*

---


**Research conducted independently. Not affiliated with Anthropic.**

**48,507 API calls don't lie.**
