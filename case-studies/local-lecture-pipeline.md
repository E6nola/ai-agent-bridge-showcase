# Case Study: Local Lecture Transcription Pipeline

## Problem

Manual note-taking and cloud transcription for long university lectures are slow, costly, and send audio files off-device. The target hardware is a laptop with **4 GB VRAM** (GTX 1650).

## Pipeline Split (Deterministic vs. ML/LLM)

| Step | Mechanism | Uses LLM? |
|---|---|---|
| 1. Check audio duration & select model | Media header duration check (`<= 180s` vs. `> 180s`) | No |
| 2. Route output folder | Timestamp matched against course schedule table | No |
| 3. Manage local server lifecycle | HTTP `/health` probe + temporary start/stop | No |
| 4. Speech-to-text | Local `faster-whisper` (CUDA) | STT model only |
| 5. Clean & structure notes | Local `Qwen3.5-4B` (`Q4_K_M`) | Yes (only step) |
| 6. Sync markdown to notes vault | Deterministic file copy | No |

## Why This Works Well

- Keeps the **LLM limited to the single step that needs language synthesis**.
- Automatically unloads the local server after processing so VRAM returns to idle.
- Produces consistent raw timestamped transcripts alongside structured Markdown summaries.
