# tiny-model

Encrypted model chunks for m4engine.

## Contents

| File | Description |
|------|-------------|
| `model.manifest.json` | Chunk list with SHA-256 checksums |
| `*.bin` / `*.dat` / `*.sys` | AES-256-GCM encrypted 50 MB chunks |

## Usage

Point m4engine at this directory:

```json
{ "model_dir": "/path/to/tiny-model" }
```

The engine decrypts chunks at startup using keys baked into the binary.  
No plaintext model is ever stored on disk.

## Notes

- Files are tracked with Git LFS.
- The underlying model is [TinyLlama-1.1B-Chat-v1.0](https://huggingface.co/TinyLlama/TinyLlama-1.1B-Chat-v1.0) fine-tuned for intent classification.
- Encryption key material is **not** included here.
