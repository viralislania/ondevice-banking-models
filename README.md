# ondevice-banking models

The models of record for [ondevice-banking](https://github.com/viralislania/ondevice-banking), kept out of the code
repository so it stays small. Each zip holds one release folder of the code repository's `ml/artifacts/releases/`
(git-ignored there); unzip it in that folder.

## Getting them

From the code repository, `flutter_app/banking_app/tool/fetch_models.sh [muril-reply|muril|single|all] [--checkpoints]`
downloads the releases named in `tool/current_models.json` into `ml/artifacts/releases/` (a sparse clone of only the
folders needed, every zip checked against `SHA256SUMS`); `tool/device_run.sh` runs it when a release is missing.
`tool/sync_models.sh <profile>` then copies them into the app's `assets/`, and `flutter run` builds with them.

## On-device models (`releases/`)

What the app bundles: `flutter_app/banking_app/tool/sync_models.sh` copies them from `ml/artifacts/releases/` and checks
every file against the release's hashes, with no Python.

| zip | model | inside | model file sha256 |
|---|---|---|---|
| `muril-nlu_v4_20261221.zip` | MuRIL NLU, round 5 on schema v4 (STB Noyo, 29 intents), weight-only INT8 (data `data_v4_20261221`); the MuRIL model of record. The POC app loads it | `model.tflite` and the files the app bundles | `model.tflite` `35f2b67ee6726e5f3f02a905d74d8a3db3212dd268b529a6fd41c7723b495907` |
| `gemma270-reply_v4_20261219.zip` | Gemma 3 270M reply model v12, INT8, schema v4 rows (STB Noyo, data `data_v4_20261219`); superseded, kept while the STB app may bundle it | `RELEASE.json`, `litertlm/model.litertlm`, and the `manifest.json` and `gazetteer.json` the app bundles beside it | `model.litertlm` `3ae1d1d203a1426432ef08fc5e5bb936cd7bb47fabe30efad8b569d675f21d4b` |
| `gemma270-reply_v4_20261224.zip` | Gemma 3 270M reply model v16, INT8, schema v4 rows (STB Noyo, data `data_v4_20261224`); superseded by v18, kept while the POC app loads it | `RELEASE.json`, `litertlm/model.litertlm`, and the `manifest.json` and `gazetteer.json` the app bundles beside it | `model.litertlm` `d1c6de75d0c54cacaf39538c50bcfc663d8813b4723ca3597365466459138679` |
| `gemma270-reply_v4_20261228.zip` | Gemma 3 270M reply model v18, INT8, schema v4 rows (STB Noyo, data `data_v4_20261228`); the reply model of record (the reply gate passes on all 3 seeds; not yet run on a phone) | `RELEASE.json`, `litertlm/model.litertlm`, and the `manifest.json` and `gazetteer.json` the app bundles beside it | `model.litertlm` `111b732368065fb356920aad65e74872ac7e4bf2a1c857e3b7ff37176d27861d` |

```bash
cd <code repo>/ml/artifacts/releases
unzip <this repo>/releases/muril-nlu_v4_20261221.zip
unzip <this repo>/releases/gemma270-reply_v4_20261219.zip
unzip <this repo>/releases/gemma270-reply_v4_20261224.zip
unzip <this repo>/releases/gemma270-reply_v4_20261228.zip
```

## Training checkpoints

None are stored here at the moment.

`releases/SHA256SUMS` hashes the whole zips. All the models are `releasable: false`; what each
scored is in the code repository's `docs/markdown/02-architecture/model-of-record.md`.

When a model of record changes, add its zips here in the same step as the code repository records it, and remove the old
ones once the app no longer loads them.
