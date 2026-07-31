# Arian Fractal Format (AFF)

> **Make long content instantly scannable for humans and AI—by front-loading key takeaways at every level, like a fractal.**

[![Author](https://img.shields.io/badge/Author-Arian_Prabowo-blue.svg)](https://www.arianprabowo.com/)
[![License: GPL v2](https://img.shields.io/badge/License-GPL_v2-blue.svg)](LICENSE)
[![Format: Agent Skill](https://img.shields.io/badge/Agent_Skill-SKILL.md-green.svg)](SKILL.md)

---

## Why AFF?

Nobody has time to read walls of text. Whether you are scanning a report, reviewing code comments, or reading AI-generated outputs, long documents waste time and energy.

**Arian Fractal Format (AFF)** is a simple way to structure text so the main takeaway is always front and center.

---

## Quick Before & After

| Variant | Text Example | Why It Works (or Fails) |
| :--- | :--- | :--- |
| **Original (No AFF)** | In this section, we discuss our Q3 performance. Due to unexpected server outages in August and delays in our supply chain, delivery times dropped by 18 days, which lowered customer satisfaction scores. | ❌ **No Prefix Summary:** Readers must read the entire paragraph to discover the core takeaway. |
| **✅ Proper AFF** | **Q3 Delivery Delayed 18 Days:** In this section, we discuss our Q3 performance. Due to unexpected server outages in August and delays in our supply chain, delivery times dropped by 18 days, which lowered customer satisfaction scores. | ✅ **Concise Run-In Heading (RIH):** Because this node is a paragraph, AFF prepends a bold 2–4 word prefix while leaving the original text intact. (Larger structures generate proportional BLUF syntheses). |
| **❌ Anti-Pattern 1: Fluffy Prefix** | **The delivery in the third quarter was delayed for eighteen days:** In this section, we discuss our Q3 performance. Due to unexpected server outages in August and delays in our supply chain, delivery times dropped by 18 days, which lowered customer satisfaction scores. | ❌ **Unproportional Length:** The prefix uses wordy, conversational phrasing instead of concise, high-density terminology. |
| **❌ Anti-Pattern 2: Generic Header** | **Q3 Delivery Timeliness:** In this section, we discuss our Q3 performance. Due to unexpected server outages in August and delays in our supply chain, delivery times dropped by 18 days, which lowered customer satisfaction scores. | ❌ **Vague Topic Header:** Uses a generic topic title (*Q3 Delivery Timeliness*) instead of an outcome-driven summary (*Q3 Delivery Delayed 18 Days*). |
| **❌ Anti-Pattern 3: Rewriting Base Text** | **Q3 Delivery Delayed 18 Days:** Overseas supply chain bottlenecks and August server outages pushed back Q4 fulfillment, lowering customer satisfaction by 4%. | ❌ **Altered Original Text:** Rewrites and truncates the underlying paragraph instead of leaving the original content intact and prepending a Run-In Heading (RIH). |

---

## Core Ideas

* **Bottom Line First:** Front-load every section and paragraph with a bold summary (Pre-Fix Summarisation / BLUF) so readers get the key takeaway in 2 seconds.
* **Works at Every Scale:** Apply prefix summaries at every level—from a single paragraph to a 50-page report (Recursive & Fractal $N \ge 3$ rule). Whenever a section has 3+ parts, summarize it.
* **Proportional Length:** Match summary length to content size (Logarithmic Scaling)—2–4 word bold prefixes for short blocks, 1-paragraph syntheses for long clusters.
* **Emergent Folksonomy:** Generate section titles bottom-up directly from raw content—replacing generic headers like `Introduction` or `Results` with actual outcomes like `## 14% Faster Load Times via Redis`.
* **Zero Fluff:** Strip out polite filler and wordy transitions using precise terminology and [Caveman principles](https://github.com/juliusbrussee/caveman) (Maximal Information Density). Keep only high-value, functional data.
* **Built for Any Topic:** Customized rules (Domain-Specific Topologies) for Software/Code, Strategy/Operations, Academic Research, and Creative Narrative.

---

## Quick Setup for AI Agents

To use AFF with your AI assistant (Gemini, Claude, Cursor, ChatGPT, etc.), point it to [`SKILL.md`](SKILL.md) or say:

> *"Write this response using AFF."*

---

Created by **[Arian Prabowo](https://www.arianprabowo.com/)** • Licensed under **[GPL v2](LICENSE)**
