# APSD

## Contributors

- [Yoon Suwan (@suwanly)](https://github.com/suwanly)
- [Seongryong Jung (@jungseongryong)](https://github.com/jungseongryong)

This repository preserves the commit history of [jungseongryong/APSD](https://github.com/jungseongryong/APSD).

## Training

The [training script](training/verl_training.sh) supports two configurations,
[APSD](verl/trainer/config/apsd.yaml) and [SDPO](verl/trainer/config/sdpo.yaml).
The [APSD implementation](verl/trainer/ppo/apsd.py) is in the PPO trainer.

From the repository root, set `DATA_DIR` to a directory containing
`train.parquet` and `test.parquet`. Use `auto` to generate a run name.

```bash
bash training/verl_training.sh auto apsd "$DATA_DIR"
bash training/verl_training.sh auto sdpo "$DATA_DIR"
```
