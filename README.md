# FATF Compliance Advisor

A two-agent RAG system that answers questions about trade-based money laundering (TBML) from the FATF/Egmont report *Trade-Based Money Laundering: Risk Indicators* (2021). Answers cite the page they came from, and nothing is returned until a human reviewer approves it.

**[Open the notebook](fatf_multi_agent.ipynb)** to read the code with its saved outputs, or [run it in Google Colab](https://colab.research.google.com/github/denislav-kostov/fatf-compliance-advisor/blob/main/fatf_multi_agent.ipynb).

## The problem

An analyst checking a suspicious trade needs to know which official risk indicators it matches, and where they are written. A plain chatbot can invent an indicator, a page or a "suspicious above X%" threshold. This project limits the model to the source document, sends the arithmetic to a tool, and leaves the decision to a person.

## How it works

```mermaid
flowchart LR
    Q([Question]) --> R["Researcher<br/>searches the report"]
    R --> A["Analyst<br/>writes the draft"]
    A --> H{"Human review"}
    H -- approve --> F([Final answer])
    H -- revise + feedback --> A
    H -- reject --> X([No answer sent])
```

| Part | What it does |
|---|---|
| **Researcher agent** | Searches the report and returns facts with page numbers. It never writes the final answer. |
| **Analyst agent** | Writes the answer from those notes only. It calls a calculator tool for invoice prices. |
| **Human review** | LangGraph `interrupt()` pauses the run until the reviewer approves, revises or rejects. |
| **Memory** | A checkpointer keeps each conversation, so follow-ups such as "explain the second one" work. |

**Why two agents?** Finding facts and writing an answer are separate jobs with separate tools and rules. The research notes can be checked on their own, so it is easier to see whether an error came from the search or from the writing.

## Example

> **Question:** An importer's invoice shows 25 USD per unit for a commodity whose market price is 10 USD per unit. How large is the price deviation, and which FATF risk indicators could it match?

Shortened from the saved output:

> **Price deviation:** +150%, over-invoicing of 15 USD per unit.
>
> **Matching indicator:** trade documents display prices not in line with commercial considerations or inconsistent with market value (p. 7).
>
> **Caveat:** the report provides no numerical threshold defining when a price deviation becomes a red flag. A single indicator may not alone warrant suspicion of TBML (p. 4).

In this run the reviewer first sent the draft back and asked for recommended next steps. The Analyst added them, and the second draft was approved. The notebook shows five requests in total, including follow-up questions and a rejected draft.

## Stack

LangGraph and LangChain, Chroma with cosine distance, `all-MiniLM-L6-v2` embeddings, and Qwen4 35B through OpenRouter. Requests are routed only to providers that do not retain or train on the data.

## Run it

1. Open the notebook in Google Colab.
2. Download the report from the [FATF website](https://www.fatf-gafi.org/en/publications/Methodsandtrends/Trade-based-money-laundering-indicators.html) and upload it to the Colab working folder as `Trade-Based-Money-Laundering-Risk-Indicators.pdf`.
3. Add your key to Colab Secrets as `OPENROUTER_API_KEY`. No key is stored in the code.
4. Choose **Runtime > Run all**.

## Limitations

- **Not evaluated at scale.** The notebook demonstrates five requests. There is no test set and no measured accuracy.
- **The demo reviews are scripted** so the run can be repeated. Without `scripted_reviews`, the notebook asks a person.
- **One short document.** The index holds 28 chunks from a 10-page report.
- **Grounding relies on prompts.** The agents are told to use only retrieved text, but no code checks each citation. The human review is the safeguard.
- **Memory is temporary.** `InMemorySaver` is cleared when the session ends.
- **Not a compliance system.** It does not decide whether anyone is laundering money. All examples are fictional.

## About

Individual project for the SoftUni course *AI Agents & Integrations for Developers* (2026). The code is under the [MIT licence](LICENSE). The report belongs to FATF and the Egmont Group and is not redistributed here.
