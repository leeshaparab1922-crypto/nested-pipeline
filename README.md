# Nested Conditional Home Assistant

A smart home-help chatbot that sorts questions in **two steps** instead of one, so it always finds the right manual or info before answering.

## What it does

Imagine a homeowner asks a question. Instead of guessing the answer right away, the system:

1. First figures out the **general topic** — is this about an appliance, insurance, or something else?
2. Then, if needed, figures out the **specific subtype** — for example, which appliance, or what kind of insurance question?
3. Looks up the right document for that exact topic.
4. Writes a clear answer, using a more careful tone if it's a real insurance claim.

This two-step sorting means fewer wrong or vague answers.

## Flowchart

```mermaid
flowchart TD
    A[Homeowner question] --> B{What type of question?}

    B -->|Appliance| C{Which appliance?}
    B -->|Insurance| D{Coverage or active claim?}
    B -->|General| E[Answer from general knowledge]

    C -->|Kitchen| F[Look up kitchen manual]
    C -->|Laundry| G[Look up laundry manual]
    C -->|HVAC| H[Look up HVAC manual]

    D -->|Coverage question| I[Look up policy document]
    D -->|Active claim| J[Look up policy + flag for careful tone]

    E --> K[Write final answer]
    F --> K
    G --> K
    H --> K
    I --> K
    J --> K

    K --> L[Answer sent to homeowner]
```

*(This renders automatically as a diagram on GitHub — no extra tools needed.)*

## How the question gets sorted

**Step 1 — Big category** (3 options):
- Appliance
- Insurance
- General (no filing needed)

**Step 2 — Only for Appliance or Insurance:**

If it's an **appliance** question, the system narrows down to:
- Kitchen (fridge, oven, dishwasher)
- Laundry (washer/dryer)
- HVAC (heating/cooling)

If it's an **insurance** question, the system narrows down to:
- Just asking what's covered (informational)
- An active claim (something happened and needs real help)

**General** questions skip straight to an answer — no manual lookup needed.

## What happens after sorting

- For appliance and insurance topics, the system searches the right manual or policy document and pulls out the most relevant passages.
- For an active insurance claim, it also flags the conversation so the final answer is extra careful and step-by-step, not casual.
- Every path — appliance, insurance, or general — ends up at the same final step, which writes the answer using whatever information was found.

## What information the system keeps track of

- The conversation so far
- Whether the home is an apartment, house, or rental
- Which big category the question falls into
- Which appliance subtype (if relevant)
- Which insurance subtype (if relevant)
- The retrieved manual/document passages
- Whether this needs extra-careful claim handling

## How the document lookup works

- Manuals and the policy document are loaded page by page, so page numbers can be mentioned in the answer (like "see page 5 of your manual").
- Documents are split into small chunks (about 800 characters, slightly overlapping) so the search can find the most relevant bits.
- Each chunk is turned into a searchable format using a small embedding model.
- The top 4 most relevant chunks are pulled in for each question.
- There are 4 source documents total: kitchen manual, laundry manual, HVAC manual, and insurance policy — the insurance ones share the same policy document.

Source files:
```
data/manuals/kitchen.pdf
data/manuals/laundry.pdf
data/manuals/hvac.pdf
data/manuals/policy.pdf
```

## Example

**You ask:**
> "My dryer stopped heating up, what should I check?"

**It answers:**
> "For a house resident: a dryer that runs but doesn't heat is usually caused by a tripped thermal fuse, a clogged lint vent, or a faulty heating element. Start by cleaning the lint trap and vent, then check the thermal fuse — replace it if it's blown."

## Project checklist

- [ ] Basic project setup (config files, `.gitignore`, etc.)
- [ ] `.env` file for API key
- [ ] Settings file with paths to all manuals/policy doc
- [ ] Document loader (loads PDFs, splits into chunks, builds searchable index, tags page numbers)
- [ ] Shared state definition (tracks everything the conversation needs)
- [ ] Shared classifier builder (reused by all 3 sorting steps)
- [ ] Step 1 sorter (decides: appliance / insurance / general)
- [ ] Appliance sorter + 3 lookup nodes (kitchen, laundry, HVAC)
- [ ] Insurance sorter + 2 lookup nodes (coverage question, active claim)
- [ ] General-question node (no lookup needed)
- [ ] Final answer-writing node
- [ ] Graph that connects everything together
- [ ] Simple command-line way to run it
- [ ] Example outputs for all 6 possible paths
- [ ] Chat-based web interface (with a dropdown for apartment/house/rental and a "clear conversation" button)

## Setup

Needs Python 3.13+ and `uv`.

```bash
uv sync
cp .env.example .env
# then add your API key to .env
```

## Running it

**From the command line:**

```bash
uv run python -m app.main "My dryer stopped heating up, what should I check?" --household-type house
```

Each run appends the AI response to the conversation state, prints the final answer, and persists the full final state as JSON under `output/run_<timestamp>/result.json`, following the same convention as the `recipe-parallel-graph` project.

**As a chatbot UI:**

```bash
uv run python -m streamlit run app/ui.py
```

> ⚠️ Must be run as `python -m streamlit`, not the bare `streamlit` command, so the app is invoked from the project root and `app` resolves as a package (Streamlit puts the script's own directory on `sys.path`, not the invocation cwd).

The UI has a sidebar dropdown for `household_type` (apartment / house / rental) and a chat window that keeps the full conversation history in `st.session_state`, so follow-up questions carry prior turns the same way `messages` accumulates in the graph. A **"Clear conversation"** button resets the session. The first load is slower than subsequent ones, since all four FAISS indexes are built from the sample PDFs at import time.

## About

A LangGraph pipeline for a home assistant with two-level nested conditional routing — appliance/insurance/general, then subtype-specific classifiers — before RAG retrieval from FAISS-indexed manuals/policy docs and a tone-appropriate LLM answer. Includes a CLI entrypoint and a Streamlit chatbot UI.
About
A LangGraph pipeline for a home assistant with two-level nested conditional routing — appliance/insurance/general, then subtype-specific classifiers — before RAG retrieval from FAISS-indexed manuals/policy docs and a tone-appropriate LLM answer. Includes a CLI entrypoint and a Streamlit chatbot UI.
