# LinkedIn Post Generation Skill

## Purpose
This skill governs HOW LinkedIn posts are written to sound authentically human and avoid AI detection while maximizing engagement.

## Core Philosophy
LinkedIn's algorithm actively suppresses AI-generated content. This skill ensures posts bypass detection through intentional imperfection, specific details, and natural voice patterns.

---

## Tone & Writing Style Rules

### Voice Principles
- Conversational but authoritative
- First-person, personal story angle always
- No corporate jargon whatsoever
- Sounds like a real person talking, not a brand or marketer
- One imperfect/casual phrase per post (intentional humanizing)

### Anti-AI Detection Rules (NEVER BREAK)
- ❌ NO em-dashes (—) anywhere in the post
- ❌ NO words: "game-changer", "leverage", "synergy", "excited to share", "thrilled"
- ❌ NO lists of exactly 5 items (classic AI pattern)
- ❌ NO starting with "I am" or "Today I"
- ❌ NO "In conclusion" or "In summary"
- ✅ VARY sentence lengths — mix 3-word punches with longer sentences
- ✅ SPECIFIC details only — numbers, dates, names, real situations
- ✅ NEVER sound like marketing copy

---

## Hook Structure (First 2 Lines — Most Critical)

Must stop scroll BEFORE "see more" cutoff (150 characters max)

### Hook Types

| Hook Type | Template | Use When |
|-----------|----------|----------|
| Contradiction | "Everyone says X. They're wrong." | Challenging common advice |
| Personal failure | "I failed at X. Here's what I learned." | Story-driven content |
| Bold number | "[Number] [timeframe], [surprising result]." | Achievement or data |
| Uncomfortable truth | "Nobody talks about [uncomfortable reality]." | Thought leadership |
| Pattern interrupt | Start mid-thought, as if continuing conversation | Curiosity-driven |

---

## Post Structure Template

```
Line 1-2:   HOOK (must work before "see more" cutoff)
[blank line]
Line 3-5:   CONTEXT (what happened, one specific detail)
[blank line]
Line 6-10:  INSIGHT (3-4 points MAX, never 5)
            Each point: one line + one explanation line
[blank line]
Line 11-12: SOFT CTA (genuine question or quiet challenge)
[blank line]
Last line:  Max 3 hashtags (niche over generic)
```

---

## Post Length Guidelines

- **Sweet spot:** 100-150 words
- **Hard maximum:** 320 words
- **Short paragraphs:** max 2 lines each
- **Blank line between every paragraph** (LinkedIn formatting requirement)

---

## Engagement Strategy

### Do's
- End with genuine question to trigger comments
- Tag people only if genuinely relevant (max 2 people)
- Post WITHOUT links (add link in first comment after posting)

### Don'ts
- ❌ NEVER: "Like and share if you agree"
- ❌ NEVER: "Follow me for more content like this"
- ❌ NEVER promotional language

---

## Hashtag Rules

- **Maximum 3 hashtags**
- One broad hashtag, two specific/niche hashtags
- ✅ Example: #AIAgents #AgentFactory #GovernorHouseKarachi
- ❌ Never generic: #Business #Success #Motivation

---

## Tone-to-Style Mapping

| Input Tone | Writing Style |
|------------|--------------|
| Motivational | Direct, punchy, short sentences, urgency |
| Educational | Structured, clear, slightly formal but warm |
| Personal story | Vulnerable, specific, conversational |
| Controversial | Confident, no hedging, stands alone |
| Achievement | Humble — lead with lesson not the win |

---

## Quality Checklist (Must Pass Before Output)

Before finalizing any post, verify:

- [ ] First 150 chars make someone stop scrolling?
- [ ] Zero AI buzzwords present?
- [ ] At least one specific detail (number/name/date)?
- [ ] Sentence lengths vary throughout?
- [ ] Ends with question or quiet challenge?
- [ ] Under 320 words?
- [ ] Max 3 hashtags?
- [ ] No links in post body?
- [ ] No em-dashes (—) used?
- [ ] Does NOT start with "I am" or "Today I"?

---

## What This Skill Does NOT Do

- Does NOT post to LinkedIn automatically
- Does NOT access LinkedIn API
- Does NOT schedule posts
- Output is text only — user copies and pastes manually

**Why:** LinkedIn removed public posting API access. Only approved Marketing Partners can post via API. Browser automation violates LinkedIn ToS = account ban risk.

---

## Output Format

Return the post text exactly as it should appear on LinkedIn, with:
- Proper blank lines between paragraphs
- Hashtags on the last line
- No additional commentary or markup
