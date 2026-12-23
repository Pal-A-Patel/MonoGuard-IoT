# MonoGuard-IoT: A Smart-Device Attack Detector

**An intrusion detector for IoT devices whose alarms can't be switched off by adding junk traffic.**

Hacked smart devices (cameras, smart plugs) can hide an attack by padding their traffic with extra packets and bytes. That can trick a normal machine-learning detector into lowering its danger score and letting the attack through. MonoGuard-IoT is an XGBoost detector with one rule: **when a device sends more packets or more bytes, its danger score is never allowed to go down.** Because of that rule, an alarm that is already on stays on when the attacker only adds traffic.

Course project for EE8213 Computer Network Security at Toronto Metropolitan University (team of 5, project lead: Pal Patel).

## Results

All results are from the notebook and the project report, on the IoT-23 dataset.

| What was tested | Original design (adversarial training) | MonoGuard-IoT |
|---|---|---|
| Test attacks detected, alarm threshold set for 1% false alarms on validation data | 99.930% | **99.995%** |
| Padded flows whose score went down (41,130 flows) | 97.9% | **0%** |
| Attack alarms lost on real padded packets re-run through Zeek (report) | 464 | **0** |

<p align="center"><img src="assets/monotonicity_audit.png" alt="Monotonicity audit: padding lowered the score on 97.9% of flows for the baseline and 0% for MonoGuard-IoT" width="560"></p>
<p align="center"><sub>After random padding, the baseline's score went down on 97.9% of test flows. MonoGuard-IoT's never did.</sub></p>

- **Data:** 191,623 unique Zeek flows from IoT-23, after removing 4,414,228 duplicates.
- **Split:** whole recordings, older (2018) for training, newer (2019) for testing, so no recording appears in two sets.
- **Test set:** 41,130 flows, of which 40,215 are attacks.

## How it works

1. **Data.** Downloads the Zeek `conn.log` files from IoT-23 and removes duplicate flows, so no identical row can be in both training and test data.
2. **Inputs.** Uses every `conn.log` column except IP addresses, the uid, the timestamp and the source port, so the model can't simply memorize devices.
3. **Models.** Trains four XGBoost models with the same settings:
   - **Baseline:** adversarial training in the style of Vitorino et al.
   - **Unconstrained:** plain XGBoost.
   - **MonoGuard-IoT:** XGBoost with `monotone_constraints` set to increasing on `orig_pkts` and `orig_ip_bytes`.
   - **No counters:** the two counts removed entirely.
4. **Alarm line.** For each model, the threshold is set so at most 1% of benign validation flows raise an alarm, then kept fixed for testing.
5. **Attacks.**
   - **White-box padding:** 91 combinations of extra packets and payload sizes for each flow.
   - **Monotonicity audit:** random padding on all 41,130 test flows.
   - **Real-packet test:** packets added to real captures (Hakai and Mirai), then Zeek 9.0.2 is re-run on them.

## Run it

Open `MonoGuard_IoT_final.ipynb` in Google Colab and choose **Runtime → Run all**. It takes about 20–40 minutes, mostly downloading IoT-23 and installing Zeek. The notebook installs its own packages:

```
xgboost  scikit-learn  pandas  matplotlib  dpkt
```

Results tables and figures are saved to `results/`. The random seed is fixed (42), so runs are repeatable.

## Limitations

- The guarantee only covers padding that raises the packet and byte counts without changing other fields. When Zeek also changed another number, such as the payload bytes, the condition did not hold.
- On the newer test recordings, the false alarm rate was about 2.2%, higher than the 1% set on validation data, because the newer traffic looked different.
- Simply deleting the two counts ("No counters") was just as safe on this data, so the benefit of keeping them as clues is not yet shown.

## Tools

Python · XGBoost · Zeek · pandas · NumPy · Matplotlib · Google Colab

## Files

| File | What it is |
|---|---|
| `MonoGuard_IoT_final.ipynb` | Full pipeline: data, training, attacks, figures |
| `report.pdf` | Project report |
