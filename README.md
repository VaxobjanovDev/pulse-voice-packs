# Pulse voice packs

Speech recognition files for the [Pulse](https://play.google.com/store/apps/details?id=com.gavsiddin.pulse) app. With one of them the phone turns speech into text by itself, with no internet. They are a second place to download from, for when the first one does not answer.

The files are in [Releases](../../releases). They are exact, unchanged copies of the files in `models/` of [TelegramMessenger/TinyASR](https://huggingface.co/TelegramMessenger/TinyASR), revision `0b8ad96c026b90e3d47e20fa2b3d7b0c87a68239`. `SHA256SUMS` lists their fingerprints, and the [workflow](.github/workflows/release.yml) that copies them stops if one does not match.

| File | Languages Pulse uses it for |
| --- | --- |
| `uz.tzf.gz` | Uzbek |
| `en-ru-uk.tzf.gz` | English, Russian |
| `en-es-it-pt.tzf.gz` | Spanish, Portuguese |
| `tr-az.tzf.gz` | Turkish |
| `fr-de.tzf.gz` | German, French |
| `id-ms.tzf.gz` | Indonesian |
| `ar.tzf.gz` | Arabic |
| `silero_vad.onnx.gz` | all of them: tells speech from silence |

## Credits and licences

- The language packs are part of [TinyASR](https://github.com/dkaraush/tinyasr), under the [Apache License 2.0](LICENSE). Its authors trained them mainly on [YODAS v3](https://huggingface.co/datasets/espnet/yodas3) (CC BY 3.0); the Uzbek one together with [kotib.ai](https://kotib.ai/).
- `silero_vad.onnx.gz` is [Silero VAD](https://github.com/snakers4/silero-vad), under the [MIT License](LICENSE-silero-vad).

Pulse did not make these models and is not connected with their authors.
