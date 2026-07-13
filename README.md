# LOG2TRUST

LATEST: Testing version 2 - https://github.com/RashmiRatnayake/LOG2TRUST/releases/tag/v2.0.0 

OLD: Testing version 1 - https://github.com/RashmiRatnayake/LOG2TRUST/releases/tag/v1.0.0

**LLM-assisted explainable trust evaluation for blockchain-integrated IoT data.**

LOG2TRUST transforms heterogeneous operational logs from a live blockchain-IoT
pipeline into structured trust-related metadata using LLM-guided extraction,
maps that metadata onto four trust dimensions, evaluates data trustworthiness
with machine learning, and produces human-readable explanations of the model's
decisions.

This repository contains the **instrumented testbed** that generates the labelled,
heterogeneous log corpus the framework operates on.

> This work extends [BDT-Benchmark](https://github.com/RashmiRatnayake/Blockchain-Data-Trust-Benchmark-Dataset/),
> which introduced the trust-dimension taxonomy and a synthetic feature-level
> dataset, and directly addresses its stated future work: *"integrating actual
> blockchain logs and sensor data."*

---

## Trust dimensions

Following our prior work (*Can We Trust Blockchain-IoT Data?*, IEEE IoT Magazine),
trust factors are grouped into four dimensions. Each is instrumented by a
different layer of the testbed:

| Dimension | Instrumented by | Example signals |
|---|---|---|
| **Data** | Pebble sensor readings | freshness (age at commit), field integrity (`temperature` vs `temperature2`), GPS fix validity, context relevance (device orientation) |
| **Source** | Device + transport layer | cellular SNR, battery level, uptime, gateway latency, fetch failures |
| **Blockchain** | Besu QBFT validators | block sealing, peering, txpool, consensus rounds, gas, reverts |
| **External** | Oracle nodes | signature verification, submission reliability, cross-oracle disagreement |

## Architecture

```
 Pebble device replay (5 real devices, ECDSA secp256r1 signed)
            |                                     [data + source]
        nginx gateway                             [source: comms]
            |
   3x oracle nodes (verify signatures, submit)    [external]
            |
   4x Besu QBFT validators                        [blockchain]
            |
     PebbleAggregator contract (median per device, per round)
```

## Data

Real sensor readings from deployed **IoTeX Pebble Tracker** devices
([iotexproject/pebble](https://huggingface.co/datasets/iotexproject/pebble),
63.6M rows). Devices are identified by GPS coordinate clusters and replayed
through the pipeline in the Pebble verifiable-data format.

Five devices were selected to span the **natural failure modes** present in the
real data:

| Device | Failure mode |
|---|---|
| `dev_42.07_13.25` | healthy reference |
| `dev_49.68_-125.02` | poor cellular link (SNR 42 vs ~85 median) |
| `dev_32.79_-116.84` | firmware defect: 100% of readings have a corrupted `temperature` field |
| `dev_-28.74_32.09` | intermittent defect (58.5% of readings) |
| `dev_50.33_8.17` | degrading battery |

### The temperature encoding defect

Analysis of the real Pebble data revealed a deterministic firmware/encoding
defect. Across 500,000 rows, `temperature` relates to `temperature2` in exactly
three ways and no others:

| Relation | Share |
|---|---|
| `t2 == t1` (correct) | 72.9% |
| `t2 == 2·t1` (halved) | 13.6% |
| `t2 == -2·t1` (halved + sign-flipped) | 13.5% |
| other | 0.0% |

`temperature2` remains in a plausible ambient band in all cases; `temperature`
does not. The corrupted field is submitted on-chain **by design** — the
blockchain faithfully records a wrong value, which is precisely the phenomenon
the trust framework must detect.

## Log corpus

Six heterogeneous formats are produced simultaneously:

| Source | Format |
|---|---|
| sensor hub | CSV telemetry |
| oracle-a | JSON (Winston) |
| oracle-b | plain text (`key=value`) |
| oracle-c | syslog style |
| nginx gateway | access log with request timing |
| Besu nodes ×4 | Besu format (2 nodes INFO, 2 nodes DEBUG) |

Every service also writes **shadow records** (`log-corpus/shadow/*.jsonl`)
containing the true field values for each event, joined to the human-readable
log line by `event_id`. These provide automatic ground truth for evaluating
LLM extraction accuracy at scale.

## Setup

Requirements: Linux, Docker, Node.js 20+, Python 3.10+.

```bash
# 1. Python environment
python3 -m venv venv && source venv/bin/activate
pip install -r requirements.txt

# 2. Contracts
cd contracts-layer && npm install && npx hardhat compile && cd ..

# 3. Pebble data: download, profile, extract per-device series
cd data
python3 profile_pebble.py --rows 500000
python3 extract_devices.py --slice pebble_slice_500000.parquet --devices 15
python3 gen_device_keys.py
cd ..

# 4. Besu QBFT network (one-time)
cd blockchain && ./setup_besu.sh && cd ..

# 5. Start everything
./start-all.sh
```

Stop with `./start-all.sh stop`.

## Repository layout

```
blockchain/        Besu QBFT network (genesis, validator keys, compose)
contracts-layer/   PebbleAggregator contract + deployment
oracle-services/   sensor hub, nginx gateway, 3 oracle nodes
data/              Pebble profiling, device extraction, ECDSA keys
log-corpus/        raw/ (6 log formats) + shadow/ (ground truth)
extraction/        LLM-guided log extraction (in progress)
ml-pipeline/       trust feature engineering + models (in progress)
explanations/      SHAP + LLM narration (in progress)
```

## Status

- [x] Blockchain layer: 4-validator Besu QBFT network
- [x] Sensor layer: real Pebble device replay, ECDSA-signed
- [x] Oracle layer: signature verification, per-device median aggregation
- [x] Log corpus: 6 heterogeneous formats + shadow ground truth
- [ ] Attack injection framework
- [ ] LLM-guided extraction
- [ ] Trust models + SHAP
- [ ] LLM explanation layer

## Citation

If you use this work, please cite the prior papers it builds on:

```bibtex
@article{ratnayake2025bdt,
  title   = {Descriptor: Blockchain Data Trust Benchmark Dataset (BDT-Benchmark)},
  author  = {Ratnayake, Rashmi and Liyanage, Madhusanka and Murphy, Liam},
  journal = {IEEE Data Descriptions},
  year    = {2025},
  doi     = {10.1109/IEEEDATA.2025.3608124}
}

@article{ratnayake2025trust,
  title   = {Can We Trust Blockchain-IoT Data?},
  author  = {Ratnayake, Rashmi and Liyanage, Madhusanka and Murphy, Liam},
  journal = {IEEE Internet of Things Magazine},
  year    = {2025},
  doi     = {10.1109/MIOT.2025.3575571}
}
```

## Acknowledgements

Network Softwarization and Security Labs (NetsLab), School of Computer Science,
University College Dublin.


