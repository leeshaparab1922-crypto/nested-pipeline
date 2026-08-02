# Nested Conditional Home Assistant

A smart home-help chatbot that sorts questions in **two steps** instead of one, so it always finds the right manual or info before answering.

## What it does

Imagine a homeowner asks a question. Instead of guessing the answer right away, the system:

1. First figures out the **general topic** — is this about an appliance, insurance, or something else?
2. Then, if needed, figures out the **specific subtype** — for example, which appliance, or what kind of insurance question?
3. Looks up the right document for that exact topic.
4. Writes a clear answer, using a more careful tone if it's a real insurance claim.

This two-step sorting means fewer wrong or vague answers.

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
Each answer gets saved to a file under `output/run_<timestamp>/result.json`.

**As a chat app:**
```bash
uv run python -m streamlit run app/ui.py
```
⚠️ Must be run exactly as `python -m streamlit`, not just `streamlit`, so the app can find its own files correctly.

The chat app has a dropdown to pick apartment/house/rental, remembers your full conversation, and has a "Clear conversation" button. The very first time you open it will be a bit slow, since it has to build the search indexes from the sample PDFs.
