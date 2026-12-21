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
| `muril-nlu_v3_20261207.zip` | MuRIL NLU, round 11, schema v3, weight-only INT8 (data `data_v3_20261207`) | `model.tflite` and the files the app bundles | `model.tflite` `67d58f7695e09dc6afcdcc08e4a1bf4b8c67f6f5b7f86e7f10d579162f776f8f` |
| `muril-nlu_v4_20261218.zip` | MuRIL NLU, round 4 on schema v4 (STB Noyo, 29 intents), weight-only INT8 (data `data_v4_20261218`); superseded by round 5, kept while the STB app may bundle it | `model.tflite` and the files the app bundles | `model.tflite` `c55617b00c65f420652487a2902a70e5e965128813b0d6c75c42f6bdf4286360` |
| `muril-nlu_v4_20261221.zip` | MuRIL NLU, round 5 on schema v4 (STB Noyo, 29 intents), weight-only INT8 (data `data_v4_20261221`); the MuRIL model of record. The POC app still loads round 11 (schema v3) | `model.tflite` and the files the app bundles | `model.tflite` `35f2b67ee6726e5f3f02a905d74d8a3db3212dd268b529a6fd41c7723b495907` |
| `gemma270-reply_v3_20261204.zip` | Gemma 3 270M reply model v10, INT8, schema v3 rows (data `data_v3_20261204p1`); the POC app still loads it | `RELEASE.json`, `litertlm/model.litertlm`, and the `manifest.json` and `gazetteer.json` the app bundles beside it | `model.litertlm` `a87601c1d838a7798285b7a429ae2e1b4db51731813464498bf0acdba066229c` |
| `gemma270-reply_v4_20261219.zip` | Gemma 3 270M reply model v12, INT8, schema v4 rows (STB Noyo, data `data_v4_20261219`); the reply model of record | `RELEASE.json`, `litertlm/model.litertlm`, and the `manifest.json` and `gazetteer.json` the app bundles beside it | `model.litertlm` `3ae1d1d203a1426432ef08fc5e5bb936cd7bb47fabe30efad8b569d675f21d4b` |

```bash
cd <code repo>/ml/artifacts/releases
unzip <this repo>/releases/muril-nlu_v3_20261207.zip
unzip <this repo>/releases/muril-nlu_v4_20261218.zip
unzip <this repo>/releases/muril-nlu_v4_20261221.zip
unzip <this repo>/releases/gemma270-reply_v3_20261204.zip
unzip <this repo>/releases/gemma270-reply_v4_20261219.zip
```

## Training checkpoints (`checkpoints/`)

The weights the on-device models were exported from, for re-export, evaluation or fine-tuning. GitHub refuses files
over 100 MB, so each zip is split into 95 MB parts; join them with `cat` and check the hash before unzipping.

| zip | what | inside |
|---|---|---|
| `muril-ckpt_v3_20261207.zip` | MuRIL round 11, run `20261206T110322Z-s20261112` | `muril-ckpt_v3_20261207/`: `model.safetensors`, `config.yaml`, `heads.json`, `run.json`, `metrics.jsonl`, `RELEASE.json`, `eval/` reports |
| `muril-ckpt_v4_20261218.zip` | MuRIL round 4 on schema v4, run `20261218T085033Z-s20261112` | `muril-ckpt_v4_20261218/`: `model.safetensors`, `config.yaml`, `heads.json`, `run.json`, `metrics.jsonl`, `RELEASE.json`, `eval/` reports |
| `muril-ckpt_v4_20261221.zip` | MuRIL round 5 on schema v4, run `20261220T164629Z-s20261112` | `muril-ckpt_v4_20261221/`: `model.safetensors`, `config.yaml`, `heads.json`, `run.json`, `metrics.jsonl`, `RELEASE.json`, `eval/` reports |
| `gemma270-reply_v3_20261204-checkpoint.zip` | Gemma 3 270M reply v10, seed 20261010 | `gemma270-reply_v3_20261204/RELEASE.json` and `checkpoint_run/` (`checkpoint/model.safetensors`, tokenizer, configs, `run.json`) |
| `gemma270-reply_v4_20261219-checkpoint.zip` | Gemma 3 270M reply v12 on schema v4, seed 20261010, run `20261218T041833Z-gemma270reply_v12s29-s20261010` | `gemma270-reply_v4_20261219/RELEASE.json` and `checkpoint_run/` (`checkpoint/model.safetensors`, tokenizer, configs, `run.json`) |

```bash
cd checkpoints
cat muril-ckpt_v3_20261207.zip.part-* > muril-ckpt_v3_20261207.zip
cat muril-ckpt_v4_20261218.zip.part-* > muril-ckpt_v4_20261218.zip
cat muril-ckpt_v4_20261221.zip.part-* > muril-ckpt_v4_20261221.zip
cat gemma270-reply_v3_20261204-checkpoint.zip.part-* > gemma270-reply_v3_20261204-checkpoint.zip
cat gemma270-reply_v4_20261219-checkpoint.zip.part-* > gemma270-reply_v4_20261219-checkpoint.zip
shasum -a 256 -c SHA256SUMS
cd <code repo>/ml/artifacts/releases && unzip <this repo>/checkpoints/muril-ckpt_v3_20261207.zip
```

The reply checkpoint zips carry an older `RELEASE.json` (without the bundle files). Unzip it before the release zip,
or unzip the release zip again afterwards, so the folder keeps the release's own `RELEASE.json`.

`releases/SHA256SUMS` and `checkpoints/SHA256SUMS` hash the whole zips. All the models are `releasable: false`; what each
scored is in the code repository's `docs/markdown/02-architecture/model-of-record.md`.

When a model of record changes, add its zips here in the same step as the code repository records it, and remove the old
ones once the app no longer loads them.
