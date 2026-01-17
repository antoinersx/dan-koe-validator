# Dan Koe Article Validator

A Claude skill that validates and edits your articles to match Dan Koe's distinctive writing style.

## What It Does

This skill turns Claude into a Dan Koe-style editor. Drop in any article, newsletter, or long-form content and get:

- **Scored validation** across 7 dimensions (Voice, Structure, Conviction, Conceptual Depth, Rhythm, Philosophy Alignment, Practical Utility)
- **Line-by-line rewrites** — not vague suggestions, actual edits you can use
- **Clear Pass/Fail verdict** with 7.0/10 threshold
- **Rationale for every change** so you learn the style, not just copy it

## Who Is Dan Koe?

Dan Koe is a creator, writer, and entrepreneur known for his philosophical self-development content. His work spans books (*The Art of Focus*, *Purpose & Profit*), newsletters reaching millions, and courses on building a one-person business.

His style is distinctive:
- Direct second-person address ("you" is the most common word)
- Zero hedging — assertions land as facts, not opinions
- Reframes mainstream concepts through new definitions
- Warm but uncompromising — challenges without condescension
- Structured frameworks readers can actually apply

This skill encodes that voice so your content can match it.

## Installation

### Option 1: Quick Install (Recommended)

1. **Download** the `dan-koe-validator.skill` file from this repo
2. **Open** [claude.ai](https://claude.ai)
3. **Create or open a Project:**
   - Click the **☰ menu** (top left)
   - Click **"Projects"**
   - Either create a new project or open an existing one
4. **Open Project Knowledge:**
   - Inside your project, click the **⚙️ settings icon** (top right)
   - Or click **"Project knowledge"** in the sidebar
5. **Upload the skill:**
   - Click **"Add content"** or drag and drop
   - Select `dan-koe-validator.skill`
   - Wait for upload to complete
6. **Done.** Start a new conversation in the project and ask Claude to validate your content.

### Option 2: Manual Install (If You Want to Customize)

1. **Download** the entire `dan-koe-validator/` folder (contains `SKILL.md` and `references/`)
2. Follow steps 2-5 above, but upload the individual files:
   - `SKILL.md` (required)
   - `references/style-guide.md` (required)
   - `references/validation-examples.md` (required)
3. **Done.** You can now edit these files to customize the validation criteria.

### Verifying Installation

After uploading, start a new chat in the project and type:

```
What skills do you have access to?
```

Claude should mention the Dan Koe validator. If not, check that the files uploaded correctly in Project Knowledge.

> **Note:** Skills only work inside the Project where you uploaded them. If you start a chat outside the project, Claude won't have access to the validator.

## Usage

**Basic validation:**
```
Validate this article in Dan Koe's style:

[paste your article]
```

**Specific requests:**
```
Check if this newsletter intro sounds like Koe
```
```
Rewrite this section with more conviction
```
```
Score this draft and show me what to fix
```

## Output Format

```markdown
## DAN KOE STYLE VALIDATION

### Overall Score: 7.2/10 — PASS

### Dimension Scores
- Voice: 8/10 — Strong second-person, minimal hedging
- Structure: 7/10 — Good flow, could tighten section transitions
- Conviction: 6/10 — Wobbles in paragraph 4, needs stronger assertions
- Conceptual Depth: 8/10 — Solid reframe on "productivity as identity"
- Rhythm: 7/10 — Some paragraphs run long
- Philosophy Alignment: 8/10 — Agency-focused, anti-conformity themes present
- Practical Utility: 7/10 — Framework is clear, could add one more actionable step

### Specific Edits

**Line 12:** "I think the main issue might be..."
→ "The main issue is..."
Rationale: Remove hedging — Koe states observations as facts.

**Line 34:** [paragraph of 6 sentences]
→ [broken into 3 shorter paragraphs]
Rationale: Koe uses 1-3 sentence paragraphs for rhythm and emphasis.

### Verdict
Solid draft. Fix the hedging in the middle section and break up the longer paragraphs. Ready to publish after one more pass.
```

## What's Inside

| File | Purpose |
|------|---------|
| `SKILL.md` | Core workflow, scoring dimensions, output format |
| `references/style-guide.md` | Complete voice rules, anti-patterns, scoring rubrics |
| `references/validation-examples.md` | 15+ before/after edits showing exact transformations |

## The 7 Scoring Dimensions

| Dimension | What It Measures |
|-----------|------------------|
| **Voice** | Second-person address, declarative tone, zero hedging |
| **Structure** | Problem → Amplify → Reframe → Framework pattern |
| **Conviction** | Assertions stated as facts, not opinions |
| **Conceptual Depth** | Redefines terms, introduces memorable frameworks |
| **Rhythm** | Short paragraphs, white space, sentence variety |
| **Philosophy Alignment** | Agency, anti-conformity, entrepreneurship-as-nature |
| **Practical Utility** | Actionable frameworks, not just abstract ideas |

## Style Quick Reference

**Koe always:**
- Opens with bold claim or relatable frustration
- Uses "you" more than "I"
- States observations as facts (no "I think," "perhaps," "maybe")
- Develops every list item into a full paragraph
- Ends with synthesis or soft CTA
- Signs off with "– Dan"

**Koe never:**
- Uses emojis
- Hedges with qualifiers
- Cites academic studies
- Writes undeveloped bullet points
- Uses passive voice
- Entertains for entertainment's sake

## Examples

**Before (generic self-help):**
> I think that maybe one of the reasons people struggle with productivity is that they might not have a clear vision.

**After (Koe voice):**
> People struggle with productivity because they don't have a clear vision. They inherit goals from parents, school, culture — then wonder why discipline feels like torture.

---

**Before (weak opening):**
> Hi everyone! Today I want to talk about something I've been thinking about lately...

**After (Koe voice):**
> Most people set goals they don't actually want.
>
> They inherit them. From parents. From school. From culture. Then they spend years "grinding" toward destinations they never chose.

## Contributing

Found an edge case the validator misses? Have a Koe-ism that should be in the style guide?

Open an issue or PR. The skill improves through iteration — just like Koe would say.

## License

MIT — use it, modify it, share it.

---

*"The path forward isn't complicated. It's just uncomfortable. Start where you are. Build in public. Iterate without permission."*

*– Dan Koe (probably)*
