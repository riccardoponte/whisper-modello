# whisper-modello

[Italiano](#italiano) | [English](#english)

## Italiano

### Cos'è

Il modello Whisper large-v3-turbo di OpenAI nel formato CTranslate2 per [faster-whisper](https://github.com/SYSTRAN/faster-whisper), ripubblicato come allegato di una release GitHub per poterlo scaricare dove huggingface.co non è raggiungibile.

**Nota:** i file del modello sono nella [release `large-v3-turbo`](https://github.com/riccardoponte/whisper-modello/releases/tag/large-v3-turbo), non nel codice del repository.

### Origine e licenza

- Conversione pubblicata da mobiuslabsgmbh su Hugging Face: <https://huggingface.co/mobiuslabsgmbh/faster-whisper-large-v3-turbo> (a dicembre 2026 l'indirizzo reindirizza a `dropbox-dash/faster-whisper-large-v3-turbo`).
- Modello originale di OpenAI: <https://github.com/openai/whisper>, licenza MIT (vedi [LICENSE](LICENSE)).
- I file non sono stati modificati: gli SHA-256 coincidono con quelli dei file su Hugging Face.

Questo repository non è affiliato a OpenAI né agli autori della conversione.

### File

| File | Dimensione (byte) | SHA-256 |
| --- | ---: | --- |
| `config.json` | 2263 | `b0253ea6c0d3bea6b1e19e91a02acfd3b53f4467362efcb5a3e6b16c9b3a9b7e` |
| `model.bin` | 1617884929 | `e76620f83d5f5b69efd3d87e3dc180c1bd21df9fbebacfd4335e5e1efcc018da` |
| `preprocessor_config.json` | 340 | `7ccc62c6f2765af1f3b46c00c9b5894426835a05021c8b9c01eecb6dfb542711` |
| `tokenizer.json` | 2710337 | `297b13372ac43916285644fb9687add3cc62ee2a1adb60da3dc25cc94c1871fd` |
| `vocabulary.json` | 1068114 | `c69260f2ab26d659b7c398f9a2b2b48ed0df16c3b47d7326782fd9cba71690c1` |

Gli stessi checksum sono in [SHA256SUMS.txt](SHA256SUMS.txt).

### Come scaricarlo (Linux/macOS)

```bash
mkdir -p ~/claude-modelli/whisper/large-v3-turbo
cd ~/claude-modelli/whisper/large-v3-turbo
for f in config.json preprocessor_config.json tokenizer.json vocabulary.json model.bin; do
  curl -L --fail -o "$f" "https://github.com/riccardoponte/whisper-modello/releases/download/large-v3-turbo/$f" || break
done
```

Verifica dei file, nella stessa cartella:

```bash
sha256sum -c <<'EOF'
b0253ea6c0d3bea6b1e19e91a02acfd3b53f4467362efcb5a3e6b16c9b3a9b7e  config.json
e76620f83d5f5b69efd3d87e3dc180c1bd21df9fbebacfd4335e5e1efcc018da  model.bin
7ccc62c6f2765af1f3b46c00c9b5894426835a05021c8b9c01eecb6dfb542711  preprocessor_config.json
297b13372ac43916285644fb9687add3cc62ee2a1adb60da3dc25cc94c1871fd  tokenizer.json
c69260f2ab26d659b7c398f9a2b2b48ed0df16c3b47d7326782fd9cba71690c1  vocabulary.json
EOF
```

Su macOS, se `sha256sum` non è disponibile, usa `shasum -a 256 -c` al suo posto.

### Come usarlo con faster-whisper

```python
from faster_whisper import WhisperModel

model = WhisperModel("percorso/cartella", device="cpu", compute_type="int8")
segments, info = model.transcribe("audio.mp3", language="it")
for segment in segments:
    print(f"[{segment.start:.1f} - {segment.end:.1f}] {segment.text}")
```

Sostituisci `percorso/cartella` con il percorso completo della cartella scaricata. Il simbolo `~` non viene espanso automaticamente.

## English

### What it is

OpenAI's Whisper large-v3-turbo model in CTranslate2 format for [faster-whisper](https://github.com/SYSTRAN/faster-whisper), republished as GitHub release assets so it can be downloaded where huggingface.co is not reachable.

**Note:** the model files are in the [`large-v3-turbo` release](https://github.com/riccardoponte/whisper-modello/releases/tag/large-v3-turbo), not in the repository code.

### Origin and license

- Conversion published by mobiuslabsgmbh on Hugging Face: <https://huggingface.co/mobiuslabsgmbh/faster-whisper-large-v3-turbo> (as of December 2026 this address redirects to `dropbox-dash/faster-whisper-large-v3-turbo`).
- Original model by OpenAI: <https://github.com/openai/whisper>, MIT license (see [LICENSE](LICENSE)).
- The files have not been modified: their SHA-256 hashes match the files on Hugging Face.

This repository is not affiliated with OpenAI or with the authors of the conversion.

### Files

| File | Size (bytes) | SHA-256 |
| --- | ---: | --- |
| `config.json` | 2263 | `b0253ea6c0d3bea6b1e19e91a02acfd3b53f4467362efcb5a3e6b16c9b3a9b7e` |
| `model.bin` | 1617884929 | `e76620f83d5f5b69efd3d87e3dc180c1bd21df9fbebacfd4335e5e1efcc018da` |
| `preprocessor_config.json` | 340 | `7ccc62c6f2765af1f3b46c00c9b5894426835a05021c8b9c01eecb6dfb542711` |
| `tokenizer.json` | 2710337 | `297b13372ac43916285644fb9687add3cc62ee2a1adb60da3dc25cc94c1871fd` |
| `vocabulary.json` | 1068114 | `c69260f2ab26d659b7c398f9a2b2b48ed0df16c3b47d7326782fd9cba71690c1` |

The same checksums are in [SHA256SUMS.txt](SHA256SUMS.txt).

### How to download it (Linux/macOS)

```bash
mkdir -p ~/claude-modelli/whisper/large-v3-turbo
cd ~/claude-modelli/whisper/large-v3-turbo
for f in config.json preprocessor_config.json tokenizer.json vocabulary.json model.bin; do
  curl -L --fail -o "$f" "https://github.com/riccardoponte/whisper-modello/releases/download/large-v3-turbo/$f" || break
done
```

Verify the files, in the same folder:

```bash
sha256sum -c <<'EOF'
b0253ea6c0d3bea6b1e19e91a02acfd3b53f4467362efcb5a3e6b16c9b3a9b7e  config.json
e76620f83d5f5b69efd3d87e3dc180c1bd21df9fbebacfd4335e5e1efcc018da  model.bin
7ccc62c6f2765af1f3b46c00c9b5894426835a05021c8b9c01eecb6dfb542711  preprocessor_config.json
297b13372ac43916285644fb9687add3cc62ee2a1adb60da3dc25cc94c1871fd  tokenizer.json
c69260f2ab26d659b7c398f9a2b2b48ed0df16c3b47d7326782fd9cba71690c1  vocabulary.json
EOF
```

On macOS, if `sha256sum` is not available, use `shasum -a 256 -c` instead.

### How to use it with faster-whisper

```python
from faster_whisper import WhisperModel

model = WhisperModel("path/to/folder", device="cpu", compute_type="int8")
segments, info = model.transcribe("audio.mp3", language="it")
for segment in segments:
    print(f"[{segment.start:.1f} - {segment.end:.1f}] {segment.text}")
```

Replace `path/to/folder` with the full path of the downloaded folder. The `~` symbol is not expanded automatically. Change `language` to match your audio.
