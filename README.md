# External Whisper Service (Speaches)

Run whisper inference on a separate machine to isolate memory usage from knowledge-engine.

## Quick Start

### 1. Deploy speaches on another machine (e.g., darkporgs)

Copy this folder to the target machine and run:

```bash
docker compose up -d
```

Test it:
```bash
curl http://localhost:8000/health
# Should return: {"status":"ok"}
```

### 2. Configure knowledge-engine to use external whisper

Set these environment variables before starting knowledge-engine:

```bash
export STT_BACKEND=external
export STT_EXTERNAL_ENDPOINT=http://darkporgs:8000/v1
export STT_EXTERNAL_MODEL=Systran/faster-whisper-large-v3
```

Or add to your `.env` file:
```
STT_BACKEND=external
STT_EXTERNAL_ENDPOINT=http://darkporgs:8000/v1
STT_EXTERNAL_MODEL=Systran/faster-whisper-large-v3
```

Then restart knowledge-engine:
```bash
docker compose up -d worker backend
```

## Available Models

- `Systran/faster-whisper-tiny` - Fastest, lowest accuracy
- `Systran/faster-whisper-base` - Good balance
- `Systran/faster-whisper-small` - Better accuracy
- `Systran/faster-whisper-medium` - High accuracy
- `Systran/faster-whisper-large-v2` - Best accuracy (most VRAM)
- `Systran/faster-whisper-large-v3` - Latest large model

## Testing

Test transcription directly:
```bash
curl -X POST http://darkporgs:8000/v1/audio/transcriptions \
  -H "Content-Type: multipart/form-data" \
  -F "file=@test.mp3" \
  -F "model=Systran/faster-whisper-large-v3"
```

The default `speaches/docker-compose.yml` now boots with `large-v3` unless
overridden via `WHISPER_MODEL`.

## Troubleshooting

**OOM on speaches server:**
- Try a smaller model (tiny/base instead of large)
- Check GPU memory with `nvidia-smi`
- Reduce `WHISPER__TTL` to unload model faster when idle

**Connection refused:**
- Ensure speaches is running: `docker compose ps`
- Check firewall allows port 8000
- Verify endpoint URL includes `/v1` suffix
