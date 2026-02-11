# Voice Assistant

Local, fully offline voice assistant running on Apple Silicon (M3 Pro, 36GB).

## Architecture

```
Microphone
    |
    v
+----------------------+
|  Moonshine Tiny STT  |  ~26MB, 27M params
|  5x faster than      |  Variable-length encoder
|  Whisper on short     |  No 30s padding waste
|  utterances           |
+----------------------+
    | text
    v
+----------------------+
|  Qwen3-30B-A3B LLM  |  ~17GB Q4, MoE
|  30B total params    |  Only 3B active/token
|  via mlx-lm          |  ~100 tok/s on M-series
+----------------------+
    | text
    v
+----------------------+
|  Qwen3-TTS           |  ~1.7B params
|  via mlx-audio       |  9 built-in voices
|  Voice cloning       |  + natural language
|  supported           |  voice design
+----------------------+
    |
    v
Speaker
```

## Tech Stack

| Component | Model | Framework | Size |
|-----------|-------|-----------|------|
| STT | Moonshine Tiny | moonshine | ~26MB |
| LLM | Qwen3-30B-A3B Q4 | mlx-lm | ~17GB |
| TTS | Qwen3-TTS | mlx-audio | ~3-4GB |

**Total footprint:** ~21GB RAM, ~20GB disk

## Target Hardware

- MacBook Pro M3 Pro, 36GB RAM
- Fully offline — no API keys, no cloud

## Features (Planned)

- [x] Research and select models
- [ ] STT pipeline with VAD (voice activity detection)
- [ ] LLM inference with conversational context
- [ ] TTS output with selectable voices
- [ ] End-to-end voice loop (listen -> think -> speak)
- [ ] Voice cloning from reference audio
- [ ] Tool calling via LLM (optional)

## Getting Started

```bash
# Install dependencies
pip install mlx-audio mlx-lm moonshine

# Download models (first run)
python -m mlx_lm.download --model Qwen/Qwen3-30B-A3B-MLX-4bit
# TTS and STT models download automatically on first use

# Run
python main.py
```

## License

MIT
