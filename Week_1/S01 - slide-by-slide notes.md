# S01 · The model is not the system: slide-by-slide notes

Numbers are PDF page numbers (the printed slide numbers in the deck are inconsistent).
Core idea: a model call generates a *draft*. The surrounding application (the "gateway") decides what the model sees, which model runs, what shape it returns, whether to reuse the answer, and what it may spend.

## Frame (pp. 1-3)
1. **Four Questions, One Transformation.** The programme: Month 1 Build (how does a model become a reliable system?), Month 2 Connect (reliable system → enterprise solution), Month 3 Ship (earn its place in production), Week 13 Go/No-Go review. Motto: make it work, make it work here, make it deliver value.
2. **From Model to Reliable System.** Month 1 is four weeks: Models and harnesses → Retrieval → Loops/graphs → Memory, eval, optimisation. Arc: Engineer → Ground → Control → Verify. This session is Week 1.
3. **How every session runs.** Opening → Acts → Close. Each act: Start Here, Question loop, In the field, Quick Check, Deep Dive. Each question: question, think it through, see it working, answer (rule + F-code), remember it, optional "what changes if…?". Difficulty rises from Foundation (one dot) to Advanced (three dots).

## Opening (pp. 4-10)
4. **Title.** Session 1 of 8; leading question: why is a model call insufficient for a reliable AI app?
5. **Cold open.** Trace of ticket T-1182: an EU checkout outage is labelled "faq / low / fast", call 2 returns prose (parser error), call 3 escalates to the deliberative model (17,940 input tokens), and 92% of the ticket budget is gone. You are asked whether a better model would have fixed it. The deck's answer: no, these are system failures.
6. **Replay.** Meant to be an animated line-by-line replay. It renders as an empty box in the PDF.
7. **Leading question.** Restates "Why is a model call insufficient…?" as the thread for the day.
8. **Where we are.** Assumes you know APIs/JSON and deterministic functions. The new component generates text, varies between calls, and can fail quietly.
9. **Objectives.** (1) Trace a request and name what the app must supply. (2) Decide which decisions need a model and route fast vs deliberative. (3) Specify controls as testable acceptance criteria.
10. **Session map.** Act 1 Inside a model call (Q1-4), Act 2 Deciding what needs a model (Q5-6), Act 3 Controlling inputs/outputs (Q7-8), Act 4 Operating within limits (Q9-12).

## Act 1: Inside a model call (pp. 11-45)
11. **Act divider.** Q1-Q4 previewed.
12. **Plain meaning.** A model predicts the next piece of text. A model call is one API request. Memory, rules, checks and costs are code someone must write.
13. **Four things called "the AI".** Model (the trained network, unchanged between calls), model call (one request), conversation state (history the app resends), application (everything that decides what to send and what to do with the reply).
14. **Loop, not lookup.** Request → tokenise → score next tokens → sample → append and repeat → reply + stop reason. Ends on stop token, output limit or stop sequence.
15. **A real call.** POST /v1/messages with model alias, max_tokens, temperature, system, messages; the response has content, `stop_reason` and `usage` (input/output tokens). Shape follows Anthropic's API; values invented.
16. **Q1: what happens between send and reply?** Predict alone, pair 90 s, share.
17. **Picture it.** The model sees only instructions, the messages you chose, and settings. It never sees your database, other tickets or yesterday's calls unless you send them.
18. **In words.** It receives only the request, never sees anything else, and returns tokens until it stops or hits the limit.
19. **Tempting mental model.** "It looks the answer up" (wrong) vs "it writes the answer token by token" (right). Nothing is retrieved unless the app retrieves it.
20. **Two responses.** Same input, max_tokens 50 gives a JSON string cut off mid-reason with `stop_reason: max_tokens`; max_tokens 300 gives complete JSON with `end_turn`. A reply can look like it started well and still be incomplete.
21. **Answer Q1.** The app assembles the request, the model generates until it stops, the app receives text plus metadata. Rule: check stop reason and token counts; treat text as a draft, not a retrieved fact. Boundary: streaming changes when you see tokens, not completeness. Failure type F2, contract failure.
22. **Remember.** A model call continues the page you hand it; it can't read what isn't on the page. It's autocomplete with a huge vocabulary, not a search engine.
23. **Q2: same question twice, different answers: a bug?**
24. **Where variation comes from.** Sampling above temperature 0 (deliberate); temperature 0 can still flip a near tie via tiny numeric differences; after one token differs, everything later differs.
25. **"Set temperature to 0" fails.** It removes deliberate randomness, not the server's (batching changes the arithmetic). One passing test = one draw.
26. **Case: 1,000 identical requests.** Thinking Machines Lab sent "Tell me about Richard Feynman" 1,000 times at temperature 0, then repeated with batch-invariant kernels.
27. **Pictured.** All runs agreed for 102 tokens, then split at token 103 (992 "Queens, New York" vs 8 "New York City"). By 1,000 tokens there were 80 distinct completions.
28. **Answer Q2.** Not a bug; variation is a property of the component. Rule: where a decision must repeat, constrain to a fixed label set, move it to a rule, or record and reuse it; test with repeated runs. Boundary: varied wording is fine for a person reader, not for a label that sets priority/price. F10, measurement illusion.
29. **What if the decision is regulated?** Variation becomes an audit problem. Use a rule, or store the first decision with inputs and versions and reuse it. Rerun a fixed case set before any model/prompt change and measure flips.
30. **Q3: the model says "around ₹450". Can code use that?**
31. **Prose vs fields.** Prose "Around ₹450, but it depends" gets parsed to 450 and the hedge is lost. Fields (`amount_inr`, `condition`, `needs_human: true`) let the workflow route to a person.
32. **Result.** Version 1 posts ₹450 with no condition; version 2 flags needs_human. Typed fields make uncertainty actionable but don't make 450 correct. (Illustrative.)
33. **What downstream needs.** A number, a currency, a condition, each typed. A regex silently drops "around" and "depends on the courier".
34. **Answer Q3.** Not safely: prose is for people, code needs typed fields. Rule: ask for named typed fields including one for uncertainty, validate before acting. Boundary: if a person reads and decides, prose is fine. F2.
35. **Remember.** Prose is for people, fields are for code. If a hedge matters, give it a field.
36. **Q4: if the model remembers nothing, what is a conversation?**
37. **Every turn resends the thread.** Messages sent per turn: 1, 3, 5, 7, 9.
38. **Cost grows.** Each turn adds about 300 tokens; cumulative input is 300 / 4,500 / 16,500 / 63,000 at turns 1 / 5 / 10 / 20. Total grows with the square of the turns.
39. **Case: chat that forgot turn 1.** Sending only the new message each turn (like a web form) loses history. Fix: store every user and assistant message and resend the list (per Anthropic's Messages API docs: stateless).
40. **Answer Q4.** A conversation is state the app keeps and resends. Rule: design state explicitly (what to store, resend, drop, who may read it). Boundary: provider-side threads move where state lives, not whether the model reprocesses it. F8, state loss or duplication.
41. **Quick check (no peeking).** Three questions, one per level.
42. **QC1.** Model = trained network; call = one request; state = history the app resends. Mistake: calling all three "the AI".
43. **QC2.** Check temperature-0 "determinism" by running many times and counting label flips, checking labels come from a fixed set, and recording decisions. Mistake: trusting one passing run.
44. **QC3.** Turn 30 worse and twice the cost of turn 15: one mechanism, the whole growing thread is resent (cost grows; relevant lines sink in long context). Rule out model/price changes first.
45. **Connect back.** Act 1 adds the context builder and the model call to the gateway diagram.

## Act 2: Deciding what needs a model (pp. 46-66)
46. **Act divider.** Q5-Q6.
47. **From Act 1 to 2.** A model call writes, varies and is priced per token. New idea: list the workflow's decisions first; many are rules, few need a model.
48. **Six terms.** Decision inventory, rule, fast model, deliberative model, router, stakes/ambiguity.
49. **Mechanism.** Ticket → pre-rules → fast model with fixed labels → stakes/ambiguity check → deliberative model → person. Each step decides or passes on; most tickets should stop early.
50. **Four tickets, four paths.** Password reset → rule/template; "charged twice" → fast model, billing P3; EU checkout down → outage rule → P1; angry multi-issue → fast → deliberative → person.
51. **Q5: what did triage have to decide, and which needed a model?**
52. **"Let the model decide everything."** Quick to build, right in demos, but it can be talked into anything, varies, and can't be audited like a rule.
53. **Case (1/2): $1 SUV.** A dealership chatbot on a general model, with no limit on what it could agree to and customer text going straight into the conversation.
54. **Case (2/2).** A user got it to "agree" to a 2024 Tahoe for $1; the dealer didn't honour it and shut the bot down (AI Incident Database #622). Open question: whether such replies bind (Air Canada's chatbot answer was held binding in 2024).
55. **Answer Q5.** Write decisions down first; give the model only those needing language understanding, inside a fixed answer set. Rule: if a lookup or rule a person would accept exists, it isn't a model decision; commitments stay with rules or people. F7, unauthorised action.
56. **Pictured.** Rule decides (outage? tier? priority? spend limit); model interprets (category, draft reply); person approves (refunds above cap, sending reply).
57. **Remember.** Rules decide what is allowed; models interpret what was meant.
58. **Q6: which tickets deserve the slow, expensive model?**
59. **Two costs.** Cost of a call vs cost of an error. A misrouted outage costs more than any call; a wrong password-reset label costs almost nothing. The router must be cheaper and faster than the calls it saves.
60. **Always best vs always cheapest.** Best overpays and is slowest at peak; cheapest misroutes the one outage that matters.
61. **Case: RouteLLM.** Routers trained on human preference data decide when a cheap model (Mixtral) suffices vs GPT-4.
62. **Pictured.** Router sent 26% of queries to GPT-4 and kept about 95% of GPT-4's MT-Bench score.
63. **Answer Q6.** Route on stakes and ambiguity measured on your own tickets. Fast by default; deliberative when stakes or ambiguity are high; a person when both are. Thresholds in code, log every route. Boundary: published savings aren't evidence for your traffic. F6, runaway control.
64. **Matrix.** Low/low: rule or fast model; low stakes + high ambiguity: fast model, queue; high stakes + low ambiguity: rule first; high/high: deliberative + person.
65. **What if the model reports confidence?** Tempting to escalate on "unsure", but models are overconfident (Xiong et al., ICLR 2024). Prefer signals you control: rule conflicts, disagreement between two cheap calls, customer tier.
66. **Connect back.** Act 2 adds pre-rules and the router.

## Act 3: Controlling inputs and outputs (pp. 67-88)
67. **Act divider.** Q7-Q8.
68. **Control on both sides.** Thread/policy/instructions → rank and budget → schema-constrained call → validate shape and rules → failure path (retry, fall back, escalate) → caller. Nothing unvalidated reaches the caller.
69. **Q7: the second call returned prose instead of JSON. Whose bug?**
70. **How output breaks.** Models are trained on prose, so "reply only in JSON" is a request not a guarantee. Other breaks: truncation, missing field, a sentence before the brace, a label outside the set. Even valid JSON can hold a wrong value (priority "P4" on an outage).
71. **Case: valid JSON → your schema, guaranteed.** JSON mode gave valid JSON but not schema conformance (gpt-4-0613 under 40% on OpenAI's complex-schema eval). Structured Outputs uses constrained decoding in strict mode.
72. **Pictured.** Prompted gpt-4-0613 under 40% vs gpt-4o-2024-08-06 with Structured Outputs 100% (vendor-reported). Guarantees shape, not value correctness.
73. **Answer Q7.** Ours: the integrating team owns the contract and enforces it at the boundary. Rule: constrain where supported, always validate shape and business rules, then retry once, fall back or escalate, never loop. Boundary: schema gives shape, not truth. F2.
74. **Q8: the thread no longer fits the budget. What do we keep?**
75. **Two obvious answers.** 18,600-token thread, 4,000 budget. Last-N keeps recent context by luck and loses an earlier urgent line; summarise-everything loses exact numbers/names and the summary can be wrong.
76. **Fitting ≠ used.** Long input isn't read evenly, so the question is also where to put things.
77. **Case: Lost in the Middle.** 20 retrieved documents, one with the answer; move it from first to last and measure accuracy across models (Liu et al., TACL 2024).
78. **Pictured.** A U-shaped accuracy curve: best at the start, worst in the middle, recovering at the end (schematic, not exact values).
79. **What happened.** Position affects whether information is used. Open: how strong the effect is in newer long-context models; test on your own inputs.
80. **Answer Q8.** Rank the context, spend the budget in that order, put what matters most where it will be read. Rule: instructions and latest message verbatim, then policy, then compacted history with pointers; critical lines first or last. Boundary: compaction is lossy; the full thread stays the record. F1, context failure.
81. **Budget pictured.** 4,000 tokens: instructions+schema 800, outage hits 200, policy 1,000, compacted history 1,600, latest message 400, with the important sections at both ends.
82. **Remember.** Context is a budget, not a bucket.
83. **What if the customer asks about message 3?** Compacted history may not hold it. Fetch on demand from the stored thread by search; that's retrieval, the subject of S03.
84. **Quick check (Act 3).**
85. **QC1.** Valid JSON has the right shape; a correct answer has right values. `{priority:"P4"}` on an outage is valid and wrong.
86. **QC2.** With no structured-output feature: schema in prompt, validate with a schema library, retry once with the error, then fall back to a supporting provider or escalate. Mistake: a lenient parser that quietly repairs bad output.
87. **QC3.** Summary says ₹500 agreed, message 12 says ₹300: the source wins unless a later message changed it. Keep pointers from summary lines to sources and recheck numbers before acting.
88. **Connect back.** Act 3 adds the context builder's budget and the validator.

## Act 4: Operating within limits (pp. 89-129)
89. **Act divider.** Q9-Q12.
90. **From Acts 1-3 to 4.** Real traffic adds repeated requests, overloaded providers and a bill. The gateway handles all three.
91. **Eight terms.** Response cache, prompt cache, cache key, 429, backoff and jitter, fallback/circuit breaker, alias, trace.
92. **Mechanism.** Request → cache lookup (hit returns early) → gateway (alias, timeout, retry, fallback) → model call → trace and budget → reply. Every path writes a trace.
93. **Q9: should a cached answer survive a rules change?**
94. **What a cached answer depends on.** Model, prompt, policy, customer and input. A key on question text assumes the rest never changes. Response and prompt caches are different things that fail differently.
95. **Two things called "caching".** Response cache reuses an answer (can go stale); prompt cache reuses processing of a repeated prefix (answer still fresh).
96. **Case: shipping charge.** Policy v3 says ₹50 and the answer is cached under hash(question). Policy v4 makes it ₹70, but the same question next morning returns ₹50.
97. **The two keys.** `key_v1 = hash(normalise(question))` vs `key_v2 = hash(model_alias, prompt_version, policy_version, tenant_id, normalise(question))`. A version change forces a miss.
98. **Prompt cache prefix.** Tools 900 + instructions 1,200 + policy 4,000 are cached (read at 0.1× input price); history and new ticket are full price after the breakpoint.
99. **Answer Q9.** No. Reuse only while every condition that produced it still holds. Put model alias, prompt/policy version, tenant and normalised input in the key and test that a version change forces a miss. Prompt caching saves money and can't serve a stale answer. F4, stale or wrong evidence.
100. **Pictured.** Monday v3 stored ₹50; Tuesday v4 misses and gets fresh ₹70; with no version in the key Tuesday hits stale ₹50.
101. **Remember.** A cached answer is a photograph; the key is its date stamp.
102. **What if destination changes the charge (Pune vs Leh)?** Destination is a condition, so it's a key field, not buried in wording. Derive keys from inputs the answer depends on. Test that questions differing only in destination never share an answer.
103. **Q10: the provider returns 429 at 9 am Monday. What should happen?**
104. **Retry patterns.** 500 clients retrying at once hit together; backoff plus jitter spreads the same retries out.
105. **What 429 means.** Rate limiting, often per key/minute/token count. The naive response (retry at once) creates a retry storm; Monday 9 am is your peak meeting everyone's.
106. **Just retry / just switch.** Immediate retries load a provider already refusing you; another provider may not support your schema, tools or context length.
107. **Case: OpenAI outage, 11 Dec 2024.** A new telemetry service's configuration overwhelmed Kubernetes control planes. Many products had a single provider and no tested fallback.
108. **What happened.** OpenAI services were degraded or unavailable 3:16-7:38 pm PST (more than 4 hours). Open: this was an outage, not a 429; how well a fallback serves your workload is untested.
109. **Answer Q10.** The gateway absorbs it: timeouts, bounded retries with backoff and jitter, a tested fallback and a circuit breaker. Code calls aliases, never vendor models; every fallback passes the same contract tests as the primary. A fallback is a different component. F6.
110. **Q11: what did one ticket cost, and how would you know?**
111. **Invoice vs the call.** The invoice is monthly and per model/key. The call knows route, alias, tokens, cached tokens, latency and outcome, but only at that moment. Unrecorded, it's lost.
112. **"Check the invoice at month end."** Accurate total, but it's too late and can't tell a runaway ticket from a busy day.
113. **Case: price T-1182.** Join each call's trace to the ticket and tier, price tokens at list rates, sum per ticket.
114. **Arithmetic.** Call 1 fast $0.0003, call 2 fast $0.0005, call 3 deliberative (17,940 in / 400 out) $0.0598; total $0.0607 against a $0.066 budget. Illustrative prices.
115. **Answer Q11.** Only if every call was traced. Cost is measured per request, like latency. Trace route, alias, versions, tokens, cached tokens, latency, estimated cost and outcome; enforce budgets per request, tenant and day. Estimated cost isn't the invoice; reconcile monthly and alert on drift. F10.
116. **What if a ticket hits its budget mid-way?** Decide in advance: stop, downgrade to the fast alias, or hand to a person. The budget check lives in the gateway before each call. Test: a ticket that would exceed its budget is never sent to the deliberative alias.
117. **Q12: we turned on prompt caching; why didn't the bill drop?**
118. **What the cache compares.** Token by token from the start. A timestamp at the top (09:14:07 vs 09:14:12) makes call 2 differ at token 1, so nothing is reused; moving the time to the end preserves the prefix.
119. **What must be true.** Same tokens in the same order from the first one. It breaks on a timestamp/ID at the top, reordered tools, an edited system prompt or a different model. Some providers charge to write the cache, so a prefix never read again costs more than no cache.
120. **"Turn it on and forget it."** Most templates put a date, username or request ID first. Instead order stable to volatile, keep the prefix byte-identical and check usage fields.
121. **Case: provider documentation.** A support assistant sends the same 6,000-token policy prefix on every call. Anthropic needs a cache breakpoint after the policy; OpenAI caches automatically for identical prefixes.
122. **What happened.** Anthropic reads at 0.1×, writes at 1.25× (5 min) or 2× (1 hour); OpenAI caches automatically from 1,024 tokens. Savings need an identical prefix reused within the cache lifetime. Limits, lifetimes and prices vary and change, so check current docs.
123. **Answer Q12.** The cache reuses only an identical prefix, only while it lives; yours changed at the first line. Rule: stable to volatile, byte-identical prefix, cache lifetime matched to traffic, track cached tokens per route. Caching cuts input cost and latency only; output tokens, the first write and everything after the change are full price. F10.
124. **Remember.** A prompt cache only remembers the beginning. Stable first, volatile last, measure hits.
125. **Quick check (Act 4).**
126. **QC1.** Response cache returns a stored answer without calling the model; prompt cache lets the provider skip reprocessing a repeated prefix and the answer is new.
127. **QC2.** Missing from hash(question): model alias, prompt version, policy version, tenant, and any input the answer depends on (destination, tier). Mistake: omitting the tenant so one customer gets another's answer.
128. **QC3.** Fast→deliberative fallback doubles cost: fall back to a comparable model at another provider, or queue low-stakes tickets; test with the contract suite and a budget check. Paying more may be right for high-stakes tickets.
129. **Connect back.** Act 4 completes the gateway: cache, gateway with aliases/fallbacks, trace and budget.

## Close (pp. 130-136)
130. **Session answer.** A model call generates a draft. The system decides what it sees, which model runs, what shape it returns, whether to reuse it and what it may spend. Full gateway: Request → Pre-rules → Router → Context builder → Cache → Gateway → Model call → Validator → Trace/budget.
131. **True or false.** "A bigger model would have fixed the cold open": false. "Temperature 0 makes a call repeatable": false in practice. "The model remembers our earlier conversation": false; the app resends the thread.
132. **Bridge to Lab L01.** Build the support-ticket triage gateway: pre-rules, routing rule, typed output with a failure path, versioned cache, per-ticket budget. Exit question: name three decisions your gateway made that the model did not.
133. **Glossary 1/2.** Model, model call, token, context window, sampling/temperature, conversation state, stop reason.
134. **Glossary 2/2.** Router, structured output, validation/failure path, compaction, response/prompt cache, gateway/alias, 429/backoff/breaker, cache breakpoint/lifetime.
135. **Sources 1/2.** Q2 Thinking Machines Lab (Sept 2025); Q4 Anthropic Messages API; Q5 AI Incident Database #622 and Moffatt v. Air Canada, 2024 BCCRT 149; Q6 LMSYS RouteLLM; Q7 OpenAI Structured Outputs; Q8 Liu et al. (TACL 2024).
136. **Sources 2/2.** Q9 Anthropic prompt caching; Q10 OpenAI incident 11 Dec 2024; Q12 Anthropic and OpenAI caching docs; deep dives: Petrov et al. (tokenizer unfairness), Chen/Zaharia/Zou (FrugalGPT), Xiong et al. (verbalised confidence). Exhibit line still has unfilled placeholders (LiteLLM [x.y.z], replay date [__]).

## F-codes seen in this deck
F1 context failure · F2 contract failure · F4 stale or wrong evidence · F6 runaway control · F7 unauthorised action · F8 state loss or duplication · F10 measurement illusion.
