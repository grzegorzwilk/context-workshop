---
Date: 2026-12-17
Version: 0.6
Author: Grzegorz Wilk
Status: preparation of a 1-hour workshop
Sources: workshop notes WK-PHY 2026-12-17 (scenario S0–S6, principle P0, Oxygen notes)
People: Grzegorz Wilk (BIMNarrator, BIMLAB), Lorenzo, Danilo, Nino (the Team)
---
	
# CW-PHY: Context Workshop with the Physarium Team

## 1. One sentence

> *In one hour, the BIM Flâneur - an AI, walks through the Spaces of Team's data, The BIM Narrator turns his experience into a story that the Team will follow.*
> ... 
> *Everything that happens, planned or not, becomes a Note.*
	
 - Ask @ to tell something about himself. Name, profession, skills, type of spirit etc
  
## 2. Pitch

- The BIM Flâneur - an AI, first experiences Himself. 
- Team is feeding Him with new experiences
- The BIMNarrator - Grzegorz, tells the story of the Flâneur, and the Team follows it.
- The Flâneur walks its surroundings, a space built from the Team's notes.
- The Team (Lorenzo, Danilo, Nino) adds roles, ways of passing information and words from their mother tongues.
- The rule for the hour is the Imperative of creating Oxygen: every activity becomes a Note.

## 3. Report

```yaml
# ════════════════════════════════════════════════════════════
#   CW - P H Y          C O N T E X T   W O R K S H O P
#   report · 2026-12-17 · v0.6
# ════════════════════════════════════════════════════════════

project:        CW-PHY Context Workshop
goal:           shared context of the Physarium Team in 60 minutes
status:         fact


# ── I.  ORDER OF EXPERIENCE ─────────────────────────────────

experience:
  - step:       1
    who:        BIM Flâneur
    what:       experiences itself

  - step:       2
    who:        BIM Narrator
    what:       tells the story of the Flâneur · the Team follows

  - step:       3
    who:        BIM Flâneur
    what:       walks its surroundings, built from the Team's notes


# ── II.  ROLES ──────────────────────────────────────────────

roles:
  bim_flaneur:
    who:        AI
    does:       walks and connects

  bimnarrator:
    who:        Grzegorz
    does:       turns the walk into a story

  team:
    who:        [Lorenzo, Danilo, Nino]
    does:       follows · builds the space with notes


# ── III.  RULES ─────────────────────────────────────────────

rules:
  - rule:       1
    name:       make a note
    text:       say "make a note … do it" · the words between become a note

  - rule:       2
    name:       Imperative of generating Oxygen
    text:       every activity, planned or not, becomes a note

  - rule:       3
    name:       legal note
    text:       a note is legal when all members approve it (vote for it)
    weight:     number of approvals · the value of its importance


# ── IV.  STATE ──────────────────────────────────────────────

ready:
  - scenario draft
  - note templates
  - BIM_GRAPH 0.0.3 (local) Visual 2D and 3D Interface of Notes Structure

vision:
  - shared set of three files for the Team

risks:
  - consent to record
  - one hour is tight

to_be_decided:
  - on site or online
  - start time
  - who writes the notes?

# ════════════════════════════════════════════════════════ end
```

## 4. How the workshop runs

- Each member of the Team talks to their own model, with this Context loaded. **[fact]**
- The conversation in the room is recorded; Notes are made from the transcription (rule 1: "make a note … do it"). **[fact]**
- At any moment, each member can open door [4] and publish their own Context. **[fact]**
- At the end, each member asks their model for their personal set of three files (door [4]), and the Team shares them. **[fact]**
- The shared set of the whole Team is made from the personal sets after the workshop. **[proposal]**

## 7. Open questions

- [ ] On site or online? **[to be decided]**
- [ ] Start time. **[to be decided]**
- [ ] Who writes the notes: Grzegorz, the model, or each person? **[to be decided]**
- [ ] How does a member approve a note (rule 3): by voice or by a click? **[to be decided]**
- [ ] Note states: one word (legal) or a ladder (registered → scored → legal)? **[to be decided]**
