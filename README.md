# Build a Multilingual, Fact-Grounded Article-to-Comic Studio in 8 Cells

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/pritiyadav888/Article-to-Comic/blob/main/Article_to_Comic_Movie_Studio.ipynb)

**Author:** Priti Yadav  
**Powered by:** `gemini-3.8-flash` (scripting, fact-checking & translation) · `gemini-nano-banana-2.1` (2D illustration) · `gemini-omni-1.2-flash` (async motion-comic video)

Turn **any public article URL** into a fact-checked, 16:9 illustrated comic storyboard starring **Ducky**—localized into **English, Spanish, French, German, and Hindi (Devanagari)** for the cost of a single text call, with an optional narrated 10-second finale or full ~1-minute motion comic.

---

## Sample Output Preview (Before You Set Up Billing)

> **1. Character Lock-In (`0_char_sheet.png`)**  
> One model sheet keeps Ducky's goggles, line weight, and colors consistent across every chapter.
>
> ![Ducky Character Reference Sheet]
> <img width="1376" height="768" alt="0_char_sheet" src="https://github.com/user-attachments/assets/a3d00c7e-7414-4e39-be93-42fd08318ef8" />


> **2. Same 2D Art, Five Languages ($0 Extra Image Cost)**
>
> | Hindi Devanagari (`scene_1_hindi.png`) |
> <img width="1376" height="930" alt="hindin" src="https://github.com/user-attachments/assets/d369d5bc-a371-4398-9305-aac7150ef35c" />

> | :---: | :---: |

> **3. Animated Motion Comic (`comic_movie.mp4` / `full_comic_movie.mp4`)**  
> *(Drag and drop `comic_movie.mp4` or `full_comic_movie.mp4` here in GitHub's README editor to embed a playable video player, or display `images/ducky_demo.gif` below.)*
>
> ![Ducky Motion Comic Demo]
> https://github.com/user-attachments/assets/a20cf791-46d0-4a2b-b645-1339b83a3475

> **4. Live Grounding Gate Catch (MIT News *AlgoPilot* Run)**  
> Before spending $0 on image generation, Step 4 caught a subtle AI embellishment in Scene 6 and halted automatically:
> ```text
> ✅ OK   Scene 1–5: grounded
> 🚩 FLAG Scene 6: judge: "paving the way for robot planning" (not in source → halted!)
> ```

---

## Architecture (8 Cells, 1 Grounding Gate)

```text
[1. Setup & Config] ──▶ [2. Clean Article Scrape] ──▶ [3. Schema Storyboard]
 (Colab Secrets,         (Strips nav/cookies,          (gemini-3.8-flash +
  BUDGET_MODE=True)       warns if trimmed)             Pydantic schema)
                                                               │
                                                               ▼
                                                      <4. Grounding Gate>
                                                       ├─ Fail ──▶ Edit JSON / Re-run Step 3
                                                       └─ Pass ──▶ [5. Ducky Character Sheet]
                                                                    (1 image, cached)
                                                                           │
                                                                           ▼
[8. Motion Comic] ◀── [7. 4 Languages (.ZIP)] ◀── [6. Text-Free 2D Frames]
 (Optional, Paid)      (1 text call,               (4–6 images, cached +
  Parallel + FFmpeg)    0 extra image calls)        pixel-measured Pillow captions)
```

---

## What the Pipeline Generates (`inkstream_output/`)

Every stage writes its own reusable artifact to disk so you can inspect, edit, or re-run any step independently:

| Cell | Stage | Generated Output(s) | Cached on Re-Run? |
| :--- | :--- | :--- | :--- |
| **1** | Setup & Config | `PipelineConfig`, `with_retries()`, `Noto` + `libraqm0` + `ffmpeg` | N/A |
| **2** | Clean Scraper | Cleaned `ARTICLE_TEXT` (menus, footers, cookie banners stripped) | N/A |
| **3** | Storyboard | `storyboard.json` (4–6 scenes, `spoken_line`, exact `source_quote`) | Yes (`FORCE_REGENERATE_SCRIPT`) |
| **4** | Grounding Gate | Pass/Flag report (quote match + number check + LLM judge) | Free text gate |
| **5** | Character Sheet | `0_char_sheet.png` (front, 3/4, and 3 expressions on white BG) | Yes |
| **6** | 2D Chapter Art | `clean_frames/scene_X_clean.png` + `english_frames/scene_X_english.png` | Yes (per scene) |
| **7** | Localization | `translations.json`, `localized_comics/{ES,FR,DE,HI}/`, `multilingual_comic_pack.zip` | Yes (`FORCE_RETRANSLATE`) |
| **8** | Motion Comic | `scene_X_clip.mp4`, `comic_movie.mp4` (10s finale), `full_comic_movie.mp4` (~1 min) | Yes (per clip) |

---

## Why I Built It This Way (Engineering Nuances)

Most AI demos work once and break on the second run. Every cell in this notebook addresses a real production failure mode:

1. **Prompts Request, Code Enforces (The Grounding Gate — Step 4):**  
   Writing *"do not hallucinate"* in a prompt is only a request. Step 3 forces the model to return an exact `source_quote` per scene via Pydantic `response_schema`, and Step 4 runs three checks—exact substring quote match, regex number verification, and an independent `temperature=0` LLM fact-checker—**before** you pay for a single image.
2. **Separating Pixels from Words ($0 Multi-Language Scaling — Steps 6 & 7):**  
   Image models still misspell long sentences and can't localize consistently. By generating **text-free** 2D master frames once (`clean_frames/`) and compositing captions in Python (`Pillow` + `Noto` + `libraqm0` for proper Hindi Devanagari conjunct shaping), adding 4 more languages costs **1 text call and 0 image calls**. Text wraps by measured pixel width (`draw.textlength`), and the caption bar resizes dynamically so long German words never overflow.
3. **Locking 2D Identity & Style (Steps 5 & 6):**  
   Generating a plain white-background character sheet first—and passing `[prompt, char_sheet, previous_frame]` sequentially—prevents Ducky's goggles, colors, and line weight from drifting. Explicit `GAPS` rules ban *"cinematic / 3D / bokeh / neon gradients"* so the model doesn't mix a 2D character with a photorealistic background.
4. **Dedicated `spoken_line` for Crisp Video Audio (Steps 3 & 8):**  
   Splitting narration on periods (`narration.split(".")[0]`) breaks on abbreviations like *"U.S."* or *"3.5%"*, and long paragraphs cause video models to mumble. Asking the schema for a dedicated ≤12-word `spoken_line` (opening with *"Hey, I'm Ducky!"* and closing with *"Thank you—stay tuned!"*) produces clean, studio-paced narration.
5. **Idempotent Checkpointing, Parallel Polling & Real Errors (Steps 1–8):**  
   Every paid asset is cached to disk, and API calls use exponential backoff (`2s → 4s → 8s`). In Step 8, all uncached video jobs are submitted in parallel and polled together; if FFmpeg's lossless stream copy fails, it automatically re-encodes and prints real `stderr` diagnostics instead of hiding errors.

---

## Make It Your Own (How to Be Flexible)

You don't have to stick to Ducky, MIT articles, or these four languages. The notebook is designed as a modular template you can adapt in seconds:

* **Before you start:** Double-check that `BUDGET_MODE = True` is set in Cell 1 so you accidentally don't trigger paid video calls.
* **Any Article or Custom Text (Cell 2):** Paste any public URL (even a Markdown link—`sanitize_url()` cleans it). If a site is paywalled or blocks scrapers, bypass `fetch_article_text()` and paste your own notes or blog draft directly into `ARTICLE_TEXT`.
* **Any Host Character & Art Style (Cell 2):** Change `HOST_NAME`, `HOST_IDEA`, and `ART_STYLE` (e.g., *a retro 1960s textbook owl*, *a watercolor fox scientist*, *black-and-white manga robot*). Delete `0_char_sheet.png` and re-run Cell 5 to lock in the new look before rendering panels.
* **Any Language or Script (Cells 1 & 2):** Edit `TARGET_LANGUAGES_CSV` to add Punjabi, Tagalog, Japanese, Arabic, or any language Gemini supports. For non-Latin scripts, install the matching Noto font in Cell 1 (e.g., `fonts-noto-cjk` or `fonts-noto-extra`) and map it in `FONTS` in Cell 6.
* **Any Voice & Video Length (Cell 8):** Choose from 5 built-in `VOICE_PRESET` personas (or type your own custom voice direction) and toggle `SCOPE` between `"Finale only"` (one ~10-second clip) and `"All scenes"` (a full stitched ~1-minute motion comic).
* **Surgical Edits at $0 Cost:** Because every artifact is saved to `inkstream_output/`, you can:
  * Hand-edit a sentence in `storyboard.json` and re-run Cell 3–4 without paying to regenerate the script.
  * Delete just `clean_frames/scene_3_clean.png` and re-run Cell 6 to redraw **only Scene 3** (Scenes 1, 2, 4, 5, 6 reload from disk in <1 second).
  * Swap `text_model`, `image_model`, or `video_model` in one place (`PipelineConfig` in Cell 1) whenever newer Gemini models release.

### Easy Extensions to Try Next
* **Reading-Level Picker:** Add an `AUDIENCE` dropdown (`Age 10`, `High School`, `Expert`) to the Cell 3 prompt.
* **Accessibility Pack:** Save `visual_prompt + narration` as alt-text next to every PNG.
* **Print-Ready Handout:** Combine `english_frames/` or `localized_comics/` into a single-page PDF comic strip with Pillow or ReportLab.
* **Interactive Learning:** Add a 3-question comprehension quiz cell grounded against `ARTICLE_TEXT`.

---

## Real-World API & Credit Usage (What Actually Costs Money)

Building and testing this pipeline end-to-end on **Tier 1 Billing** logged **177 requests**, **101,246 input tokens**, and **870,135 output tokens** across iterative runs—revealing a practical cost breakdown:

* **Video dominates output tokens:** `gemini-omni-1.2-flash` spiked to nearly **600K output tokens** on its own, while `gemini-3.8-flash` (scripting, judging, translation) and `gemini-nano-banana-2.1` (character sheet + 6 panels) were a tiny fraction of total output volume.
* **Real errors happen:** Live testing surfaced `429 TooManyRequests`, `503 ServiceUnavailable`, and `402 PaymentRequired` (when prepayment credits ran out mid-run on Scene 5).
* **How the notebook protects your budget:**
  * `BUDGET_MODE` lets you stop safely before Step 8 so attendees never trigger paid video generation by accident.
  * Disk checkpointing ensures that if you pause, top up credits, or switch from `"Finale only"` to `"All scenes"`, only missing clips are generated.

### Workshop Tracks by Budget

| Track | Cells | Paid API Calls | Best For |
| :--- | :--- | :--- | :--- |
| **Track A: Text & Grounding** | Cells 1–4 | 2 text calls (pennies) | Prompt engineering, Pydantic schemas, and code-enforced fact-checking |
| **Track B: Multilingual Comic** | Cells 1–7 | 1 char sheet + 4–6 images + 1 text call | Complete 5-language `.zip` comic pack |
| **Track C: Motion Comic** | Cell 8 | 1 clip (10s finale) or 4–6 clips (~1 min) | Async video generation (`v1beta`) + FFmpeg stitching |

---

## Quick Start

1. Click the **Open in Colab** badge at the top of this page.
2. Add your Google AI Studio API key in **Colab Secrets** (key icon in the left sidebar) as `GEMINI_API_KEY` and turn on **Notebook access**.
3. Run **Cells 1–7** to generate Ducky's character sheet, 16:9 comic chapters, and `multilingual_comic_pack.zip`.
4. *(Optional)* Set `BUDGET_MODE = False` in Cell 1 and run **Cell 8** to animate the 10-second finale or full movie.

For the full 75-minute workshop guide, troubleshooting table, facilitator notes, and wrap-up quiz, see [`codelab.md`](codelab.md).

---

## Responsible Use & Disclosure

* **Copyright & Derived Works:** A comic generated from someone else's article is a derived work. Always check the source website's terms of use and credit the original author/URL before publishing.
* **Human Review:** The Grounding Gate lowers hallucination risk, but a human should still read the final frames—and have a native speaker review localized captions—before publishing.
* **AI Disclosure:** Authored, tested, and verified by **Priti Yadav**, with portions of documentation and prompt templates drafted with generative AI assistance.
