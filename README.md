```markdown
# Build a Multilingual, Fact-Grounded Article-to-Comic Studio in 8 Cells

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/pritiyadav888/Article-to-Comic/blob/main/Article_to_Comic_Movie_Studio.ipynb)

**Author:** Priti Yadav  
**Powered by:** `gemini-3.8-flash` (text & judging), `gemini-nano-banana-2.1` (2D art), and `gemini-omni-1.2-flash` (async video)

Turn any public article URL into a fact-checked, 16:9 illustrated comic storyboard starring **Ducky**—localized into **Spanish, French, German, and Hindi (Devanagari)** for the cost of a single text call, with an optional narrated motion-comic video.

---

## Sample Output Preview

| Animated Finale (Ducky) | Hindi Localized Chapter ($0 Extra Image Cost) |
| :---: | :---: |
| ![Ducky Motion Comic Demo](images/ducky_demo.gif) | ![Hindi Localized Chapter](images/scene_1_hindi.png) |

*(Upload `ducky_demo.gif` and `scene_1_hindi.png` to `images/` in this repo to display them here.)*

---

## Architecture (8 Cells, 1 Grounding Gate)

```text
[1. Setup & Config] ──▶ [2. Clean Article Scrape] ──▶ [3. Schema Storyboard]
 (Colab Secrets,         (Strips nav/cookies,          (gemini-3.8-flash +
  budget_mode=True)       warns if trimmed)             Pydantic schema)
                                                               │
                                                               ▼
                                                      <4. Grounding Gate>
                                                       ├─ Fail ──▶ Fix & Re-run Step 3
                                                       └─ Pass ──▶ [5. Ducky Character Sheet]
                                                                    (1 image, cached)
                                                                           │
                                                                           ▼
[8. Motion Comic] ◀── [7. 4 Languages (.ZIP)] ◀── [6. Text-Free 2D Frames]
 (Optional, Paid)      (1 text call,               (4–6 images, cached +
  Parallel + FFmpeg)    0 extra image calls)        pixel-measured Pillow captions)
```

---

## Why I Built It This Way (Engineering Nuances)

Most AI demos look great once and break on the second run. Every cell in this notebook solves a real production failure mode:

1. **Prompts Request, Code Enforces (The Grounding Gate — Step 4):**  
   Telling a model *"do not hallucinate"* in a prompt is only a request. Step 3 forces the model to return an exact `source_quote` per scene via Pydantic `response_schema`, and Step 4 verifies quotes, numbers, and an independent LLM fact-checker in code **before** spending a cent on images. (During testing on an MIT News article, this gate caught a subtle, unsupported phrasing in Scene 6 and halted the pipeline automatically.)
2. **Separating Pixels from Words ($0 Multi-Language Scaling — Steps 6 & 7):**  
   Image models still misspell long sentences and can't localize cleanly. By generating **text-free** 2D master frames once and compositing captions in Python (`Pillow` + `Noto` + `libraqm0` for proper Hindi Devanagari conjunct shaping), translating the entire comic into 4 additional languages costs **1 text call and 0 image calls**. Captions wrap by measured pixel width (`draw.textlength`), so long German words never overflow the caption bar.
3. **Locking 2D Identity & Style (Steps 5 & 6):**  
   Generating a plain white-background character sheet first—and passing `[prompt, char_sheet, previous_frame]` sequentially—prevents Ducky's goggles, colors, and line weight from drifting. Explicit `GAPS` exclusions ban *"cinematic / 3D / bokeh"* so the model doesn't mix a 2D character with a photorealistic background.
4. **Dedicated `spoken_line` for Crisp Video Audio (Steps 3 & 8):**  
   Splitting narration on periods (`narration.split(".")[0]`) breaks on abbreviations like *"U.S."* or *"3.5%"*, and long paragraphs cause video models to mumble. Asking the storyboard schema for a dedicated ≤12-word `spoken_line` (opening with *"Hey, I'm Ducky!"* and closing with *"Thank you—stay tuned!"*) produces clean, studio-paced audio.
5. **Idempotent Disk Caching & Retries (Every Paid Step):**  
   Every paid asset (`storyboard.json`, `0_char_sheet.png`, `scene_X_clean.png`, `translations.json`, and `scene_X_clip.mp4`) is cached to `output/`. If an async video job fails on Scene 5 or you hit a transient `429`/`503` error, exponential backoff retries automatically—and re-running skips completed scenes at **$0 extra cost**.

---

## Real-World API & Credit Usage (What Actually Costs Money)

Building and testing this entire pipeline end-to-end on **Tier 1 Billing** logged **177 requests**, **101,246 input tokens**, and **870,135 output tokens** across iterative runs—and revealed a major cost nuance:

* **Video dominates output tokens:** `gemini-omni-1.2-flash` spiked to nearly **600K output tokens** on its own, whereas `gemini-3.8-flash` (scripting/judging/translation) and `gemini-nano-banana-2.1` (character sheet + 6 frames) accounted for a tiny fraction of total output volume.
* **Real errors happen:** Testing surfaced `429 TooManyRequests`, `503 ServiceUnavailable`, and `402 PaymentRequired` (when prepayment credits depleted mid-run on Scene 5).
* **How the notebook protects your wallet:**
  * `BUDGET_MODE = True` is enabled by default in Cell 1 so learners never trigger paid video generation by accident.
  * Because of disk checkpointing, topping up credits or switching `SCOPE` from `"Finale only"` to `"All scenes"` only generates missing clips instead of re-running the whole pipeline.

### Workshop Tracks by Budget

| Track | Cells | Paid Calls | Best For |
| :--- | :--- | :--- | :--- |
| **Text & Grounding Track** | Cells 1–4 | 2 text calls (pennies) | Prompt engineering, Pydantic schemas, and code-enforced fact-checking |
| **Full Illustrated Comic** | Cells 1–7 | 1 char sheet + 4–6 images + 1 text call | Complete 5-language `.zip` comic pack |
| **Motion Comic (Optional)** | Cell 8 | 1 clip (10s finale) or 4–6 clips (~1 min movie) | Async video generation (`v1beta`) + FFmpeg stitching |

---

## Quick Start

1. Click the **Open in Colab** badge at the top of this page.
2. Add your Google AI Studio key in Colab Secrets (key icon in the left sidebar) as `GEMINI_API_KEY` and toggle **Notebook access** on.
3. Run **Cells 1–7** to generate Ducky's character sheet, 16:9 comic chapters, and the 5-language `.zip` pack.
4. *(Optional)* Uncheck `BUDGET_MODE` in Cell 1 and run **Cell 8** to animate the 10-second finale or full movie.

For the full facilitator guide, troubleshooting table, and wrap-up quiz, see [`codelab.md`](codelab.md).

---

## Responsible Use & Disclosure

* **Copyright & Derived Works:** A comic generated from someone else's article is a derived work. Always check the source website's terms of use and credit the original author/URL before publishing.
* **AI Disclosure:** Authored, tested, and verified by **Priti Yadav**, with portions of documentation and prompt templates drafted with generative AI assistance.

```
