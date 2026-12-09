# Day 3 — Session Delivery Plan: Embeddings & RAG (Live Demos)

> **Deck:** `Day 3 — Embeddings & RAG.pptx` (26 slides) · **Labs:** `day 3/labs/` · **Models:** `nomic-embed-text` (embeddings) + `qwen2.5:3b` (answers), local in Ollama on this VM.
> This plan covers the **six LIVE DEMO slides: 7, 9, 13, 19, 22 and 23**. Present the other slides as usual; the timeline only gives them a time slot. All five labs are covered.
> Every output quoted below is what **this VM** printed in rehearsal. Runs are deterministic, so expect the same live.

---

## 1. The 2-hour timeline

| ⏱️ Time | Slides | What happens | Minutes |
|---|---|---|---|
| 0:00–0:05 | 1–4 | Opening, recap, the one idea, agenda | 5 |
| 0:05–0:12 | 5–6 | Embeddings concept, embedding space | 7 |
| **0:12–0:20** | **7** | 🖥️ **LIVE DEMO: Lab 1, meaning beats shared words** | **8** |
| 0:20–0:23 | 8 | How embeddings are trained (quote Lab 1's prefix result) | 3 |
| **0:23–0:33** | **9** | 🖥️ **LIVE DEMO: Lab 1 + Lab 2, where embeddings fail** | **10** |
| 0:33–0:40 | 10–11 | Vector search speed (quote Lab 2's timing), vector databases | 7 |
| 0:40–0:45 | 12 | Hybrid search. **Start Lab 3 here** (it needs ~55 s) | 5 |
| **0:45–0:53** | **13** | 🖥️ **LIVE DEMO: Lab 3, dense vs BM25 vs hybrid** | **8** |
| 0:53–1:00 | 14–15 | Reranking (quote Lab 3's rerank table), citations | 7 |
| 1:00–1:10 | — | ☕ **Break** | 10 |
| 1:10–1:20 | 16–18 | The RAG pipeline, architecture, chunking | 10 |
| **1:20–1:32** | **19** | 🖥️ **LIVE DEMO: Lab 4, DocuMind answers with citations** | **12** |
| 1:32–1:36 | 20 | Follow-up rewriting (quote Lab 4's last experiment) | 4 |
| 1:36–1:39 | 21 | Two places RAG fails | 3 |
| **1:39–1:45** | **22** | 🖥️ **LIVE DEMO: Lab 5, which retriever wins** | **6** |
| **1:45–1:52** | **23** | 🖥️ **LIVE DEMO: Lab 5, chunking strategies** | **7** |
| 1:52–2:00 | 24–26 | RAG vs fine-tuning, the analogy, takeaways, Q&A | 8 |
| | | **Total** | **120** |

**Lab run times on this VM:** Lab 1 ≈ 1 s · Lab 2 ≈ 6 s · Lab 3 ≈ 55 s · Lab 4 ≈ 31 s · Lab 5 ≈ 11 s. Everything runs live, on the spot.

**Running late?** Take minutes from the non-demo slides first (8, 11, 15, 16, 18, 24). Never cut the demos on slides 9, 19 and 23; they carry the day's three biggest lessons.

---

## 2. Before the session (15 minutes earlier)

```bash
B=/app/aitalentquestV3/aitalentquest-aks-fnb/fbs-kscbnj
$B/ollama/stop-ollama.sh
OLLAMA_KEEP_ALIVE=3h $B/ollama/start-ollama.sh      # keeps both models in memory all session
source $B/labs-env.sh
cd "$B/day 3/labs"
ollama run qwen2.5:3b "Say ready."
python -u lab1_embeddings_basics.py > /dev/null && ollama ps     # both models listed = ready
```
- **Don't delete `shared/.cache/`**: it holds the pre-computed embeddings, which is why every lab is instant.
- Open in the editor: `shared/corpus/expense_policy.md`, `shared/rag.py`, `shared/golden_qa.json`, and the `day 3/backup_outputs/` folder (your safety net if a demo misbehaves).
- Terminal font ≥ 18 pt. Type `python -u lab1` and press **Tab** to fill in filenames, so you can't mistype them.

### Say this once, at the first demo
> "Everything you'll see today is one of two moves. Either we **turn text into numbers and look for the closest ones** (that's search), or we **take the best search results, paste them into a prompt, and ask the model** (that's generation). RAG is just those two moves joined together. And there's no framework hiding anything: the whole engine is about 250 lines of plain Python in `shared/rag.py`."

---

## 3. 🖼️ Slide 7 — LIVE DEMO: "Meaning beats shared words" (0:12–0:20 · 8 min)
**Lab 1, Experiments 1 and 2**

### Set it up
> "On the last slide I said an embedding turns text into coordinates. Let's see it for real. Lab 1 talks to our **embedding model**, `nomic-embed-text`. Notice it's a different model from the chatbot: it doesn't write anything, it just turns text into a list of numbers."

▶️ **Run:**
```bash
python -u lab1_embeddings_basics.py
```
It finishes in about a second. Scroll up to **EXPERIMENT 1**.

### Experiment 1: what an embedding looks like
> "Before I show you, a quick guess: how many numbers do you think it takes to describe one sentence? Ten? A hundred?"

Point at the line:
```text
model=nomic-embed-text  dimensions=768  first 8 numbers=[0.014, 0.01, -0.192, -0.014, ...]
```
> "**768 numbers.** And it's always 768, whether you give it three words or a whole paragraph. These are the numbers you saw on slide 5. Now, here's the important part: none of these numbers means anything by itself. Number three isn't 'the holiday dimension'. The only thing that matters is how **close** two of these lists are to each other. Texts that mean similar things land close together. So let's test that."

### Experiment 2: the similarity matrix
> "We take five sentences. The first one is a question an employee might ask: *'How many vacation days do I get per year?'* The second is the actual answer from our leave policy: *'Employees receive 24 days of paid annual leave.'* Now look closely at those two. They share almost **no words**. The question says 'vacation' and 'days per year'; the answer says 'annual leave'. A keyword search would struggle to match them.
> The third sentence is a near miss on purpose: *'Sick leave requires a medical certificate after 3 days'*. Same topic, wrong answer. And the last two are robot facts that have nothing to do with holidays: payload and battery life.
> We turn all five into vectors and compare every pair using **cosine similarity**. Think of it as a closeness score: 1 means 'pointing in exactly the same direction', and close to 0 means 'unrelated'. For comparison, we also count **word overlap**: what fraction of the words two sentences share."

> "So, the question and the real answer share almost no words. Do you think they'll still come out as the closest pair?"

Point at the matrix, then the **S0 row**:
```text
        S0    S1    S2    S3    S4
S0     1.00  0.62  0.49  0.31  0.38   How many vacation days do I get per year?
S0 vs S1: word overlap (Jaccard) = 0.06, cosine = 0.62
S0 vs S2: word overlap (Jaccard) = 0.06, cosine = 0.49
```
> "Read along the top row: that's the question compared with everything else. The actual answer, S1, scores **0.62**, the highest. The robot sentences are way down at 0.31 and 0.38. And now the line underneath: word overlap between the question and the answer is **0.06**, almost nothing in common, yet the cosine is 0.62. **The model has learned that 'vacation days' and 'annual leave' mean the same thing.** That's the whole point of embeddings: we can search by meaning, not by matching words."

Then turn to the warning:
> "But I don't want you to walk away thinking this is magic. Look at sick leave: **0.49**. That's pretty close too, and it has exactly the same word overlap as the right answer. Sick leave is the right *topic* but the wrong *answer*. **Similar is not the same as relevant.** Keep that in your head, because in two slides it's going to bite us."

### Important things to cover
- An embedding is a fixed-length list of numbers (768 here). Only distances between vectors matter.
- Cosine similarity: 1 = same direction, around 0 = unrelated.
- **The win:** 0.06 word overlap, 0.62 cosine → meaning beats keywords.
- **The warning:** sick leave at 0.49 → similar topic ≠ right answer.

➡️ **Bridge to slide 8:** "So how does a model *learn* that vacation and annual leave belong together? That's training."

> **On slide 8 (not a demo slide),** quote Experiment 5 from the same output: "Our model was trained with little labels in front of the text, `search_query:` and `search_document:`. When we add them, the right passage's score goes from **0.63 to 0.71**. Free accuracy, just by reading the model card."

---

## 4. 🖼️ Slide 9 — LIVE DEMO: "Topic, not logic" (0:23–0:33 · 10 min)
**Lab 1, Experiments 3 and 4 → then Lab 2 (build the index and search it)**

This slide has three boxes, and each one is a failure we're going to see live. The first two come from Lab 1, which is already on screen. The third is the first real search over our documents, so it's the perfect moment to run Lab 2.

### Box 1: negation (Lab 1, Experiment 3)
> "Here's a fun one. Two phrases with **opposite** meanings: *'Expenses that require a receipt'* and *'Expenses that do **not** require a receipt'*. If the model really understood meaning, these should be far apart: one is the rule, the other is the exception. What score would you expect? Low? Maybe even negative?"

Point at:
```text
cosine('Expenses that require a receipt', 'Expenses that do not require a receipt') = 0.901
```
> "**0.90.** Almost identical. That's *higher* than the vacation and annual-leave pair, which actually meant the same thing. The model sees 'expenses', 'receipt', 'require' and decides it's the same topic. The little word 'not' barely registers. And this is why I say **embeddings capture topic, not logic.**"

(Pause; this usually gets a reaction.)

### Box 2: exact identifiers (Lab 1, Experiment 4)
> "Second weakness. We have three lines from an incident policy: a definition of **SEV1**, a definition of **SEV3**, and a general sentence about severity levels. Someone asks *'What is SEV1?'*. SEV1 and SEV3 differ by a single character, but they mean very different things. SEV1 means 'wake someone up now', and SEV3 means 'put it in the backlog'."

Point at:
```text
  0.770  SEV1: customer-facing outage or data loss. Page immediately.
  0.663  SEV3: minor bug with no customer impact. Ticket in backlog.
  0.428  Incidents are classified by severity and response urgency.
```
> "It did pick SEV1 first, good. But only **0.77 against 0.66**. Barely separated. Add a few more codes, or slightly noisier text, and it could easily pick the wrong one. Error codes, product SKUs, invoice numbers, people's names: embeddings are genuinely weak at all of these. Keep that in mind, because in a few minutes keyword search is going to fix it."

### Box 3: similar ≠ relevant (Lab 2: our first real search)
> "So far we've compared hand-picked sentences. Now let's search our **real knowledge base**: the 7 Lumen Robotics documents. That's Lab 2."

▶️ **Run:**
```bash
python -u lab2_vector_search.py
```
(About 6 seconds.)

**Walk through how the index is built** (Experiments 1 and 2):
> "First, the documents get cut into **chunks**: one chunk per section of each document. Look at this one:"
```text
[expense_policy#1]  title='Expense Policy'  section='General principles'
Expense Policy > General principles
Spend company money as if it were your own. ...
```
> "Two things to notice. Every chunk gets an **ID**, `expense_policy#1`, and we'll use these IDs for citations later. And every chunk keeps a little **header** saying where it came from: *'Expense Policy > General principles'*. That header is embedded along with the text, so even a chunk that only says 'economy class under 6 hours' can still be found as part of the *travel* policy."
```text
[rag] index ready: 45 chunks from 7 documents
vectors matrix shape = (45, 768)
```
> "Seven documents become **45 chunks**, and each chunk becomes 768 numbers. That's our entire search index: a table of 45 rows by 768 columns. Tiny. Now let's ask it a question."

**The search itself** (Experiment 3):
> "Remember slide 6, with the sketch where 'vacation days' landed nearest to sick leave? Here it is for real. The question is *'How many vacation days do I get?'*"
```text
Q: How many vacation days do I get?
   0.692  [leave_policy#2]  Sick leave: Employees receive 12 days of paid sick leave ...
   0.671  [remote_work_policy#4]  Working from abroad: ...
   0.665  [leave_policy#1]  Annual leave: Full-time employees receive 24 days of paid annual leave ...
```
> "The number one result is **sick leave**. Number two is a chunk about working from abroad. The actual answer, annual leave, only comes **third**. All three scores are close, and the wrong one won. That's the third box on the slide: **similar is not the same as relevant.** Retrieval can be wrong, and if it hands the model the wrong chunk, the model gives the wrong answer however clever it is."

Briefly show the other two queries:
> "The stolen laptop question works nicely: the security policy's devices section comes first. But look at the freezer question: *'can the robot work in a freezer warehouse?'*. The answer is in the product FAQ, *'operating temperature 0 °C to 40 °C'*, and it isn't in the top three at all. The model never connected 'freezer' with '0 degrees'. That's what we call a **semantic gap**."

### Wrap the slide
> "So three failures: opposite meanings that look the same, codes that look the same, and a similar topic beating the right answer. **These three gaps are exactly why the next hour exists**: keyword search, reranking, and measuring."

### Important things to cover
- Negation **0.90**: embeddings capture topic, not logic.
- Exact IDs **0.77 vs 0.66**: weak on codes, SKUs and names; BM25 will fix this.
- Chunking: 7 docs → **45 chunks**, each with an **ID** (for citations) and a **header** (for context).
- "Vacation days" → **sick leave first, annual leave only third**. Retrieval is fallible.
- Freezer → temperature not found: a semantic gap.

⚠️ **Small difference from the slide:** the slide says sick leave (0.692) was "just ahead of annual leave (0.664)". Live, a working-abroad chunk sits in between, so annual leave is third. Just say: "Live it's even worse: the right answer is only third."

> **On slide 10 (not a demo slide),** quote Lab 2's last experiment (already on screen): "We timed brute-force search over 10,000, 100,000 and 300,000 random vectors: **3.6, 5.7 and 16.9 milliseconds** on this server." The slide shows 2.6 / 25 / 71 ms from a laptop; this VM is faster. Make the point with the memory column instead: "300,000 vectors already take almost **1 GB of RAM**. A hundred million would need hundreds of gigabytes and seconds per query. That's why approximate indexes like HNSW exist, and why for our 45 chunks plain numpy is perfect."

➡️ **Bridge to slide 10:** "Searching 45 chunks is instant. What happens at millions?"

---

## 5. 🖼️ Slide 13 — LIVE DEMO: "A strong default, not magic" (0:45–0:53 · 8 min)
**Lab 3, Experiments 1 and 2** (start the lab on slide 12)

### Start it on slide 12
While you explain the two librarians on slide 12, run it. It takes about 55 seconds, because its last part calls the LLM.
```bash
python -u lab3_hybrid_and_rerank.py
```
The first experiment prints instantly, so you can finish slide 12 with it:
> "Let me show you the merge formula from the slide with simple made-up lists. The meaning librarian returns A, B, C, D. The keyword librarian returns C, E, A, F. Each document gets one over sixty-plus-its-rank from each list, and we add them up."
```text
  A: 0.03227   (dense rank 1, bm25 rank 3)
  C: 0.03227   (dense rank 3, bm25 rank 1)
  B: 0.01613   (dense rank 2, bm25 rank -)
```
> "A and C come out on top, because **both** librarians found them. B was second for the meaning librarian, but the keyword librarian never mentioned it, so it drops. And notice we only used **ranks**, never scores. That's the beauty of it: a cosine of 0.7 and a keyword score of 12 never have to be compared."

### Slide 13: set it up
> "Now the real test, on our documents. We picked five questions, and each one is designed to favour one librarian or the other.
> Two of them contain **exact codes**: *'What is a SEV2?'* and *'Does Atlas meet ISO 3691-4?'*. That should be the keyword librarian's home turf.
> Two are **paraphrases**: *'how long until I get my money back after a work trip'*, where the document actually says 'reimbursed within 10 business days', with no shared keywords; and *'I'm going to be off sick for a week, what paperwork do I need?'*.
> And one mixes both: *'Who signs off on spending $3,000?'*
> For every question we run all three searches (meaning only, keywords only, and hybrid) and report **where the correct chunk landed** in the top 5. Number 1 is perfect; 'miss' means it didn't make the top 5 at all.
> Hybrid uses both librarians, so here's my question: can hybrid ever do *worse* than one of them alone?"

### Walk the output
Scroll to **EXPERIMENT 2**. It matches the slide exactly:
```text
query                                                 dense   bm25  hybrid
What is a SEV2?                                          #1     #2      #1
Does Atlas meet ISO 3691-4?                              #1     #1      #1
how long until I get my money back after a work trip     #3   miss    miss
I'm going to be off sick for a week, what paperwork...   #1     #1      #1
Who signs off on spending $3,000?                        #1     #2      #1
```
> "Let's read it row by row. SEV2: hybrid gets it first. ISO standard: everyone gets it. Sick paperwork: everyone. Three thousand dollars: hybrid first. So on **four out of five**, hybrid matched or beat both. Great.
> Now look at row three, the money-back question. The meaning librarian found it, at **#3**. The keyword librarian **missed** completely: there are no shared words, so it returned junk. And when we merged the two lists, **the keyword junk pushed the good result out of the top five.** Hybrid missed too.
> So yes, hybrid can lose. **It's a strong default, and it's what most production systems use, but it isn't magic.** And honestly, this is my favourite result of the day, because our own data contradicts the simple story. The only way to know what works on *your* questions is to measure on your questions, which is exactly what we'll do in Lab 5."

### Important things to cover
- BM25 = keyword search, strong on codes, numbers and names; dense = meaning, strong on paraphrases.
- RRF merges by **rank only**; documents both retrievers find rise to the top.
- Hybrid matched or beat both on **4 of 5**.
- **The money-back paraphrase:** dense #3, BM25 miss, **hybrid miss**. Noise from one retriever can drown the other.
- Lesson: hybrid is the default, but measure on your own queries.

> **On slide 14 (not a demo slide),** quote Experiment 3 from the same output: "We then retrieved 10 candidates and asked qwen to re-order them. The money-back question jumped from **#10 to #2**: reading the question and passage together, the model saw that 'reimbursed' answers 'money back'."
> ⚠️ The slide says the $3,000 question fell **#1 → #10**. On this VM it **stayed at #1**, although the text the lab prints underneath still mentions a demotion. Say: "On the slide's run, this same reranker took a correct #1 and dropped it to #10. Today it behaved. That's exactly the problem: a small general model is inconsistent, so in production use a dedicated reranker and measure it."

➡️ **Bridge to slide 14:** "Can we rescue that money-back question? Let's get a second opinion."

---

## 6. 🖼️ Slide 19 — LIVE DEMO: "Cited answers, and two kinds of 'no'" (1:20–1:32 · 12 min)
**Lab 4, Experiments 1–3**

### Set it up
> "We've built every piece separately. Now let's run **the whole pipeline**, the online lane from slide 17, end to end. That's DocuMind version 3. For every question it does four things: it runs hybrid search and takes the **top four chunks**; it puts those chunks into the prompt, each wrapped in a tag with its ID; it asks qwen to answer; and then, the part I like most, it **checks every citation** in the answer against the chunks it actually retrieved. If the model cites something we never gave it, we'll catch it."

▶️ **Run:**
```bash
python -u lab4_rag_pipeline.py
```
(About 30 seconds.)

### Experiment 1: what the model actually receives
Scroll to **EXPERIMENT 1**. Show this first; it demystifies everything:
```text
SYSTEM: You answer questions from Lumen Robotics employees using ONLY the provided documents. After each fact, cite the id ...
USER:
<documents>
<doc id="expense_policy#3">
Expense Policy > Approval thresholds
| Up to $500 | Your direct manager |
| $500 – $5,000 | Department head |
...
</documents>
Question: Who approves a $3,000 expense?
```
> "This is RAG with the lid taken off. First the system prompt: *answer using ONLY these documents, cite the ID after every fact, and if the answer isn't there, say exactly 'I couldn't find that in the documents'*. Then the **retrieved chunks**, each with its ID. And the **question comes last**: that's the ordering we learned on Day 2.
> The model doesn't *know* our expense policy. It was never trained on it. We just put the right page in front of it at the moment it needs it. **That's the open-book exam.** And keep that word 'ONLY' in mind; it's going to matter in two minutes."

### Experiment 2: questions the documents can answer
> "Three questions it should be able to answer. Watch two things: is the answer right, and does it cite the right source?"
```text
Q: Who approves a $3,000 expense?
A: Department head approves a $3,000 expense. [expense_policy#3]
   citations: ['expense_policy#3']  (all valid)
Q: I lost my laptop on the train, what should I do and how quickly?
A: You should report the lost or stolen device within 1 hour. [security_policy#2]
Q: Can the Atlas robot carry a 200 kg pallet?
A: No, the maximum payload is only up to 150 kg [atlas_product_faq#2].
```
> "Three out of three. The right fact, the right source in square brackets, and **'all valid'**: every ID it cited is one we actually retrieved. No invented sources, which is the Day 1 fake-paper problem, solved and *checked automatically*.
> And look at the robot question. The document only says 'payload up to 150 kg'. Nobody wrote '200 kg is too much'. The model put the fact next to the question and **reasoned** its way to 'No'. That's what LLMs are good at: reasoning over what's in front of them."

### Experiment 3: two kinds of "no"
> "Now two harder ones. First: *'Which dental insurance provider does Lumen use?'*. That isn't in any of our seven documents. And second: *'What's the hotel limit in Paris?'*. Think back to the start of the session, when I showed you the expense policy. Is the Paris answer in there? What should the bot say?"

(Let a few people answer; some will remember the $220 / $300 rule.)
```text
Q: Which dental insurance provider does Lumen use?
A: I couldn't find that in the documents.
Q: What's the hotel limit in Paris?
   retrieved: ['expense_policy#4', ...]
A: I couldn't find that in the documents.
```
> "Dental: **'I couldn't find that'**. Perfect. It's not in the corpus, and instead of making up an insurance company, it admitted it. That's exactly the behaviour we wanted.
> Paris: it *also* said it couldn't find it, **and that's wrong.** Look at what was retrieved: `expense_policy#4`, the travel section. The answer was sitting right there in the prompt. The policy says $220 a night, or $300 in high-cost cities, and lists them: London, New York, San Francisco, Tokyo, Zurich. **Paris isn't on the list, so the answer is $220.** The model needed one tiny step of reasoning, 'Paris isn't listed, so the standard rate applies', and our strict 'use ONLY the documents' rule scared it into refusing.
> We call that **over-refusal**, and it's a failure just like hallucination, only in the opposite direction. The strict prompt protects us from invented answers, but it costs us correct ones. **The rule cuts both ways.** And both failures (making things up, and refusing things you know) belong in your evaluation set. We'll build that on Day 6."

### Optional, only if you're ahead of time (+3 min): live chat
```bash
python -u lab4_rag_pipeline.py --chat
```
> "Let's take questions from the room."

Good prompts if the room is quiet: *"Can I expense a gym membership?"* (no, it's listed as not reimbursable), *"How fast does Atlas go?"* (2 m/s, 1 m/s near people), *"Who is the CEO?"* (should refuse; it's not in the documents). After each answer, point at `retrieved` and `citations`. Press Enter on an empty line to quit.

### Important things to cover
- The pipeline: hybrid search → top 4 chunks → prompt with IDs → answer → **citation check**.
- Experiment 1: the exact prompt. **Docs first, question last**; the model was never trained on this policy.
- Experiment 2: correct answers, correct citations, **"all valid"**; the 200 kg answer shows reasoning.
- **Correct refusal** (dental) vs **over-refusal** (Paris: the answer was retrieved and still refused).
- Both failure types go into the eval set.

> **On slide 20 (not a demo slide),** quote Experiment 4 from the same output: "In a chat, the user asks *'and what about Tokyo?'*. Alone, that sentence means nothing to a search engine. So we asked qwen to rewrite it using the conversation, and it produced **'hotel limit in Tokyo'**. Search found the travel section, and the answer was **$300**, correctly cited. Honest note: even the raw question found the right chunk here, because the rare word 'Tokyo' matched. A follow-up like 'and is that the same for flights?' has nothing to match at all, and that's where rewriting saves you."

➡️ **Bridge to slide 20:** "People don't ask standalone questions in a chat, though. They ask follow-ups."

---

## 7. 🖼️ Slide 22 — LIVE DEMO: "Which retriever finds the answer first?" (1:39–1:45 · 6 min)
**Lab 5, Experiment 1**

### Set it up
> "So far I've shown you five questions here and three there. That's anecdotes, not evidence. Let's measure properly.
> We have a **test set**, `golden_qa.json`." *(Show it in the editor for 15 seconds.)* "26 answerable questions, and each one is labelled with the document and the exact phrase that answers it. For example: *'How many days of annual leave do full-time employees get?'* should find the leave policy, specifically the phrase '24 days of paid annual leave'.
> Lab 5 runs all 26 questions through all three retrievers and checks where the right chunk lands. And there's **no LLM involved at all**, just search. So it's fast, it's free, and it gives the same answer every time."

Explain the two numbers before running:
> "Two scores. **Recall at k**: out of the 26 questions, for what percentage was the right chunk in the top 1, top 3 or top 5? And **MRR**, mean reciprocal rank: on average, how high was the first correct result? 1.0 means it was always first; 0.5 would mean it was usually second."

> "After what we saw in Lab 3, which one do you expect to win?"

▶️ **Run:**
```bash
python -u lab5_retrieval_eval.py
```
(About 11 seconds; it prints both experiments.)

### Walk the output
```text
config                        R@1    R@3    R@5    MRR   misses@5
dense                         92%   100%   100%   0.96   -
bm25                          92%   100%   100%   0.96   -
hybrid                       100%   100%   100%   1.00   -
```
> "Meaning search puts the right chunk first **92%** of the time. Keyword search also 92%, but here's the interesting bit: they fail on **different** questions, because each librarian has different blind spots. Put them together and **hybrid gets 100%: the right chunk first, every single time.** MRR of 1.00.
> Now look at the top-3 column: **all three hit 100%.** On a small knowledge base like ours, everyone *finds* the answer somewhere in the top three. The real difference is **ranking**, and ranking matters, because the model pays the most attention to what's at the top."

Add the honest caveat (it's on the slide):
> "One caveat, and I want to be upfront about it: our test questions are phrased quite close to the documents, so the numbers look almost perfect. Real users type 'whats teh holiday allownce', or ask two things at once. Add those kinds of questions to your test set and watch these numbers move. That's the point of having one."

### Important things to cover
- A golden test set = real questions labelled with the chunk that answers them (26 here).
- **Recall@k** and **MRR** explained in plain words.
- Dense 92%, BM25 92% (different misses), **hybrid 100%, MRR 1.00**.
- Everyone 100% at top 3: the difference is ranking.
- No LLM needed: tune retrieval first, because it's cheap and deterministic.
- Caveat: questions are close to the docs; real users are messier.

➡️ **Bridge to slide 23:** "That compared retrievers. The same lab has one more experiment, and it's the money slide."

---

## 8. 🖼️ Slide 23 — LIVE DEMO: "Chunking is the #1 lever" (1:45–1:52 · 7 min)
**Lab 5, Experiment 2** (already printed; just scroll down)

### Set it up
> "Same 26 questions. Same hybrid retriever. The **only** thing we change is **how we cut the documents into chunks**. Four ways:
> One: **ours**, structure-aware. Split at each heading, and keep the 'Document > Section' header.
> Two: the naive approach. Cut every **200 characters**, wherever that lands, even in the middle of a word, with no header.
> Three: the same, but with **50 characters of overlap**, so each chunk repeats the end of the previous one.
> Four: don't chunk at all. Each of our seven **whole documents** is one chunk.
> And for each one we also print how many characters get **sent to the model per question**, because that's what you pay for."

> "Which do you think wins? And what's the catch with whole documents?"

### Walk the output
First the top half, the sizes:
```text
  structure-aware (default)        45 chunks, avg 186 chars -> ~743 chars sent to the LLM per question
  fixed 200 chars, no overlap      50 chunks, avg 186 chars -> ~745 chars ...
  fixed 200 chars, 50 overlap      66 chunks, avg 185 chars -> ~740 chars ...
  whole document per chunk          7 chunks, avg 1,331 chars -> ~5,324 chars ...
```
Then the results, matching the slide exactly:
```text
config                        R@1    R@3    R@5    MRR   misses@5
structure-aware (d (45ch)    100%   100%   100%   1.00   -
fixed 200 chars, n (50ch)     81%    88%    96%   0.87   ['q10']
fixed 200 chars, 5 (66ch)     96%    96%   100%   0.97   -
whole document per (7ch)      96%   100%   100%   0.97   -
```
> "Our structure-aware chunks: **100%**. Every answer found first.
> Naive 200-character chunks: **81%**. Same documents, same search engine, and we just cut them badly. Sentences get sliced in half, and so do the answers. It even lost one question completely from the top five: **q10**, *'Can I fly premium economy on a 7-hour flight?'*. The answer, 'premium economy is allowed for flights of 6 hours or more', got cut in two, so neither half matches properly.
> Add 50 characters of overlap: back up to **96%**. The overlap stitches the broken sentences back together. A cheap fix.
> And whole documents: **96%**, which looks fine… until you look back at the top half. Instead of about **740 characters per question**, we're sending about **5,300**. That's **seven times the tokens**, so seven times the cost, slower answers, and more text for the model to get lost in. Remember lost in the middle from Day 2? It 'finds' the answer by sending almost everything."

### Land the punchline
> "So, the same data, the same model, the same search, and the difference between **81% and 100%** came down to *how we cut the text*. **Chunking is the number one lever in RAG.** And the only reason we know that is **because we measured it.** When someone on your team says 'let's switch to a fancier vector database', ask them: have we measured our chunking yet?"

### Important things to cover
- Only the chunking changes; everything else is identical.
- Structure-aware **100%** · naive 200 chars **81%** (q10 split mid-sentence) · overlap **96%** · whole docs **96%**.
- **The hidden cost:** whole docs send ~5,300 vs ~740 characters, **7× the tokens**.
- Always weigh retrieval scores against the tokens you send.
- Chunking is the #1 lever, and you only know because you measured.

➡️ **Bridge to slide 24:** "Last question of the day, and the one your manager will ask: why RAG at all, and not fine-tuning or just a huge context window?"

---

## 9. Quick reference

### Where this VM differs from the slides
| Slide | Slide says | This VM shows | What to say |
|---|---|---|---|
| 9 (and 6) | Sick leave 0.692 just ahead of annual leave 0.664 | Sick leave #1, working abroad #2, annual leave **#3** (0.665) | "Live it's even worse: the right answer is only third." |
| 10 | 2.6 / 25 / 71 ms | 3.6 / 5.7 / 16.9 ms | "This server is faster, but 300K vectors already need ~1 GB of RAM. Now picture 100 million." |
| 14 | $3,000 question fell #1 → #10 after reranking | Stayed at #1 | "Today it behaved; on the slide's run it broke a correct #1. Inconsistent, so measure it." |
| 7, 13, 19, 22, 23 | — | **Identical** to the slides | — |

### If something goes wrong
| Problem | Fix |
|---|---|
| `Ollama not reachable` | `$B/ollama/start-ollama.sh`, wait 3 s, rerun |
| `Model not found` | `ollama list`; if empty, run `stop-ollama.sh` then `start-ollama.sh`. Don't `ollama pull` (the firewall blocks it) |
| `No such file` | You're not in `day 3/labs`, or there's a typo: use Tab-completion |
| A demo hangs | Ctrl-C and open the matching file in `day 3/backup_outputs/`: "here's the rehearsal run, same model" |

### Commands
```bash
B=/app/aitalentquestV3/aitalentquest-aks-fnb/fbs-kscbnj
source $B/labs-env.sh
cd "$B/day 3/labs"

python -u lab1_embeddings_basics.py      # slide 7  (+ quote on slides 8 and 9)   ~1 s
python -u lab2_vector_search.py          # slide 9  (+ quote on slide 10)         ~6 s
python -u lab3_hybrid_and_rerank.py      # start on slide 12 → slide 13 (+ 14)   ~55 s
python -u lab4_rag_pipeline.py           # slide 19 (+ quote on slide 20)        ~31 s
python -u lab4_rag_pipeline.py --chat    # optional, slide 19 (empty line quits)
python -u lab5_retrieval_eval.py         # slides 22 and 23                       ~11 s
```
