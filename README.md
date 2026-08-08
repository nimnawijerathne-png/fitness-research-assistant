# AI Fitness & Lifestyle Research Assistant

An agentic AI system that helps users research evidence-informed fitness,
nutrition, sleep, and recovery questions by routing queries to specialised
agents, grounding answers in a curated research corpus (RAG), and
self-critiquing its own output before responding.

**Live demo:** [ https://fitness-research-assistant-2s4ap3wig6hcpwzpi2bfmb.streamlit.app/ ] 

## 1. Project Description

People often get fitness and nutrition advice from social media that
contradicts established research or guidelines. This assistant answers
questions by retrieving relevant passages from a curated set of research
summaries covering strength training, cardio, nutrition, sleep, recovery, 
injury prevention, and related topics — then produces a grounded,
cited answer instead of guessing.

## 2. Architecture

![Architecture diagram](docs/architecture.png)

The system has three agents:

1. **Router Agent** — classifies each query as RESEARCH, SMALL_TALK, or
   OUT_OF_SCOPE and decides where it goes next.
2. **Research Agent** — retrieves relevant chunks from a Chroma vector
   store and synthesises a grounded answer.
3. **Critique Agent** — reviews the draft answer against the retrieved
   context and flags any unsupported claims before returning the final
   answer.

### Agentic design patterns used

1. **Router pattern** — `agents/router_agent.py`. Classifies the incoming
   query and decides which downstream agent handles it.
2. **Tool-use / ReAct pattern** — `agents/research_agent.py`. The agent
   calls the retrieval tool (`rag/retriever.py`), and if the first
   retrieval comes back empty, reformulates and retrieves again before
   synthesising an answer.
3. **Reflection / self-critique pattern** — `agents/critique_agent.py`.
   Reviews the draft answer against the exact retrieved context and
   flags claims that aren't supported, appending a visible note if so.

## 3. Agent-to-Agent Communication

![Sequence diagram](docs/sequence.png)

Agents exchange structured messages (defined in `agents/messages.py`)
rather than raw strings:

Each message carries a shared `trace_id` so a single request can be
traced end-to-end across all three agents.

## 4. Model Selection Strategy

| Sub-task | Model (provider) | Why chosen |
|---|---|---|
| Query routing / classification | Llama 3.1 8B Instant (Groq) | Sub-second latency, near-free per call, more than enough reasoning for a 3-way classification |
| Deep research synthesis (final answer) | Llama 3.3 70B Versatile (Groq) | Higher reasoning quality needed to synthesise multiple retrieved chunks into a coherent, accurately-cited answer; worth the extra latency vs the 8B model |
| Fact-checking / critique | Llama 3.1 8B Instant (Groq) | Comparing a draft against its own source context is narrower than generation, so the fast/cheap model is sufficient and keeps this step from adding much latency |

## 5. RAG Pipeline

- **Corpus**: - **Corpus**: 31 original documents covering strength training,
  progressive overload, cardio, macronutrients, protein intake,
  hydration, sleep, recovery, injury prevention, mobility, mental
  health, caffeine, alcohol, aging, supplements, menstrual cycle
  considerations, warm-up technique, post-workout nutrition timing,
  bodyweight/home training, muscle-building nutrition, yoga, common
  fitness myths, wearable device accuracy, plant-based nutrition,
  posture/desk work, and youth exercise guidelines.
- **Chunking strategy**: recursive character splitting, 500 characters
  per chunk with 50-character overlap.
- **Embedding model**: `all-MiniLM-L6-v2` via sentence-transformers.
- **Vector store**: Chroma, persisted and committed to the repo so
  Streamlit Cloud deployment doesn't need to re-run ingestion.
- **Retrieval evaluation**: see [`rag/eval_queries.md`](rag/eval_queries.md).

## 6. Setup Instructions

```bash
git clone https://github.com/nimnawijerathne-png/fitness-research-assistant.git
cd fitness-research-assistant
python -m venv venv
source venv/Scripts/activate
pip install -r requirements.txt
cp .streamlit/secrets.toml.example .streamlit/secrets.toml
python -m rag.ingest
streamlit run streamlit_app.py
```

## 7. Deployment

Deployed on Streamlit Community Cloud at: [ https://fitness-research-assistant-2s4ap3wig6hcpwzpi2bfmb.streamlit.app/ ] 

## 8. Known Limitations

- The critique agent can occasionally be overly literal, flagging
  accurate paraphrases as "unsupported."
- The corpus covers general population guidance only.
- No persistent memory across sessions.
- English-language sources only.

## 9. sample questions list

-Strength training & progression

How much protein do I need per day if I'm doing strength training?
What is progressive overload and why does it matter?
How long does it take to see strength gains as a beginner?
What's the difference between training for strength vs hypertrophy?

-Cardio

What's the difference between HIIT and steady-state cardio for fat loss?
How many minutes of cardio should I do per week?

-Nutrition

What macronutrient ratio is best for building muscle?
Does protein timing actually matter, or just total daily intake?
Is a caloric deficit necessary for weight loss?

-Hydration

How much water should I drink during exercise?
How can I tell if I'm dehydrated?

-Sleep & recovery

How many hours of sleep do I need to recover from workouts?
What's a deload week and when should I take one?
How long should I rest between training the same muscle group?

-Injury prevention & mobility

Should I stretch before or after a workout?
What's the 10% rule for avoiding overuse injuries?

-Supplements

Is creatine safe to take long-term?
Do I need BCAAs if I already eat enough protein?

-Special populations

Should older adults do strength training?
How does the menstrual cycle affect training performance?

-Lifestyle

Does alcohol affect muscle recovery?
Can exercise help with anxiety or depression?

-Testing the other two router branches

Small talk: "Hey, how's it going?"
Out of scope: "What's the capital of France?" or "Can you diagnose my knee pain?"

## 10. Screenshots

![ example](docs/screenshots/1.png)
![example](docs/screenshots/2.png)
![example](docs/screenshots/3.png)
