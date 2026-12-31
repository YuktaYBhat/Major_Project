# A Lightweight Federated Learning Framework for Anomaly Detection in IoT Networks

Detects botnet attacks (Mirai and Gafgyt) on IoT devices **without sending any raw network data to a central server**.

A very small autoencoder (7,929 parameters, 31 KiB) is trained across 9 simulated devices using Federated Averaging (FedAvg) with the [Flower](https://flower.ai) framework.

---

## Highlights

| What | Result |
|---|---|
| Model size | 7,929 parameters (31.0 KiB) |
| Raw data sent to the server | **0 bytes** |
| Total communication (9 clients, 40 rounds) | 24.75 MB |
| F1 score (per record) | 0.8613 ± 0.0001 |
| Precision (per record) | 0.9979 ± 0.0001 |
| Recall (per record) | 0.7576 |
| False-positive rate (per record) | 1.13% ± 0.07% |
| Flood detection with the window rule | 100% window recall, 0.56% window false-positive rate |

---

## Key comparison: centralised vs our federated model

| Measure | Centralised autoencoder (Catillo et al. design) | Our federated 3C model |
|---|---|---|
| Parameters | 18,377 | **7,929** (56.9% fewer) |
| Model size | 71.8 KiB | **31.0 KiB** |
| Raw data sent to a server | All of it | **None** |
| Recall, all attacks (per record) | 78.73% | 75.76% |
| False-positive rate (per record) | 0.24% | 1.13% |
| F1 score (per record) | 0.8808 | 0.8613 |
| Recall with window rule (W=50) | Not reported | **100%** (window level) |
| False-positive rate with window rule (W=50) | Not reported | 0.56% (window level) |

The two setups used different thresholds and attack record counts, so treat the per-record rows as a rough guide, not a like-for-like test.

---

## The problem

IoT devices such as cameras and doorbells are easy targets for botnets. A common defence is to collect all their traffic on one server and train a model there. This has two drawbacks:

- **Privacy:** raw traffic shows how people use their devices.
- **Bandwidth:** uploading all the traffic is costly.

**Our approach:** send the model to the devices instead of sending the data to the server.

## Key terms

| Term | Simple meaning |
|---|---|
| **Federated learning** | Each device trains on its own data and shares only model weights |
| **FedAvg** | The server averages those weights, giving more weight to devices with more data |
| **Autoencoder** | A network that learns to copy its input. It learns only normal traffic, so it copies attacks badly |
| **Reconstruction error** | How badly the copy differs from the input. A high error means a possible attack |
| **Non-IID** | Each device has a different kind and amount of data |

---

## How it works

```mermaid
flowchart LR
    A["Phase 0<br/>Shared min-max scaling"] --> B["Phase 1<br/>FedAvg training, 40 rounds"]
    B --> C["Phase 2<br/>Threshold calibration"]
    C --> D["Phase 3<br/>Evaluation"]
```

1. **Scaling:** each client sends only the minimum and maximum of each feature.
2. **Training:** each client trains on its own normal traffic. The server averages the weights.
3. **Threshold:** each client sends a histogram (counts) of its errors. The server uses these to set the alarm limit.
4. **Evaluation:** the final model is tested on unseen normal traffic and on attack traffic.

### Model

```
115 inputs → 32 → 6 → 32 → 115 outputs
```

ReLU activation in the hidden layers, tanh at the output.

---

## Dataset

[N-BaIoT](https://doi.org/10.1109/MPRV.2018.03367731): traffic from 9 real IoT devices, with 115 features per record.

- **Normal traffic:** 555,932 records, split in time order into 72% training, 8% threshold and 20% test
- **Attack traffic:** 792,758 records (up to 100,000 per file), used **only for testing**
- **Attack types:** Mirai (ack, scan, syn, udp, udpplain) and Gafgyt (combo, junk, scan, tcp, udp)
- **Clients:** one per device, with 14,060 to 126,173 training records each

The dataset is not included in this repository. Download it from the UCI Machine Learning Repository (search "N-BaIoT").

---

## Getting started

**Requirements:** Python 3.12, about 8 GB RAM. No GPU needed.

The commands below are for Windows PowerShell.

```powershell
# 1. Create and activate a virtual environment
python -m venv .venv
.\.venv\Scripts\Activate.ps1

# 2. Install the libraries
pip install torch "flwr[simulation]>=1.39.0" numpy pandas scikit-learn xgboost

# 3. Prepare the data (replace <DATA_DIR> with your N-BaIoT folder)
python prepare_partitions.py --data-root "<DATA_DIR>" --out ..\fl_data

# 4. Run federated training with 9 clients
flwr run . --federation-config "num-supernodes=9" --stream

# 5. Run the baselines
python baselines.py --mode centralized
python baselines.py --mode local
```

Each federated run saves a JSON file with the settings, thresholds, metrics and communication totals.

### Training settings

| Setting | Value |
|---|---|
| Rounds | 40 |
| Local epochs per round | 3 |
| Batch size | 512 |
| Optimiser | RMSprop |
| Learning rate | 0.001 |
| Seeds | 1, 2, 3 |

---

## Results

### 1. Federated model (main result)

Strict threshold, set for a 1% false-alarm target.

| Metric | Seed 1 | Seed 2 | Seed 3 | Mean ± SD |
|---|---|---|---|---|
| Precision | 0.9978 | 0.9978 | 0.9981 | 0.9979 ± 0.0001 |
| Recall | 0.7576 | 0.7576 | 0.7576 | 0.7576 ± 0.0000 |
| F1 score | 0.8613 | 0.8613 | 0.8614 | 0.8613 ± 0.0001 |
| Balanced accuracy | 0.8729 | 0.8729 | 0.8735 | 0.8731 ± 0.0004 |
| False-positive rate | 0.0117 | 0.0117 | 0.0105 | 0.0113 ± 0.0007 |
| AUC (all files) | 0.9377 | 0.9348 | 0.8439 | 0.9055 ± 0.0534 |
| Worst-file recall | 0.0001 | 0.0000 | 0.0001 | 0.0001 ± 0.0000 |

Eight of the ten attack files are detected well. **Gafgyt TCP and UDP floods are missed**, because their individual records are not separated from normal traffic.

### 2. Window-level rule (fixes the missed floods)

Instead of judging one record at a time, this rule looks at a group (window) of records in a row. It raises an alert if **either** is true:

- too many records in the window are duplicates, or
- the median reconstruction error is too high.

It uses no attack labels.

| Window size | False-positive rate (%) | Window recall | Worst-file recall |
|---|---|---|---|
| 50 | 0.56 ± 0.03 | 1.000 | 1.000 |
| 100 | 1.68 ± 0.23 | 1.000 | 1.000 |
| 200 | 1.27 ± 0.36 | 1.000 | 1.000 |

> Window-level and per-record numbers measure different things. Do not compare them directly.

### 3. Model selection (12 autoencoders)

Trained centrally, three runs each.

| Variant | Architecture | Parameters | F1 (mean ± SD) | AUC | Worst-file recall |
|---|---|---|---|---|---|
| 3A | 115-48-6-48-115 | 11,833 | 0.8618 ± 0.0003 | 0.9629 | 0.0000 |
| 3B | 115-64-6-64-115 | 15,737 | 0.8618 ± 0.0001 | 0.9559 | 0.0000 |
| **3C (chosen)** | **115-32-6-32-115** | **7,929** | **0.9077 ± 0.0796** | **0.9994** | **0.3331** |
| 3D | 115-64-12-64-115 | 16,511 | 0.8620 ± 0.0001 | 0.9343 | 0.0000 |
| 4A | 115-64-12-12-64-115 | 16,667 | 0.8620 ± 0.0001 | 0.9474 | 0.0000 |
| 4B | 115-64-24-24-64-115 | 18,659 | 0.8620 ± 0.0001 | 0.9034 | 0.0000 |
| 4C | 115-64-24-6-24-115 | 12,177 | 0.9076 ± 0.0796 | 0.9995 | 0.3307 |
| 4D | 115-32-12-12-32-115 | 8,475 | 0.8619 ± 0.0000 | 0.9864 | 0.0000 |
| 5A | 115-64-24-6-24-64-115 | 18,377 | 0.8619 ± 0.0000 | 0.9312 | 0.0000 |
| 5B | 115-64-24-12-24-64-115 | 18,671 | 0.8619 ± 0.0001 | 0.9301 | 0.0000 |
| 5C | 115-32-16-6-16-32-115 | 8,793 | 0.8619 ± 0.0001 | 0.9690 | 0.0000 |
| 5D | 115-128-48-6-48-128-115 | 42,777 | 0.8620 ± 0.0000 | 0.9401 | 0.0000 |

Bigger models did not help. 3C is the smallest and has the highest mean F1, although its results vary a lot between runs.

### 4. Centralised reference

One autoencoder (the 5A design from Catillo et al.) trained on all devices' data together.

| Attack set | Recall | Precision | FPR | F1 | AUC |
|---|---|---|---|---|---|
| Mirai | 0.9999 | 0.9996 | 0.00245 | 0.9997 | 1.0000 |
| Gafgyt | 0.3746 | 0.9977 | 0.00245 | 0.5447 | 0.7707 |
| All attacks | 0.7873 | 0.9996 | 0.00245 | 0.8808 | 0.9220 |

> This run used a different threshold and more attack records (931,085), so it cannot be compared directly with the federated result.

### 5. Supervised baselines (Mirai only)

| Model | Accuracy (%) | Recall (%) |
|---|---|---|
| Decision Tree | 100.000 | 100.000 |
| Random Forest | 100.000 | 100.000 |
| XGBoost | 99.994 | 99.989 |
| SVM | 99.911 | 99.956 |
| KNN | 99.894 | 99.900 |

These scores look excellent but are inflated: near-identical records appear in both training and test data, and these models need labelled examples of each attack. This is why we use an autoencoder.

### 6. Efficiency

| Quantity | Value |
|---|---|
| Operations per record (MACs) | 7,744 |
| Download / upload per client per round | 33.9 KiB / 32.1 KiB |
| Client training time per round (mean / max) | 3.55 s / 8.52 s |
| CPU inference per record (batch 4096 / batch 1) | 1.43 µs / 302.3 µs |

Measured on one development PC (seed 3 run), not on real IoT hardware.

---

## Limitations

- Clients are simulated on one machine.
- N-BaIoT is a laboratory dataset, so results may differ on live networks.
- Results vary noticeably between seeds, and only three seeds were run.
- Window sizes were chosen with reference to normal test traffic.
- Secure aggregation, differential privacy and poisoning attacks are not covered.

## Future work

- Test on real edge devices
- Compress the model (quantisation and pruning)
- Add secure aggregation and defence against poisoned updates
- Compare federated and centralised models under the same conditions
- Validate on another dataset such as TON_IoT

---

## References

1. Y. Meidan et al., "N-BaIoT: Network-based detection of IoT botnet attacks using deep autoencoders," *IEEE Pervasive Computing*, 2018.
2. H. B. McMahan et al., "Communication-efficient learning of deep networks from decentralized data," *AISTATS*, 2017.
3. M. Catillo, A. Pecchia, U. Villano, "A deep learning method for lightweight and cross-device IoT botnet detection," *Applied Sciences*, 2023.
4. D. J. Beutel et al., "Flower: A friendly federated learning research framework," arXiv:2007.14390, 2020.