# TRP 1 – AI Content Generation Challenge Documentation

---

## 1. Environment Setup Documentation

**APIs Configured:**

* **Google Gemini API**: Used for Lyria (instrumental music), Veo (video), and Imagen (images).
* **AIMLAPI**: Used for MiniMax (music with vocals).

**Setup Steps:**

1. Installed **Python 3.10** (side-by-side with Python 3.14) to ensure compatibility with `google-genai==1.50.0`.
2. Cloned the TRP 1 repository:

   ```cmd
   git clone https://github.com/10xac/trp1-ai-artist.git
   cd trp1-ai-artist
   ```
3. Created a virtual environment and activated it:

   ```cmd
   py -3.10 -m venv trp1-env
   trp1-env\Scripts\activate
   ```
4. Installed dependencies:

   ```cmd
   pip install --upgrade pip
   pip install uv
   pip install google-genai==1.50.0
   pip install httpx
   ```
5. Copied `.env.example` to `.env` and added API keys for Google Gemini and AIMLAPI.

**Issues Encountered & Resolution:**

* **Issue:** Python 3.14 caused venv and `google-genai` errors (`types.GenerateVideoConfig` missing).
  **Solution:** Installed Python 3.10 side-by-side; used `py -3.10` to create venv.
* **Issue:** `ensurepip` failure during venv creation.
  **Solution:** Reinstalled Python 3.10 with "Install pip" checked and ran as administrator.

---

## 2. Codebase Understanding

**Architecture Description:**

* **`src/ai_content/`**: Core modules including providers, pipelines, and utility classes.
* **Provider system**: Each AI provider (Lyria, Veo, MiniMax) is registered via `ProviderRegistry`. Providers define generation methods, supported features, and output formats.
* **Pipeline orchestration**: Pipelines coordinate multi-step content generation (prompt → model call → polling → output save).

**Key Insights:**

* Providers are modular — new ones can be added without changing the core CLI.
* Each provider handles **its own async operations** (like video generation).
* Pipelines handle **common tasks**: fetching inputs (images, lyrics), saving outputs, logging, and error handling.
* Presets simplify repeated use of common styles, BPM, aspect ratios, etc.

---

## 3. Generation Log

**Commands Executed:**

1. **Lyria music (instrumental)**

   ```
   uv run ai-content music --style jazz --provider lyria --duration 30
   ```

   **Prompt rationale:** Tested Jazz style as a baseline for instrumental generation.

2. **MiniMax music (with vocals)**

   ```
   echo "Hello world, this is my song" > lyrics.txt
   uv run ai-content music --prompt "soft jazz with piano and vocals" --provider minimax --lyrics lyrics.txt
   ```

   **Prompt rationale:** Combined style prompt with lyrics file to validate vocal generation.

3. **Veo video generation**

   ```
   uv run ai-content video --prompt "sunset over mountains with rivers" --provider veo --duration 5
   ```

   **Prompt rationale:** Natural scene to test text-to-video capability.

   ```

**Results Achieved:**

* Generated **Lyria music WAV file (~1.2 MB, 28s)**


---

## 4. Challenges & Solutions

**Problems Faced:**

* Python version incompatibility with TRP 1 (`types` missing).
* `ensurepip` error when creating venv.
* Veo video generation failing on Python 3.14 + latest GenAI SDK.
* unable to genertate music with vocal and video

**Troubleshooting Steps:**

1. Verified Python versions using `python --version` and `py -3.10 --version`.
2. Reinstalled Python 3.10 cleanly with pip included.
3. Created a fresh virtual environment specifically with Python 3.10.
4. Installed `google-genai==1.50.0` to restore compatibility with TRP 1.

**Workarounds Discovered:**

* Using **Python 3.10** is critical for TRP 1 stability.
* Virtual environment must be recreated if `ensurepip` fails.


---

## 5. Insights & Learnings

**Surprises:**

* The codebase is **highly modular** — adding new providers or presets is straightforward.
* Async handling of video generation is neatly encapsulated.
* The preset system makes generating multiple styles very easy without changing prompts manually.

**Improvements:**

* Update provider system for compatibility with latest GenAI SDK (VideoClient instead of deprecated `types.GenerateVideoConfig`).
* Add clearer logging for durations and file sizes in the CLI.
* Include automated FFmpeg integration for music video bonus.

**Comparison to Other AI Tools:**

* More modular and CLI-friendly than typical Google Colab scripts.
* Easier to experiment with multiple providers and presets in a single environment.
* Offers more structured output handling compared to using raw OpenAI/GenAI SDK calls.

---

**End of Documentation**
