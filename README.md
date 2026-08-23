# Task 1 – Business Thinking & Prompting (Jeen AI – Home Assignment)

Three AI use cases for **ISSTA (איסתא)**, Israel's largest private travel network, presented as a Hebrew-language
slide deck: [`AI-Driven_Travel_Campaign_Generator_(9).pptx`](<AI-Driven_Travel_Campaign_Generator_(9).pptx>).

## The 3 use cases

| # | Use case | Folder | What it does |
|---|---|---|---|
| 1 | **Post-Call Analysis Engine** | [`ISSTA Post-Call Analysis Engine/`](<ISSTA Post-Call Analysis Engine>) | Turns a raw, imperfect speech-to-text call transcript into a structured CRM record — trip requirements, sales signals, complaint handling and follow-up actions — while redacting PII (ID numbers, card details) and flagging prompt-injection attempts found inside the transcript. Cuts CRM data-entry time from ~5 minutes to seconds per call. |
| 2 | **Campaign AI** | [`ISSTA Campaign AI/`](<ISSTA Campaign AI>) | Turns one raw deal/brief into a full multi-channel, multi-audience ad campaign (Facebook/Instagram, Google Search, WhatsApp/SMS, TikTok) — four distinct psychological angles (families, couples, young adults, seniors), Israeli consumer-law-compliant price disclosures, and matching AI image prompts. |
| 3 | **Tessi — the AI Travel Agent (bot)** — *the deep-dive use case* | [`Tessi ISSTA’s AI Travel Assistant/`](<Tessi ISSTA’s AI Travel Assistant>) | An agentic bot ("The Agent's Brain") that qualifies a customer's trip needs in conversation, then reasons over several tools — flight availability, contracted-hotel search, dynamic package pricing — to assemble and quote a complete vacation package, with guardrails (no medical/legal/financial advice, no unverified policy claims) and a defined escalation-to-human policy for cancellations, complex B2B requests, or 10+ passenger groups. |

Each folder contains: the full system prompt (`.txt`), two Google AI Studio conversation screenshots, and a short
demo video.

## LLM model selection

Compared three candidate models (`GPT-5.6 Sol` / `GPT-5.6 Terra` / `GPT-5.6 Luna`) for the Tessi agent specifically.
**Chosen: GPT-5.6 Terra** — a standard-routing model that matched Sol's task score (50.4 vs 53.6) at a fraction of
the cost, and avoided Luna's 41.3% failure rate on long-conversation memory for complex, multi-tool bookings. Smart
routing sends 94% of requests to Terra and only the ~40% costliest/most-complex bookings up to Sol.

## Bot creation & practical implementation

Tessi's full system prompt was written for one of **Gemini's free models** and run directly in **Google AI Studio**;
two example user conversations are captured as screenshots in
[`Tessi ISSTA’s AI Travel Assistant/`](<Tessi ISSTA’s AI Travel Assistant>).

## Research process

Started from ISSTA's public financial disclosures to identify the core business tension (a full flight inventory
that goes unsold hurts as much as an unsold seat), which shaped the 3 use cases around that single funnel: call →
campaign → booking. Model selection was based on a benchmark comparison across the GPT-5.6 family. Prompts were
stress-tested with 22 adversarial scenarios in Google AI Studio (PII leakage, prompt injection) before finalizing
the guardrail and escalation-to-human policy in Tessi's prompt.

## Notes

- Per the assignment requirements, the presentation itself is written in Hebrew; the prompts are in English/Hebrew
  as authored for their respective target models.
- Demo videos (`.mp4`) are included in this repo for convenience; the presentation also links to them directly.
