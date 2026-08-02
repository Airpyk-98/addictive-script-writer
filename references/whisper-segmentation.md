# Using Whisper for word-level timestamped transcription

When you need precise synchronization between audio narration and visual segments (e.g., for 5-second chunks that don't cut words), use OpenAI's Whisper model to generate word-level timestamps.

## Installation

```bash
pip install git+https://github.com/openai/whisper.git
```

## Basic Usage (Python)

```python
import whisper
model = whisper.load_model("tiny")  # or "base", "small", etc. for better accuracy
result = model.transcribe("path/to/audio.wav", word_timestamps=True)
```

The `result` dictionary contains:
- `result['text']`: full transcribed text
- `result['segments']`: list of segments, each with:
  - `start`, `end`: timestamps in seconds
  - `text`: segment text
  - `words`: list of words, each with `word`, `start`, `end`, `probability`

## Creating 5-second chunks at word boundaries

```python
import math

words = []
for segment in result['segments']:
    for word in segment['words']:
        words.append({
            'word': word['word'],
            'start': word['start'],
            'end': word['end']
        })

chunks = []
current_chunk = []
current_start = 0.0
current_end = 0.0
target_duration = 5.0  # seconds

for w in words:
    if not current_chunk:
        current_start = w['start']
    current_chunk.append(w)
    current_end = w['end']
    if current_end - current_start >= target_duration:
        chunks.append({
            'words': current_chunk.copy(),
            'start': current_start,
            'end': current_end,
            'text': ''.join([w['word'] for w in current_chunk]).strip()
        })
        current_chunk = []
        current_start = 0.0
        current_end = 0.0

# Add remaining words as final chunk (if any)
if current_chunk:
    chunks.append({
        'words': current_chunk.copy(),
        'start': current_start,
        'end': current_end,
        'text': ''.join([w['word'] for w in current_chunk]).strip()
    })

# Now each chunk can be used as a segment:
# - Text: chunk['text'] (for voice-over prompt or caption)
# - Audio slice: extract from original audio between chunk['start'] and chunk['end']
# - Image prompt: generate based on chunk['text']
```

## Tips

- Use the "tiny" or "base" model for speed; "small" or "medium" for better accuracy if you have time.
- Ensure the audio is mono and sampled at 16kHz for best results (Whisper will resample internally).
- If you have multiple speakers, Whisper still works but may not separate speakers; for diarization, consider more advanced tools.
- Always verify that the transcribed text matches the intended script; correct any errors manually before using for segmentation.