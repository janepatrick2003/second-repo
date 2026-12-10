# Day 4 — Session Delivery Plan: Tool Calling & MCP (Live Demos)

> **Deck:** `Day 4 — Tool Calling & MCP.pptx` (25 slides) · **Labs:** `day 4/day04_tool_calling_mcp/labs/` · **Models:** `qwen2.5:3b` (Labs 1, 2, 4), `phi3.5` (Lab 3), `nomic-embed-text` (search inside the MCP server), all local in Ollama on this VM.
> This plan covers the **live-demo slides: 9, 10, 11, 13, 22 and 23**. Slide 11 isn't labelled "LIVE DEMO", but it's where Lab 3 runs. Present the other slides as usual; the timeline only gives them a time slot. All four labs and the Claude Code client are covered.
> Every output quoted below is what **this VM** printed in rehearsal (9–10 Dec 2026). Runs are deterministic, so expect the same live. Where the VM differs from a slide, the demo section says so and gives you a line to use.

---

## 1. The 2-hour timeline

| ⏱️ Time | Slides | What happens | Minutes |
|---|---|---|---|
| 0:00–0:05 | 1–4 | Opening, the key fact, the one idea, agenda | 5 |
| 0:05–0:15 | 5–8 | Why tools, the round trip, sequence diagram, a tool is JSON Schema. **Run Lab 1 at the end of slide 8** | 10 |
| **0:15–0:24** | **9** | 🖥️ **LIVE DEMO: Lab 1, the round trip, every message visible** | **9** |
| **0:24–0:29** | **10** | 🖥️ **LIVE DEMO: Lab 1, "Say hello to the new joiners"** | **5** |
| **0:29–0:36** | **11** | 🖥️ **DEMO: Lab 3, tool calling built by hand (phi3.5)** | **7** |
| 0:36–0:39 | 12 | Practitioner rules. **Start Lab 2 here** (it needs ~90 s) | 3 |
| **0:39–0:49** | **13** | 🖥️ **LIVE DEMO: Lab 2, vague vs precise tool descriptions** | **10** |
| 0:49–0:55 | 14–15 | Anatomy of a good description, tool design | 6 |
| 0:55–1:05 | — | ☕ **Break** | 10 |
| 1:05–1:23 | 16–19 | N×M problem, host/client/server, what a host does, the three primitives | 18 |
| 1:23–1:33 | 20–21 | Build it: walk `documind_server.py`, the parameter-description lesson | 10 |
| **1:33–1:45** | **22** | 🖥️ **LIVE DEMO: Lab 4, Client #1, our Python host + Ollama** | **12** |
| **1:45–1:52** | **23** | 🖥️ **LIVE DEMO: Client #2, Claude Code on the same server** | **7** |
| 1:52–1:57 | 24 | Security | 5 |
| 1:57–2:00 | 25 | Takeaways, Day 5 teaser, Q&A | 3 |
| | | **Total** | **120** |

**Lab run times on this VM:** Lab 1 ≈ 36 s · Lab 2 ≈ 93 s · Lab 3 ≈ 33 s · Lab 4 ≈ 40 s · Claude Code question ≈ 11 s.

**Running late?** Take minutes from the non-demo slides first (14, 15, 17, 24). Never cut slides 9, 13 and 22/23; they carry the day's three big lessons.

---

## 2. Before the session

### ⚠️ Start Ollama first: the VM can reboot overnight
On 10 Dec the VM rebooted, Ollama stopped, and every DocuMind search failed after 31 seconds. Ollama does **not** restart on its own. Always run:
```bash
B=/app/aitalentquestV3/aitalentquest-aks-fnb/fbs-kscbnj
$B/ollama/stop-ollama.sh
OLLAMA_KEEP_ALIVE=3h $B/ollama/start-ollama.sh      # keeps all three models in memory all session
source $B/labs-env.sh
cd "$B/day 4/day04_tool_calling_mcp/labs"
ollama run qwen2.5:3b "Say ready." && ollama run phi3.5 "Say ready." && ollama ps
```

### Checklist
- [ ] **Client #2 is already registered** in Claude Code as `documind` (done 10 Dec, tested: Tokyo $300 / $3,000 → department head, with citations). In the Claude Code panel, type `/mcp` and confirm **documind · connected**.
- [ ] Open in the editor: `labs/mcp_server/documind_server.py` (slides 20–22) and `day 4/backup_outputs/` (your safety net).
- [ ] Fill in **slide 1**: `[Presenter name] · [Date]`.
- [ ] **MCP Inspector (optional demo): skip it.** It needs Node.js 22+, and this VM has v18.
- [ ] Terminal font ≥ 18 pt. Type `python -u lab1` and press **Tab** to fill in filenames, so you can't mistype them.

### Say this once, at the first demo
> "Today's whole session hangs on one fact, the one on slide 2: **the model never runs anything.** It writes a little note saying 'please call this function with these arguments', and **our code** decides whether to run it, runs it, and hands back the result. Every demo today is that same loop: the model asks, our code executes, the result goes back. Watch for the line that says **'APP executed it'**: that's our code doing the work, never the model."

---

## 3. 🖼️ Slide 9 — LIVE DEMO: "The round trip: every message, visible" (0:15–0:24 · 9 min)
**Lab 1, Experiments 1, 2, 4 and 5**

### Start it at the end of slide 8
Slide 8 says "a tool is JSON Schema plus words". Prove it by running Lab 1 now; its first experiment prints exactly that.
```bash
python -u lab1_function_calling.py
```
(About 36 seconds. Experiment 1 prints instantly.)

> "Here's a real tool definition, straight from our code:"
```text
"name": "get_leave_balance",
"description": "Get an employee's CURRENT remaining leave: annual_left, sick_left and carried_over (all in days).
   Use when someone asks how many leave/vacation/sick days they or a colleague have left. For leave RULES use search...",
"parameters": { ... "employee_id": { "type": "string", "description": "Employee ID: the letter E followed by 4 digits, e.g. 'E1042'" } }
```
> "That's all a tool is: a **name**, a **description in plain English**, and a **JSON Schema** for the arguments. Remember Day 2, when we looked inside the chat template and found a '# Tools' section? This text gets pasted in there. The model never sees our Python function. It only sees these words."

### Set up slide 9
> "Now the round trip. Lab 1 has a small loop, about fifteen lines. It sends the model the question plus the tool definitions. If the model replies with a tool call, **our script** runs the function, adds the result to the conversation as a 'tool' message, and calls the model again. It keeps going until the model gives a normal answer, with a limit of five rounds so it can't loop forever."
> "First question: *'I'm E1042. How many annual leave days do I have left, and how many will remain if I take 3 days next week?'* We offer it two tools, `get_leave_balance` and `calculator`. Before I scroll: which tools do you think it'll call, and in what order?"

### Experiment 2: the round trip
```text
[round 1] MODEL asks for: get_leave_balance({"employee_id": "E1042"})
           APP executed it -> {"employee_id": "E1042", "name": "Priya Nair", "annual_left": 11, "sick_left": 9, "carried_over": 2}
[round 2] MODEL -> final answer:
  You, E1042, have 11 annual leave days left. If you take 3 days next week, you will have 8 annual leave days remaining.
```
> "Round one: the model didn't answer. It **asked**: 'please call get_leave_balance with E1042'. That's the sticky note from slide 2.
> Then this line, **'APP executed it'**. That's our Python code running the function and getting Priya's real data: 11 annual days left.
> Round two: we sent that result back, and now the model answers: 11 left, 8 after next week. Correct.
> One detail worth noticing: we offered a calculator, and it did 11 minus 3 in its head instead. Fine here, but on Day 1 we saw models get arithmetic wrong, so for anything that matters you'd want it to use the tool."

### Experiment 5: parallel calls
> "Next: *'Compare the annual leave left for E1042 and E2077.'* Two people. Will it ask one at a time, or both at once?"
```text
[round 1] MODEL asks for: get_leave_balance({"employee_id": "E1042"})
[round 1] MODEL asks for: get_leave_balance({"employee_id": "E2077"})
[round 2] MODEL -> final answer: ... Priya Nair ... 11 days ... Sofia Lindqvist ... 20 days ... E2077 has more annual leave left
```
> "Both calls arrive in **round one**, in the same reply. That's a **parallel tool call**: the model saw two independent lookups and asked for both at once. Our app ran both, and the model compared them: 11 versus 20. Fewer round trips means a faster answer."

### Experiment 4: multi-step (⚠️ differs from the slide)
> "Last one: *'How many sick days does Sofia have left?'* Notice we only give a **name**, not an ID. We offer `find_employee` and `get_leave_balance`. A good run should chain them: look up Sofia, get her ID, then get her balance."
```text
[round 1] MODEL -> final answer:
  To find out how many sick days Sofia has left, we first need to know her employee ID. Could you please provide her employee ID?
  If you only know her name, I can find her ID for you.
```
⚠️ The slide shows the ideal chain (`find_employee("Sofia")` → `get_leave_balance("E2077")` → 12). **On this VM the model didn't call any tool**; it asked the user for the ID. Use it:
> "The slide shows a run where it chained the two tools perfectly. Today it **asked me for her ID** instead, even though it had a tool that finds IDs, and it even says 'I can find her ID for you'! A small 3-billion-parameter model doesn't always plan two steps ahead. Two things fix this: a system prompt that says 'never ask the user for something a tool can look up', and a stronger model. You'll see the first fix in action in Lab 4 later today, where it chains these exact two tools correctly."

### Important things to cover
- A tool = **name + description + JSON Schema**, pasted into the prompt. The model never sees the code.
- The loop: model **requests** → app **executes** ("APP executed it") → result goes back as a tool message → model answers.
- **Parallel calls:** two independent lookups in one turn.
- **Multi-step** needs planning; small models sometimes ask the user instead (today's run).
- Every call passes through our code, so that's where permissions, validation and logging live.

➡️ **Bridge to slide 10:** "So the model can use tools when it should. But what happens when it *shouldn't*?"

---

## 4. 🖼️ Slide 10 — LIVE DEMO: "Say hello to the new joiners" (0:24–0:29 · 5 min)
**Lab 1, Experiment 3** (already printed; scroll)

### Set it up
> "Here's a question that needs **no tool at all**: *'Say hello to the new joiners in one friendly sentence.'* It's pure chit-chat. But we still offer the same two tools, the leave balance and the calculator, because in a real app the tools are always sitting there. What should a sensible assistant do? Just say hello, right? Let's see."

### Walk the output
```text
USER: Say hello to the new joiners in one friendly sentence.
[round 1] MODEL asks for: get_leave_balance({"employee_id": "E1234"})
           APP executed it -> {"error": "Unknown employee_id 'E1234'. IDs look like 'E1042'. Use find_employee to look one up."}
[round 2] MODEL -> final answer:
  It seems there was an issue with the employee ID provided. ... Could you please provide the correct employee ID for the new joiner you'd like me to greet?
```
> "Look at round one. To say hello, it decided to check someone's **leave balance**, and it **invented an employee ID**, E1234, that doesn't exist. Our tool replied with an error: 'unknown ID, IDs look like E1042'. And then, instead of just saying hello, it apologised and asked for the new joiner's employee ID… so it can greet them." (Pause for the laugh.)
> "We call this being **tool-happy**. Small models see tools on the table and feel they have to use one."

⚠️ **The slide shows a different, equally silly run:** the model called `calculator("3 + 2")` and announced *"5 new members!"*. Say:
> "On the slide's run it was even better: it called the calculator to work out 3 plus 2, then announced 'we have 5 new members!', a number it made up to justify a pointless tool call. Different run, same disease."

### Land the lesson
> "Notice two good things in our run, though. First, the invented ID didn't break anything: our tool returned a **helpful error** instead of crashing, and that's a design rule we'll see on slide 12. Second, look at the fixes on the slide: **say when NOT to use a tool** in its description, **offer only the tools relevant** to the request, use **tool_choice = none** for chit-chat, and **test tool selection**. That last one is exactly what Lab 2 does in a few minutes."

### Important things to cover
- A no-tool request, yet the model called a tool anyway, with an **invented ID**: tool-happy.
- Errors are results: the helpful error message kept the loop alive.
- Fixes: when-not-to-use lines, offer fewer tools, `tool_choice = none`, measure selection.

➡️ **Bridge to slide 11:** "Here's a question people always ask: what if a model has **no** tool support at all? Can we still give it tools?"

---

## 5. 🖼️ Slide 11 — DEMO: "Tool calling, built from Day 2 parts" (0:29–0:36 · 7 min)
**Lab 3** (phi3.5, no native tool support)

### Set it up
> "Not every model supports tool calling. This one, **phi3.5** from Microsoft, has no tool support in Ollama: if you ask Ollama what it can do, it only says 'completion'. So let's build tool calling ourselves, using only things we learned on Day 2. Three parts, and they're the three boxes on the slide:
> One, **tools as text**: we list the tools in the system prompt, in plain English. That's exactly what a chat template does behind the scenes.
> Two, **a JSON schema**: we force every reply into one shape, an `action` (either 'call_tool' or 'final_answer'), the `tool` name, its `arguments`, and an `answer`. That's Day 2's constrained decoding: the model physically can't reply in any other format.
> Three, **a loop**: read the JSON; if it says 'call_tool', our code runs the tool and sends the result back as a message starting with 'TOOL_RESULT'; repeat until it says 'final_answer'."

> "Question: *'I'm employee E1042. If I take 4 days off, how many annual leave days will I have left?'* Will a model with no tool training manage it?"

▶️ **Run:**
```bash
python -u lab3_tool_calling_from_scratch.py
```
(About 33 seconds.)

### Walk the output (it matches the slide)
```text
USER: I'm employee E1042. If I take 4 days off, how many annual leave days will I have left?
  step 1: get_leave_balance({"employee_id": "E1042"}) -> {"employee_id": "E1042", "name": "Priya Nair", "annual_left": 11, ...}
  step 2: FINAL -> If Priya Nair takes 4 days off, she will have 7 annual leave days left. (11 annual leave days - 4 days taken = 7 ...)
USER: What's today's date?
  step 1: get_today({}) -> 2026-12-09
  step 2: FINAL -> Today's date is December 9, 2026.
```
> "Step one: our JSON came back saying 'call_tool, get_leave_balance, E1042'. Our loop ran it: 11 days. Step two: 'final_answer: 7 days left', and it even showed its working, 11 minus 4. Correct.
> Second question: today's date. A model has no clock: its knowledge stopped at training time. So it called `get_today`, and our code gave it the real date."

### Land the lesson
> "So **function calling is just structured output, plus a convention, plus a loop.** No magic. What 'native' tool support adds is reliability: the model has been trained on a dedicated tool-call format, and the server parses it for you. That's why **'supports tool calling'** is something to check when you choose a model."

(Behind-the-scenes note, only if asked: on this VM, phi3.5 needed a small template fix in Ollama before JSON-constrained output worked. It's an Ollama quirk with Phi's template, already fixed, and nothing to show live.)

### Important things to cover
- phi3.5 has **no native tool support**, yet it works with: tools as text + a JSON schema + a loop.
- Leave question → `get_leave_balance` → **11 − 4 = 7**. Date question → `get_today`.
- Function calling = structured output + convention + loop; native support adds reliability.
- Tool-calling capability is a model-selection criterion.

➡️ **Bridge to slide 12:** "Before we measure how much the *wording* of a tool matters, four rules for running tools in production." *(Start Lab 2 now; it takes about 90 seconds.)*

---

## 6. 🖼️ Slide 13 — LIVE DEMO: "Same functions, better words" (0:39–0:49 · 10 min)
**Lab 2** (start it during slide 12)

### Start it on slide 12
```bash
python -u lab2_tool_descriptions.py
```
(About 93 seconds. It prints both results at the end.)

### Set it up
> "Here's an experiment I love, because it isolates one thing. We have **five tools**: search the policies, search the product docs, look up a leave balance, create a helpdesk ticket, and a calculator. We define them **twice**, and the functions behind them are identical. The *only* difference is the words.
> The **vague** version uses names like `search`, `search2`, `lookup`, `make` and `calc`, with descriptions like *'Search.'*, *'Look up data for a person.'*, *'Make a thing.'*. You've all seen code like this.
> The **precise** version uses names like `search_policies`, `search_product_docs`, `get_leave_balance`, `create_ticket`. And each description says **what it covers**, **when to use it**, **when NOT to use it and what to use instead**, the **format of each argument** with an example, and any **side effects**: *'Open a REAL helpdesk ticket.'*
> Then we send **12 requests**, things like 'what's the hotel limit in London', 'how much weight can Atlas carry', 'my laptop fan is loud, open a ticket', and one that needs no tool at all: *'Thanks, that's all for today!'* We don't run anything. We only check **which tool the model picks first**, or whether it correctly picks none."

> "Same model, same functions, only the words change. How big a difference do you expect? Two more right? Five?"

### Walk the output
```text
VAGUE: 5/12 correct
   ✗ How many days of annual leave can I carry over?    -> (no tool)
   ✗ What's the hotel limit in London?                  -> (no tool)
   ✗ Is MFA mandatory for all systems?                  -> (no tool)
   ✓ How much weight can Atlas carry?                   -> search2
   ...
PRECISE: 11/12 correct
   ✓ How many days of annual leave can I carry over?    -> search_policies
   ✗ What's the hotel limit in London?                  -> (no tool)
   ✓ Is MFA mandatory for all systems?                  -> search_policies
   ✓ How much weight can Atlas carry?                   -> search_product_docs
   ...
```
> "With vague tools, **5 out of 12**. And look at *how* it fails: mostly '**no tool**' at all. Seven of the twelve requests got no tool call. When the drawer labels say 'search' and 'search2', the model can't tell which drawer holds what, so it gives up and tries to answer from memory, which is exactly how you get hallucinations.
> With precise descriptions, **11 out of 12**. Same model, same functions. We changed **words**, and accuracy more than doubled. **A tool description is a prompt**: a prompt for one decision, 'which tool, if any?'"

⚠️ **The slide shows 3/12 → 9/12** from an earlier run. Say:
> "The slide shows 3 to 9 from our earlier run; today it's 5 to 11. Different numbers, same story: a jump of six requests, just from words."

Then the remaining miss:
> "And there's still one wrong with the precise set: *'What's the hotel limit in London?'* → no tool. That's a policy question, and the policy tool's description even mentions 'allowances'. The model didn't connect 'hotel limit' to 'expense policy'. **Even good descriptions need testing.** The fix would be one more phrase in the description, like 'travel and hotel limits', then re-run and check nothing else broke. That's the Day 2 prompt loop, applied to tools."

(On the slide's run, "carry over" and "MFA" were also wrong with the precise set; today they're right. If anyone compares: "small models vary run to run, which is why you measure on a set of requests, not one.")

### Important things to cover
- Same 5 functions, 12 requests; **only names and descriptions** change.
- Vague **5/12**, failing mostly by calling **no tool**. Precise **11/12**.
- What precise descriptions add: what it covers, when/when not (and the alternative), argument formats with examples, side effects.
- One remaining miss (London hotel): **test descriptions like prompts**.

➡️ **Bridge to slide 14:** "So what exactly makes a good description? Let's label the drawers properly."

---

## 7. 🖼️ Slide 22 — LIVE DEMO: "Client #1: our Python host + Ollama" (1:33–1:45 · 12 min)
**Lab 4**

### Set it up
> "On slides 20 and 21 we read the DocuMind MCP server: four tools, two resources, two prompts, all in one Python file. Now let's **use** it. Lab 4 is our own little MCP **host**, about a hundred lines, and here's the key point: **it knows nothing about DocuMind.** No tool names, no document names, nothing hard-coded. It does exactly the six steps from slide 18: launch the server, **discover** what it offers, **convert** the tools into the format our model understands, let the model **decide**, forward each **call** to the server, and feed the **result** back."
> "The server runs as a little background process, and the two talk over stdin and stdout. That's the **stdio** transport, which is why the server must never print to stdout."

▶️ **Run:**
```bash
python -u lab4_mcp_client_ollama.py
```
(About 40 seconds. It prints four steps.)

### Step 1: discovery
```text
  TOOL     search_documents     {'read_only_hint': True, 'open_world_hint': False}
  TOOL     find_employee        {'read_only_hint': True, 'open_world_hint': False}
  TOOL     get_leave_balance    {'read_only_hint': True, 'open_world_hint': False}
  TOOL     create_ticket        {'read_only_hint': False, 'destructive_hint': False, 'idempotent_hint': False}
  RESOURCE docs://index
  RESOURCE TEMPLATE docs://{doc_id}
  PROMPT   policy_answer        args=['question']
  PROMPT   onboarding_checklist args=['name', 'start_date']
```
> "The host asked the server: 'what have you got?', and got back **4 tools, 2 resources, 2 prompts**. Look at the hints next to each tool: three are marked **read-only**, and `create_ticket` is marked **not read-only**: it changes things in the real world. Those are hints the server gives the host, so the host can decide what needs a human's confirmation."

### Step 2: a resource (no model involved)
> "Next it reads `docs://index`, a list of all seven documents, and then a whole document, the remote-work policy. Notice: **no model decision here.** A resource is something the *app* or the *user* chooses to attach, like attaching a file to an email. That's the difference from a tool, which the *model* decides to call. It's the controller column on slide 19."

### Step 3: tools through the server
> "Now the model gets to use the tools. And look at this line:"
```text
What the model sees for search_documents:
  {"type": "object", "properties": {"query": {"description": "A focused search query, e.g. 'hotel limit Tokyo' ...
```
> "That parameter description is the fix from slide 21: without it, the model asked the user for an ID instead of searching. **Your type hints are your prompt.**"
> "Also notice what's **not** offered: the host **hid `create_ticket`** from the model. The server offers it; our host decided this conversation is read-only. **The host decides which tools the model gets.**"

**The Priya question (it matches the slide):**
```text
USER: How many annual leave days does Priya have left?
   -> tools/call find_employee({"name_query": "Priya"})
   -> tools/call get_leave_balance({"employee_id": "{{employee_id}}"})
   -> tools/call get_leave_balance({"employee_id": "E1042"})
DOCUMIND: Priya Nair has 11 annual leave days left.
```
> "Remember Sofia on slide 9, where the model asked *me* for the ID? Here it does it right: `find_employee("Priya")`, then `get_leave_balance`. The difference is the system prompt in this host, which says 'never ask the user for information a tool can look up'.
> And look closely at the middle line. On its first try it literally sent **`{{employee_id}}`**, a placeholder, as the ID. The server returned 'unknown ID', and the model corrected itself with E1042. **Errors as results**, slide 12, working through MCP. Final answer: **11 days**, correct."

**The office question (⚠️ a wrong answer, and a great lesson):**
```text
USER: How many days a week do I need to be in the office, and what's the home office stipend?
   -> tools/call search_documents({"query": "office days per week home office stipend", "k": 2})
DOCUMIND: ... Office Days per Week: New employees are expected to be in the office 5 days per week.
          ... Home Office Stipend: ... one-time home office stipend of $500 ...
          For on-call engineers, they receive a stipend of $300 per week ...
```
> "Now, honesty time. The stipend, **$500**, is correct. But **'5 days per week' is wrong**: the policy says **3 days**, Tuesday and Thursday as anchor days. So what happened? Think back to Day 3's debugging tree. The model asked the search tool for only **two** results, with a query mixing two topics. The word 'stipend' pulled in the two *stipend* chunks: the home office stipend, and the on-call stipend, which has nothing to do with the question. The chunk that says '3 days' **never came back**. That's a **retrieval problem**. And then, instead of saying 'I couldn't find that', the model **invented** '5 days'. That's a **generation problem**: a hallucination.
> So both Day 3 failure types happened in one answer, and they arrived **through a tool**. The slide calls this the honest observation: 'search results also leaked unrelated facts'. You can see the on-call stipend sitting there, Day 2's distractor problem. **Tool output goes into the context just like retrieved documents, so all the context rules still apply.**"

### Step 4: a prompt (user-controlled)
```text
/policy_answer expands to:
  Answer this Lumen Robotics policy question: Can I expense a gym membership?
  Use the search_documents tool first. Answer in under 100 words, cite doc ids in [brackets] ...
DOCUMIND: Based on [expense_policy#6], gym memberships are not reimbursable. You should contact the HR team ...
```
> "Last primitive: a **prompt**. The user picks it, usually as a slash command, `/policy_answer`. The server turned it into a full, well-written instruction, the model searched, and the answer is correct and cited: **gym memberships aren't reimbursable**."

### Important things to cover
- The host **hard-codes nothing**: discovery found 4 tools (with read-only / destructive hints), 2 resources, 2 prompts.
- **Resources** = app/user-controlled, no model decision. **Tools** = model-controlled. **Prompts** = user-controlled.
- The host **hid `create_ticket`**: hosts decide which tools to expose.
- Priya → `find_employee` → `get_leave_balance` → **11 days** (with a self-corrected placeholder call).
- **Office question: wrong "5 days"** (truth: 3). Retrieval missed the chunk, then the model invented a number. Tool output follows the same context rules as Days 2–3.
- `/policy_answer` → gym membership not reimbursable, cited.

➡️ **Bridge to slide 23:** "That's our host, our code, and a small local model. Now the real test of 'any app can use any tool': **someone else's** host."

---

## 8. 🖼️ Slide 23 — LIVE DEMO: "Client #2: same server, someone else's host" (1:45–1:52 · 7 min)
**Claude Code (VS Code extension) on the same DocuMind server**

### Set it up
> "This is the moment the whole day builds up to. On this machine I have **Claude Code**, Anthropic's coding assistant, running in VS Code. It's a completely different host from ours: different company, different model (a frontier model in the cloud instead of qwen on our CPU), different code. Nobody who built Claude Code has ever heard of DocuMind.
> Yesterday I registered our server with one command." Show it (it's already done; don't re-run it):
```bash
claude mcp add documind -- <venv python> ".../labs/mcp_server/documind_server.py"
```
> "That just tells Claude Code: 'here's a program; start it and talk MCP to it over stdio'. The **same file** Lab 4 just used."

### Do it
1. Open the **Claude Code panel** in VS Code. Type **`/mcp`**.
   > "Here it is: **documind · connected**, with its tools listed. Claude Code just did the same discovery step our Lab 4 did."
2. Ask:
   > *"Using documind, what's the hotel limit in Tokyo and who approves a $3,000 expense? Cite the document ids."*
3. **The first time, Claude Code asks permission** to use the DocuMind tool. Pause on it:
   > "Look at this. Claude Code is asking **me** whether it may run this tool. That's slide 2 again, the model requests and the host decides, and this host puts a human in the loop. Approve."

### What you'll see (tested on this VM; takes about 10 seconds)
> **Tokyo hotel limit:** $300 per night. Tokyo is one of the high-cost cities, along with London, New York, San Francisco and Zurich; everywhere else it's $220. **[expense_policy#4]**
> **Who approves a $3,000 expense:** your department head ($500 to $5,000). Under $500, your direct manager; over $5,000, the CFO with a written business case. **[expense_policy#3]**

> "Both correct, both cited, straight from our policy documents. And it called the **same `search_documents` function**, in the **same server file**, that our little Python host used a minute ago."

### Land the lesson
> "So: two completely different hosts, a small local model and a frontier cloud model, and **neither was written for DocuMind**. And the server didn't change by a single line. That's **N + M instead of N × M**. Build the tool server once, and every MCP-compatible app can use it: Claude Code, VS Code, Claude Desktop, ChatGPT, your own app. **That's what MCP is for.**"

Optional, if you have a minute: type `/mcp__documind__policy_answer` to show that the server's **prompts** appear in Claude Code as slash commands.

### If something goes wrong
- `/mcp` shows **failed**, or the search errors out after ~30 seconds → **Ollama isn't running** (the server's search needs it for embeddings). Start it: `OLLAMA_KEEP_ALIVE=3h $B/ollama/start-ollama.sh`, then reconnect in `/mcp`.
- Claude Code says it couldn't reach DocuMind → same cause. Don't improvise: say "the local search engine is down, here's the answer from our rehearsal", and read the answer above.

### Important things to cover
- A different host, company and model, using **the same server file**, unchanged.
- `/mcp` = discovery; the **permission prompt** = the host decides (a human in the loop).
- Correct, cited answers: Tokyo **$300**, $3,000 → **department head**.
- **N + M, not N × M.**

➡️ **Bridge to slide 24:** "Which brings us to the scary part. If any app can plug in any tool server, what can go wrong?"

---

## 9. Quick reference

### Where this VM differs from the slides
| Slide | Slide says | This VM shows | What to say |
|---|---|---|---|
| 9 | Sofia → `find_employee` → `get_leave_balance` → 12 | No tool call: it **asked the user for her ID** | "Small models don't always plan two steps. Watch Lab 4 do it right with a better system prompt." |
| 10 | `calculator("3 + 2")` → "5 new members!" | `get_leave_balance("E1234")`: an **invented ID** to say hello | "Different run, same disease: tool-happy." |
| 11 | get_leave_balance, 11 − 4 = 7, get_today | **Identical** | — |
| 13 | Vague 3/12 → precise 9/12 | **5/12 → 11/12**; only London still missed | "Same story: six more right, from words alone." |
| 22 | Priya → 11 days; office "3 days… $500" | Priya ✓ (after a `{{employee_id}}` placeholder retry); office answer says **"5 days" (wrong)** | Retrieval missed the chunk, then the model invented a number: Day 3's two failure types, through a tool. |
| 23 | — | Tested 10 Dec: Tokyo $300, $3,000 → department head, cited | — |

### If something goes wrong
| Problem | Fix |
|---|---|
| `Ollama not reachable`, or searches time out after ~30 s | `$B/ollama/start-ollama.sh`, wait 3 s, rerun (the VM may have rebooted) |
| `Model not found` | `ollama list`. If empty, run `stop-ollama.sh` then `start-ollama.sh`. **Don't `ollama pull`** (the firewall blocks it) |
| `No such file` | You're not in `day 4/day04_tool_calling_mcp/labs`, or there's a typo: use Tab-completion |
| A demo hangs | Ctrl-C and open the matching file in `day 4/backup_outputs/`: "here's the rehearsal run, same model" |
| `/mcp` shows documind failed | Start Ollama, then reconnect from `/mcp` |

### Commands
```bash
B=/app/aitalentquestV3/aitalentquest-aks-fnb/fbs-kscbnj
OLLAMA_KEEP_ALIVE=3h $B/ollama/start-ollama.sh
source $B/labs-env.sh
cd "$B/day 4/day04_tool_calling_mcp/labs"

python -u lab1_function_calling.py             # end of slide 8 → slides 9 and 10   ~36 s
python -u lab3_tool_calling_from_scratch.py    # slide 11                            ~33 s
python -u lab2_tool_descriptions.py            # start on slide 12 → slide 13        ~93 s
python -u lab4_mcp_client_ollama.py            # slide 22                            ~40 s
# slide 23: Claude Code panel → /mcp → ask the Tokyo / $3,000 question

# After Day 4, remove the Claude Code registration:
~/.vscode-server/extensions/anthropic.claude-code-2.1.337/resources/native-binary/claude mcp remove documind -s local
```
