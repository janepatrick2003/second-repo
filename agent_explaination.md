# BackOnTrack: Agents, LLM and Orchestration

This document answers six questions about how BackOnTrack's AI works:

1. How many agents are used?
2. What are they, and why does each one exist?
3. What can each agent do?
4. Which LLM model is used?
5. Why LangGraph, and what is it used for?
6. Is there an orchestrator managing the agents?

---

## 1. How many agents are used?

**14 agents**, grouped into **6 workflows**.

- 13 agents are built with LangGraph ([backend/langgraph_agents.py](../backend/langgraph_agents.py)).
- 1 agent, the Outbound Recovery Call Agent, lives in the backend API ([backend/main.py](../backend/main.py)) and places the recovery call.
- The Work-Order Agent is used in two workflows, so there are 15 agent steps in total.
- **6 of the 14 agents use an LLM.** The other 8 run on rules and calculations, which keeps safety-critical decisions predictable.

| # | Workflow | Agents, in order | Agents |
|---|---|---|---|
| 1 | Disruption detection and recovery | Telemetry Detector → Impact Assessor → Recovery Planner → Work-Order | 4 |
| 2 | Approval and traveler alerts | Approval Validator → Traveler Notifier | 2 |
| 3 | Kiosk / phone voice rebooking | Multilingual Voice Intent → Multilingual Rebooking | 2 |
| 4 | Camera crowd monitoring | Vision Crowd Density → Passenger Reroute | 2 |
| 5 | Standalone maintenance work order | Work-Order (same agent as workflow 1) | 0 new |
| 6 | Outbound recovery call | Outbound Recovery Call → Call Speech-to-Text → Call Rebooking & TTS | 3 |
| | **Total** | | **14** |

---

## 2. and 3. What each agent is for and what it can do

**LLM** in the tables means the agent asks the language model to write or analyse something. Every LLM agent has a rule-based fallback, so the system keeps working if the model is unavailable.

### Workflow 1: Disruption detection and recovery
Runs when weather or equipment readings at a hub cross safety limits.

| Agent | Why it exists | What it can do | LLM? |
|---|---|---|---|
| **Telemetry Detector** | Spots a disruption before it cascades | Checks readings against limits: crosswind (35 kt), wind shear (15 kt), runway visibility (2,400 ft), ice (4 mm), overhead line voltage (21 kV), hydraulic pressure (2,800 psi), axle bearing temperature (85 °C) and ambient temperature. Calculates a **severity score (0.25–1.6)** and a base delay. | No |
| **Impact Assessor** | Shows who and what is affected | Lists affected flights and trains with projected delay and status (Held, Delayed, Reroute Required, Grounded). Finds travelers at risk of missing connections and recommends protection for each. Checks crew duty-time legality (Legal, At Risk, Exceeds Limit). | No |
| **Recovery Planner** | Gives the controller options, not just alerts | Writes **3 ranked recovery plans** (asset swap, consolidate and reroute, interline and reserve crew). Each has a confidence score, cost, average delay, connections preserved, crew compliance, cascade risk, pros and cons, and execution steps. Marks one as recommended. | **Yes** |
| **Work-Order** | Starts the repair as well as the passenger recovery | Drafts maintenance work orders for the faulty asset: task, priority, assigned team and estimated repair window. | **Yes** |

### Workflow 2: Approval and traveler alerts
Runs only after a human controller approves a plan.

| Agent | Why it exists | What it can do | LLM? |
|---|---|---|---|
| **Approval Validator** | Keeps a human in charge | Blocks dispatch unless all three pre-dispatch checks are confirmed and the controller has signed off. Locks the approved plan. | No |
| **Traveler Notifier** | Tells every affected traveler, once | Sends alerts by **SMS, WhatsApp, Email or Push**, according to each traveler's preference. Writes a short personal message (under 240 characters) for real contacts. A once-only guard (server lock plus database flag) stops anyone being messaged twice. Reports delivery status for each message. | **Yes** (personal message) |

### Workflow 3: Kiosk / phone voice rebooking
A traveler speaks to a station kiosk or calls in, in one of 7 languages.

| Agent | Why it exists | What it can do | LLM? |
|---|---|---|---|
| **Multilingual Voice Intent** | Understands the traveler's request | Matches the spoken PNR to the passenger list and sorts the request into one of 4 intents: protected rebooking (the default), special-assistance rebooking (for example a wheelchair), switch from flight to rail, or status check with protection. Recognises the same intent in all 7 languages. Never rebooks an unknown PNR. | No |
| **Multilingual Rebooking** | Completes the rebooking and replies in the traveler's language | The code picks the new service. The LLM only writes the spoken reply, in the traveler's language. | **Yes** (reply wording) |

### Workflow 4: Camera crowd monitoring
Runs on a webcam image or uploaded image of a terminal or platform.

| Agent | Why it exists | What it can do | LLM? |
|---|---|---|---|
| **Vision Crowd Density** | Detects dangerous crowding before it becomes a safety issue | **Reads the camera image** and estimates crowd density, queue length and congestion level. It is the only agent that sends the model an image. | **Yes** (image + text) |
| **Passenger Reroute** | Moves people away from the crowded area | Issues a signage and routing instruction to divert people to a less busy gate or platform, with the expected reduction in waiting time. | No |

### Workflow 5: Standalone work order
The same **Work-Order** agent as workflow 1, run on its own when a controller requests a repair for a single asset.

### Workflow 6: Outbound recovery call
The system calls a disrupted traveler, reads out alternatives and rebooks the one they choose.

| Agent | Why it exists | What it can do | LLM? |
|---|---|---|---|
| **Outbound Recovery Call** | Reaches travelers who may not see a message | Starts the call. **Browser voice mode** (default) speaks the alternatives through the browser and listens on the microphone. **Twilio mode** (`VOICE_CALL_PROVIDER=twilio`) rings a real phone. | No |
| **Call Speech-to-Text** | Understands the traveler's answer | Matches the spoken reply or keypad digit to one of the alternatives. If the answer is unclear, it **asks again** instead of guessing. | No |
| **Call Rebooking & TTS** | Confirms the change | Rebooks the chosen service and writes the spoken confirmation. | **Yes** (confirmation wording) |

### The 6 agents that use the LLM
Recovery Planner, Work-Order, Traveler Notifier, Multilingual Rebooking, Vision Crowd Density, Call Rebooking & TTS.

Decisions that must be exact (PNR matching, rebooking choice, crew legality, approval checks, once-only sending) are made in code. The LLM writes plans, messages and replies, and analyses images. This keeps the system explainable and avoids the model making up a booking.

---

## 4. Which LLM model is used?

All six LLM agents share **one model**: the **Azure OpenAI deployment `gpt-5.6-terra`**.

| Setting | Value |
|---|---|
| Provider | Azure OpenAI through Azure AI Foundry (v1 endpoint, `…/openai/v1`) |
| Deployment | `gpt-5.6-terra`, set by `AZURE_FOUNDRY_MODEL_DEPLOYMENT` in `backend/.env` |
| Client | LangChain `ChatOpenAI`, one shared instance ([backend/llm_client.py](../backend/llm_client.py)) |
| Temperature | `0`, for consistent, repeatable output |
| Output | Streamed token by token, so the UI shows each agent's progress live |
| Input types | Text for all agents; text plus image for Vision Crowd Density |
| Authentication | `AZURE_OPENAI_API_KEY`, or Microsoft Entra ID if no key is set |
| Tracing (optional) | LangSmith, enabled when `LANGSMITH_API_KEY` is set |

`gpt-5.6-terra` is the name given to the deployment in Azure. The underlying model and version are shown in Azure AI Foundry → **Deployments**. Changing that one `.env` value switches every agent to a different model with no code change.

---

## 5. Why LangGraph, and what is it used for?

LangGraph is a framework for building multi-agent workflows as a **graph**. Each agent is a node, the arrows between nodes set the order, and a typed **shared state** object carries data from one agent to the next.

**What it does in BackOnTrack**
- Each of the 6 workflows is a LangGraph `StateGraph`. For example, workflow 1 runs `START → Telemetry Detector → Impact Assessor → Recovery Planner → Work-Order → END`.
- The shared state carries the incident, sensor readings, affected services, travelers, crew and plans between agents, so each agent builds on the previous one's output.
- Each agent reports when it starts, how it is progressing and when it finishes. The backend streams these updates to the console over a WebSocket, so the controller watches the agents work in real time.

**Why LangGraph instead of plain function calls or a single prompt**

| Reason | Benefit |
|---|---|
| **Explicit, auditable flow** | The order of agents is defined in code and always the same. Operators can see exactly which agent did what, which matters in aviation and rail. |
| **Typed shared state** | Data passes between agents in a defined structure (`DisruptionGraphState`, `DispatchGraphState`, and so on) instead of loose text. |
| **Mixes AI and rule-based agents** | LLM agents and deterministic agents sit side by side in the same graph. |
| **Human-in-the-loop** | Detection and planning are one graph; alerts are a separate graph that runs only after a controller approves. Nothing reaches travelers without sign-off. |
| **Easy to extend** | New agents, branches (for example "skip work orders for weather-only events") or retries are added as nodes and edges without rewriting the rest. |
| **Model-agnostic** | Built on LangChain, so the model can change (another Azure deployment or provider) without changing agent code. |
| **Observability** | Works with LangSmith tracing to inspect each agent's inputs, outputs and timing. |

---

## 6. Is there an orchestrator managing the agents?

**Yes. Orchestration happens at two levels, and both are deterministic.** No LLM "supervisor" decides which agent runs; for safety-critical operations, a predictable flow was chosen on purpose.

```
 Operations Console (React)
        │  WebSocket /ws/agents
        ▼
 ┌──────────────────────────────────────────┐
 │ Level 1: Backend orchestrator (main.py)  │
 │ Routes each console action to a workflow │
 │ Adds safety guards (approval, send-once) │
 └──────────────────────────────────────────┘
        │
        ├─ run_disruption_graph          → Workflow 1
        ├─ run_dispatch_graph            → Workflow 2 (only after approval)
        ├─ run_voice_rebook_graph        → Workflow 3
        ├─ run_vision_crowd_graph        → Workflow 4
        ├─ run_work_order_graph          → Workflow 5
        └─ initiate_recovery_call /
           complete_recovery_call_speech → Workflow 6
        │
        ▼
 ┌──────────────────────────────────────────┐
 │ Level 2: LangGraph StateGraph            │
 │ Runs that workflow's agents in order and │
 │ passes the shared state between them     │
 └──────────────────────────────────────────┘
```

**Level 1: the backend orchestrator** ([backend/main.py](../backend/main.py))
- A FastAPI WebSocket endpoint (`/ws/agents`) receives actions from the console and starts the matching workflow.
- It applies the safety rules around the agents:
  - alerts only run after controller approval;
  - a server-side lock prevents double sending to real travelers;
  - each request is tracked by ID;
  - errors are reported back to the screen that made the request.
- It streams every agent's progress back to the console and saves results to the database.

**Level 2: LangGraph inside each workflow**
- The `StateGraph` controls which agent runs next and hands the shared state from one agent to the next until the workflow ends.

**The human controller sits at the top.** Agents detect, assess, plan and draft, but a person approves the recovery plan before any traveler is contacted. In short, BackOnTrack uses **deterministic orchestration with a human in the loop**.
