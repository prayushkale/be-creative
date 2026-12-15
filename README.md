# be-creative

An open-source, pure-Markdown AI agent skill that turns empirical creativity science and studio craft into an operational thinking engine—forcing genuine conceptual leaps while demanding unforgiving usability and execution craft.

Works out of the box with **Claude Code**, **Codex**, **Cursor**, **Antigravity / Gemini**, **Windsurf**, **OpenCode**, and any agent that reads `SKILL.md`.

---

## The Core Law

Creativity is multiplicative, not additive:

```text
Creativity = Originality × Effectiveness × Surprise
```

- **High polish + zero surprise** → a competent template (*fails*).
- **High weirdness + broken usability** → an unusable gimmick (*fails*).
- **Ship nothing** unless all three factors clear the bar together.

---

## Before vs. After Comparison

To demonstrate the difference in practice, the **exact same prompt** was given to two fresh, isolated runs of the **exact same AI model**—one without `be-creative`, and one with `be-creative` active in Autonomous Mode:

> *"Build an interactive landing page for **Overprint Press**, an independent risograph & letterpress print studio in Portland—showcasing ink layers, paper stocks, print runs, and a quote/booking flow."*

| Without `be-creative` (Default AI Output) | With `be-creative` |
| :---: | :---: |
| ![Without be-creative — Desktop 1440x900](examples/comparison-sample/screenshots/without-desktop.png) | ![With be-creative — Desktop 1440x900](examples/comparison-sample/screenshots/with-desktop.png) |
| **Classic Tier-2 AI Editorial Template:** warm cream background, dot-eyebrow label, serif marketing hero, 2 side-by-side CTA buttons, 3-stat metric strip, and boxed side widget. | **Bespoke Pressroom Proofing Instrument:** opens straight onto a cast-iron pine-slate proof bed with a draggable high-DPI halftone Canvas sheet, live soy ink drums, Vandercook deboss bite, and a 3-pass mechanical roller sweep. |

### Mobile (`390×844`) Craft Comparison

| Without `be-creative` (Mobile) | With `be-creative` (Mobile) |
| :---: | :---: |
| <img src="examples/comparison-sample/screenshots/without-mobile.png" alt="Without be-creative mobile" width="280" /> | <img src="examples/comparison-sample/screenshots/with-mobile.png" alt="With be-creative mobile" width="280" /> |
| Interactive proof is buried below ~600px of prose, stacked buttons, and metrics. | Clean 2-item header with the interactive proof bed and ink drums front-and-center above the fold (`0px` horizontal overflow). |

Inspect both standalone builds directly in [`examples/comparison-sample/`](examples/comparison-sample/prompt.md).

---

## Installation (Any Agent)

### 1. One-Command Install (Recommended — Skills CLI)

```bash
npx skills add prayushkale/be-creative
```

### 2. Manual / Per-Agent Installation

Copy the `be-creative/` directory into your agent's skills folder:

| Agent / Environment | Global Skills Path | Project-Local Path |
|---|---|---|
| **Claude Code** | `~/.claude/skills/be-creative` | `.claude/skills/be-creative` |
| **Codex / Universal Agent Skills** | `~/.agents/skills/be-creative` | `.agents/skills/be-creative` |
| **Antigravity / Gemini** | `~/.gemini/skills/be-creative` | `.gemini/skills/be-creative` |
| **Cursor** | `~/.cursor/skills/be-creative` | `.cursor/skills/be-creative` |
| **Windsurf / OpenCode / Custom** | Copy `be-creative/` into your configured skills directory, or load `be-creative/SKILL.md` directly | `./be-creative/` |

Quick one-liner using `git` (example for `~/.agents/skills/be-creative`):

```bash
git clone --depth 1 https://github.com/prayushkale/be-creative.git /tmp/be-creative-repo \
  && mkdir -p ~/.agents/skills \
  && cp -R /tmp/be-creative-repo/be-creative ~/.agents/skills/be-creative \
  && rm -rf /tmp/be-creative-repo
```

> **Zero dependencies:** `be-creative` is 100% pure Markdown—no runtime binaries, no API keys, no external network calls.

---

## How It Works

AI models suffer from well-documented **homogenization and RLHF polishing bias**: even when asked to "be creative," they fall back on Tier-1 SaaS tropes (purple/cyan glows, 3-column icon grids) or Tier-2 "prestige AI editorial" monocultures (cream paper, dot-eyebrows, single-word italic headlines, `"No X. No Y. Just Z."` copy).

`be-creative` breaks this lock by enforcing a strict **two-chamber creative loop** backed by three on-demand reference decks:

```mermaid
flowchart LR
    A["Mode Router<br/>Co-Loaded / Diverge-First / Autonomous"] --> B["1. Quarantine Defaults<br/>Ban Tier-1 & Tier-2 slop"]
    B --> C["2. Reframe Problem<br/>Defectology & competing frames"]
    C --> D["3. Novelty Search<br/>Flush ideas #1–3, transform #4–8"]
    D --> E["4. Crystallize Spine<br/>1 unmistakable centerpiece (85/15)"]
    E --> F["5. Reduce & 5-Probe QA<br/>Contrast, 0px overflow & craft"]
```

### 1. Adaptive Mode Router
`be-creative` automatically adapts to how you work:
- **Co-Loaded Mode *(Highest Precedence)*:** When paired with another workflow skill (like `brainstorming` or a dedicated frontend/video builder), it never adds a competing approval pause—it injects its anti-template framing directly into that workflow.
- **Diverge-First Mode *(Open-Ended Exploration)*:** When you ask to rethink, explore, or revamp a concept, it pitches **2–3 structurally orthogonal directions** (different spatial architectures, interaction cores, and material worlds—never color swaps of one layout) with one clear recommendation.
- **Autonomous Mode *(Direct Delivery)*:** When you ask for an immediate finished deliverable (*"build it now"*, *"write the full script"*), it runs the full 5-stage loop silently and ships the strongest finished artifact without printing theory worksheets.

### 2. Strict Open Mode → Closed Mode Separation
- **Open Mode (Steps 1–3):** Explicitly quarantines prepotent AI templates, runs a Defectology audit, flushes obvious ideas #1–#3, and applies structural leap operators before polishing anything.
- **Closed Mode (Steps 4–5):** Locks one commanding **Commander's Intent**, strips decorative filler (*The Reducer*), and verifies 5 binary craft probes—including desktop (`1440×900`) and mobile (`390×844`) responsive discipline for web artifacts and 10-second clarity/rhythm checks for scripts and copy.
- **Earned-Exception Guardrail:** If your explicit brand guidelines mandate dark mode, warm paper, or fixed brand colors, the skill honors them and directs the creative leap into structure, interaction, and framing instead.

### 3. Progressive Disclosure Reference Decks
To keep your agent's context window lean, `SKILL.md` stays compact (~120 lines) and loads specialized decks only when needed:
- [`be-creative/references/operators.md`](be-creative/references/operators.md) — Concrete leap operators (Transformational Rule-Drop, Bisociation, Synectics, SIT Closed-World Templates, TRIZ Contradiction, Morphological Matrix, Oblique Provocations).
- [`be-creative/references/anti-homogenization.md`](be-creative/references/anti-homogenization.md) — Countermeasures for LLM diversity collapse, RLHF polishing bias, design fixation, and the ideation–execution gap.
- [`be-creative/references/domain-lenses.md`](be-creative/references/domain-lenses.md) — Craft playbooks for **Awwwards-caliber web design**, **short video / launch films**, **products & apps**, and **writing, campaigns & pitch narratives**.

---

## Best Ways to Use It

### 1. Choose the Right Prompt Shape
- **Want 2–3 bold concepts before writing code? (Diverge-First):**
  > *"Use `be-creative` to rethink our developer docs homepage—give me 3 genuinely different structural directions before we build."*
- **Want a finished standout build right now? (Autonomous):**
  > *"Use `be-creative` to build a single-page launch site for a mechanical field-recording microphone. Ship the complete working page."*
- **Revamping an existing generic page:**
  > *"This landing page feels like standard AI SaaS slop. Use `be-creative` to break the template while preserving all features and mobile usability."*
- **Writing a launch video, campaign, or product pitch:**
  > *"Use `be-creative` to script a 30-second launch film for our hardware timer—no 'evil smartphone → calm gadget' clichés."*

### 2. Pair It With Domain Skills
`be-creative` is designed to compose cleanly. You can co-load it with a frontend, Three.js, animation, or brainstorming skill—`be-creative` handles the conceptual leap and anti-template critique while deferring build/asset mechanics to your execution skill.

### 3. Share Real Constraints Early
Creativity thrives on concrete material reality. Mention your real audience tension, brand colors (if locked), physical domain details, or target runtime/viewport—`be-creative` will build a bespoke form native to those constraints instead of inventing random gimmicks.

### When NOT to Use It
Do **not** invoke `be-creative` for routine bug fixes, code refactors, standard internal CRUD/admin dashboards, or locked utilitarian specs where boring predictability is the feature.

---

## Repository Structure

```text
.
├── LICENSE
├── README.md
├── be-creative/
│   ├── SKILL.md                          # Core engine, mode router, and 5-stage loop
│   └── references/
│       ├── anti-homogenization.md        # Countermeasures for cross-model AI clichés
│       ├── domain-lenses.md              # Web, video, product, and copy/campaign lenses
│       └── operators.md                  # Structural leap and reframing operators
└── examples/
    └── comparison-sample/
        ├── prompt.md                     # Exact shared prompt for A/B test
        ├── without-skill/index.html      # Arm A: raw model output
        ├── with-skill/index.html         # Arm B: same model with be-creative
        └── screenshots/                  # Verified 1440×900 & 390×844 captures
```

---

## License

[MIT](LICENSE)
