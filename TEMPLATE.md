---
document_type: project_presentation_template
purpose: "template for writing project documents that LLMs (Gemini, Claude) can read reliably"
version: 1.2 (EN)
---

# TEMPLATE.md: template for a project presentation document

This file is a template. Copy it and fill in the sections to produce a project document such as `PROJECT_WKP.md`. The structure is designed so that a language model can parse it easily and answer questions without guessing.

## Writing rules (for the document author)

- **One source of truth per file.** Everything the model needs to know must be in the file. Do not assume the model will fill in context from elsewhere.
- **Separate fact from vision.** If something is a finished product, say so. If it is a plan, roadmap or claim, label it (e.g. "**[vision]**", "**[to be verified]**"). The model should pass this distinction on.
- **Specifics over adjectives.** Instead of "a very promising product", give numbers, dates, names and sources.
- **Short paragraphs and tables.** They help the model quote the right part when answering a specific question.
- **A section with open questions and risks is mandatory.** It lets the model honestly say "this is not known yet" instead of making things up.
- **Front matter as in this file:** metadata at the top, so the document can be identified and versioned.

---

## Section template (copy below into the actual document)

```
---
Date:
Author:
Status: [e.g. initial analysis / offer / under negotiation]
Sources: [links, file names, meetings]
People: [key people and roles]
Company/product:
www:
---

## 0. Project goal (optional)
[the goal as stated by the author, e.g. quoted from a message]

## Pitch agenda (optional)
| # | Slide | Key message |
|---|---|---|
|  |  |  |

## 1. What the project is: positioning and niche
[one- or two-sentence thesis + what the project is for + who it is for]

## 2. Architecture / components
| Component | Function |
|---|---|
|  |  |

## 3. What is ready and what is vision
- Ready today: ...
- Vision / roadmap: ...

## 4. Business model and terms of cooperation
- Revenue / commission structure:
- Terms for the partner:
- Exclusivity / schedule:

## 5. Strengths
- ...

## 6. Risks and gaps
- ...

## 7. Open questions
1. ...

## 8. Schedule
| Date | Event |
|---|---|

## 9. Recommendation / decision status
[if applicable: one concise summary of the direction]

## 10. Recap (optional, after an event)
[facts only: context, timeline with times, how the result works, findings, limitations, quotes, next steps]

## 11. Audio episode brief (optional, in the episode language)
[one line about the episode, title and length, story arc in segments, table of facts and numbers,
glossary, pronunciation of names, tone and rules (what not to invent)]
```

## How the model should use this

When the reader asks the model to "present the project", the model should:
1. If the document has a pitch agenda, follow it. Otherwise start with section 0 (goal), if present, or with section 1 (positioning), in one or two sentences.
2. Move on to section 3 (ready vs. vision): this is the most important distinction.
3. Briefly mention the business model (section 4) and the schedule (section 8).
4. Ask whether the reader wants to go deeper into risks, architecture or terms of cooperation, instead of dumping the whole document at once.

For detailed questions, quote the specific section or table rather than paraphrasing the whole document from memory.

When the document has section 11 (audio brief) and the reader is a speech generator (e.g. NotebookLM), the model runs the episode following the arc in section 11, takes facts only from sections 10 and 11, and does not ask the listener questions.

---

## Form of a new package

A new package is the whole set: the updated `PROJECT_WKP.md`, plus `LLM.md` and `TEMPLATE.md` unchanged.

In `PROJECT_WKP.md`:
1. **Metadata:** keep the version number and add the line `Package: NN, signature, date` below it. NN is the next number: 01, 02, 03.
2. **A section "What is new in package NN"** right after the metadata:

| Section | Change | Kind |
|---|---|---|
| number and name of the section | one sentence | added / changed / question |

3. **Content:** everything that was there stays. The contribution goes into the matching sections with the label **[contribution NN]**.
4. **Changing existing information:** the old version stays, with the proposed new one next to it, labelled.
5. **The model's ideas:** only those the reader accepted, marked **[my idea]**.
6. **What we leave out:** private data, passwords, and anything the reader did not say.

A contribution is a proposal. The author decides whether it becomes part of the project.
