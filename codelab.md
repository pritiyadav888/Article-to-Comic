author: Priti Yadav
summary: Build a multilingual, fact-grounded article-to-comic studio in 8 Colab cells using Gemini.
id: article-to-comic
categories: ai, python, gemini
environments: Web
status: Published
feedback link: https://github.com/pritiyadav888/Article-to-Comic/issues

# Build a Multilingual, Fact-Grounded Article-to-Comic Studio in 8 Cells

## Overview
Duration: 5:00
![Meet Ducky — Your Comic Host](images/0_char_sheet.png)

In this workshop, you will build a production-style Python pipeline in **Google Colab** that turns any public article URL into a fact-checked, 16:9 illustrated comic storyboard starring **Ducky**—localized into **English, Spanish, French, German, and Hindi** for the cost of a single text call, with an optional narrated motion-comic video.

### What you'll build
* A clean article scraper that strips menus, footers, and cookie banners.
* A **Pydantic schema-validated storyboard** with exact source quotes.
* A **Code-Enforced Grounding Gate** that catches hallucinations *before* you pay for images.
* A locked 2D character sheet (`0_char_sheet.png`) and text-free 16:9 comic frames.
* Pixel-measured multilingual captions (`multilingual_comic_pack.zip`) at **$0 extra image cost**.
* An optional 10-second finale (`comic_movie.mp4`) or full ~1-minute motion comic (`full_comic_movie.mp4`).

### Prerequisites
* A Google account to run Google Colab.
* A **Gemini API Key** from Google AI Studio (Tier 1 billing recommended if running Steps 5–8).

## Step 1: Open the Notebook & Add Your API Key
Duration: 5:00

1. Open the interactive workshop notebook in Google Colab:
   [Open in Colab](https://colab.research.google.com/github/pritiyadav888/Article-to-Comic/blob/main/Article_to_Comic_Movie_Studio.ipynb)
2. In the left sidebar of Colab, click the **Secrets (key icon)**.
3. Click **+ Add new secret**.
4. Set **Name** to `GEMINI_API_KEY` and paste your Google AI Studio key into **Value**.
5. Toggle **Notebook access** ON.

Positive
: **Security best practice:** Never paste your API key directly into a code cell. Using Colab Secrets keeps it safe when you share or save your notebook.

## Step 2: Run Setup & Check Budget Mode (Cell 1)
Duration: 3:00

Run **Cell 1 (`1. Setup, Configuration & Retry Helper`)**.

This cell installs `google-genai`, `pillow`, `beautifulsoup4`, `pydantic`, `fonts-noto-core`, `libraqm0` (for Hindi Devanagari shaping), and `ffmpeg`. It also defines `PipelineConfig` and an exponential-backoff retry helper (`with_retries`).

* Keep **`BUDGET_MODE = True`** checked while running Steps 1–7 so you don't accidentally trigger paid video generation.
* When you are ready for Step 8 (video), uncheck `BUDGET_MODE`, re-run Cell 1, and then run Cell 8.

## Step 3: Scrape an Article & Customize Ducky (Cell 2)
Duration: 5:00

Run **Cell 2 (`2. Paste Any Article URL & Customize Ducky's Style`)**.

You can use the default MIT News article or paste any public URL. You can also customize:
* `HOST_NAME` and `HOST_IDEA` (swap Ducky for any mascot you want).
* `ART_STYLE` (e.g., indie comic book, watercolor, manga).
* `TARGET_LANGUAGES_CSV` (default: `Spanish, French, German, Hindi`).

## Step 4: Generate Storyboard & Pass the Grounding Gate (Cells 3–4)
Duration: 10:00

1. Run **Cell 3** to generate a structured 4-to-6 scene `storyboard.json` using `gemini-3.8-flash` and Pydantic `response_schema`. Each scene includes a dedicated short `spoken_line` and an exact `source_quote`.
2. Run **Cell 4 (`Grounding Gate`)**. Before spending anything on images, the code checks:
   * Exact substring match of every `source_quote` against the article.
   * Regex verification of every number/percentage.
   * An independent `temperature=0` LLM fact-checker.

Negative
: If any scene is flagged (`🚩 FLAG`), the pipeline halts automatically. Double-click `inkstream_output/storyboard.json` in the Colab Files sidebar, fix the flagged line, press **Save**, and re-run Cells 3 and 4 at $0 cost.

## Step 5: Lock Identity & Render 2D Frames (Cells 5–6)
Duration: 10:00

1. Run **Cell 5** to generate `0_char_sheet.png` on a plain white background using `gemini-nano-banana-2.1`.
2. Run **Cell 6** to render text-free 16:9 panels (`clean_frames/`). Each panel receives the character sheet and the previous panel so Ducky's goggles, colors, and line weight stay consistent.
3. Python (`Pillow`) measures pixel widths (`draw.textlength`) and adds crisp English captions to `english_frames/`.

Positive
: **Idempotent caching:** Every image is saved to `inkstream_output/`. If you want to redraw just Scene 3, delete `clean_frames/scene_3_clean.png` and re-run Cell 6—all other scenes reload from disk at $0 cost.

## Step 6: Localize into 4 More Languages at $0 Image Cost (Cell 7)
Duration: 5:00

Run **Cell 7** to translate all captions into Spanish, French, German, and Hindi in a single text call, then composite them onto your saved text-free frames.

* Open the Colab Files sidebar and download **`multilingual_comic_pack.zip`** to keep all localized chapters.

## Step 7: Optional — Animate the Motion Comic (Cell 8)
Duration: 10:00

1. Scroll back to **Cell 1**, uncheck **`BUDGET_MODE`**, and re-run Cell 1.
2. In **Cell 8**, pick a `VOICE_PRESET` and choose your `SCOPE`:
   * **`Finale only`**: Animates just the final scene into a ~10-second `comic_movie.mp4`.
   * **`All scenes`**: Animates all scenes in parallel and stitches them with FFmpeg into `full_comic_movie.mp4`.
3. Download your `.mp4` from `inkstream_output/` before your Colab session resets.

## Congratulations!
Duration: 2:00

You built a fact-grounded, disk-cached, multilingual Article-to-Comic studio.

### Next steps
* Try swapping `HOST_IDEA` and `ART_STYLE` in Cell 2 to create your own custom mascot.
* View the full source repository and real-world API token breakdown on [GitHub](https://github.com/pritiyadav888/Article-to-Comic).
