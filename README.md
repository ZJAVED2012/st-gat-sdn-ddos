# ST-GAT: Spatiotemporal Graph Attention Networks for Real-Time DDoS Mitigation in SDN

> **Paper Reference:**  
> Zeeshan Javed, Rizwan Majeed, Usman Shafeeq, William C. Cho, Gon-Woo Kim  
> *"Spatiotemporal Graph Attention Networks for Real-Time DDoS Mitigation in Software-Defined Networks"*

---

## Overview

This repository provides the complete implementation of **ST-GAT**, a novel deep learning framework that models SDN topology as a dynamic graph and uses multi-head Graph Attention Networks (GAT) + Gated Recurrent Units (GRU) for real-time DDoS attack detection.

### Key Results (from paper)
| Metric | Value |
|--------|-------|
| F1-Score | **0.992 ± 0.003** |
| AUC | **0.998** |
| FPR | **0.030** |
| Inference Latency (20 switches) | **41.8 ± 2.2 ms** |
| Inference Latency (40 switches) | **49.3 ± 2.5 ms** |

---

## Architecture

```
OpenFlow Telemetry
       ↓
[Dynamic Graph Construction]   ← Algorithm 1 (tau=2.0s window)
       ↓
[GAT Layer 1]  (K=8 heads)    ← Spatial node importance weighting
       ↓
[GAT Layer 2]  (K=8 heads)    ← Deep spatial aggregation
       ↓
[Global Mean Pooling]
       ↓
[GRU Layer]   (hidden=128)    ← Temporal flow evolution
       ↓
[MLP: 64 → 32 → 1]            ← Binary classification
       ↓
  Attack / Normal
```

### Node Features (d=3)
- `pkt_rate`: Packet velocity (packets/sec)
- `byte_ratio`: Byte throughput (bytes/sec)
- `flow_age`: Flow entry lifespan (seconds)

### Attack Types Detected
- TCP SYN Flood
- UDP Flood
- Slowloris (low-rate, stealthy)
- ICMP Flood
- DNS Amplification

---

## Project Structure

```
st_gat_sdn/
├── models/
│   └── st_gat.py           # Core ST-GAT model (GAT + GRU + MLP)
├── data/
│   └── dataset.py          # Dataset generation & DataLoaders
├── utils/
│   └── graph_builder.py    # Dynamic graph construction (Algorithm 1)
├── configs/
│   └── config.yaml         # All hyperparameters
├── results/                # Output: checkpoints, plots, metrics
├── train.py                # Training script
├── evaluate.py             # Evaluation: ROC, confusion matrix, etc.
├── ablation.py             # Ablation study (Section 3.7)
└── requirements.txt
```

---

## Installation

```bash
# Create virtual environment
python -m venv venv
source venv/bin/activate  # Linux/Mac
# venv\Scripts\activate   # Windows

# Install dependencies
pip install -r requirements.txt

# Install PyG (match your CUDA version)
pip install torch-geometric
pip install torch-scatter torch-sparse -f https://data.pyg.org/whl/torch-2.0.0+cu117.html
```

---

## Usage

### 1. Train the Model

```bash
python train.py \
  --n-samples 10000 \
  --n-switches 20 \
  --epochs 120 \
  --gat-heads 8 \
  --lr 0.001 \
  --dropout 0.3 \
  --save-dir ./results
```

Quick test (fewer samples):
```bash
python train.py --n-samples 1000 --epochs 30
```

### 2. Evaluate

```bash
python evaluate.py \
  --checkpoint ./results/best_model.pt \
  --save-dir ./results
```

Generates:
- `results/confusion_matrix.png`
- `results/roc_curve.png`
- `results/scalability.png`
- `results/evaluation_results.json`

### 3. Ablation Study

```bash
python ablation.py --n-samples 1000 --n-epochs 30
```

---

## Hyperparameters (Paper Config)

| Parameter | Symbol | Value |
|-----------|--------|-------|
| Learning rate | η | 10⁻³ |
| Attention heads | K | 8 |
| Temporal window | τ | 2.0 s |
| Dropout | γ | 0.3 |
| GRU hidden | - | 128 |
| Batch size | - | 64 |
| Early stopping | - | 20 epochs |
| Max epochs | - | 120 |

---

## Ablation Results (Section 3.7)

| Configuration | F1 |
|---------------|-----|
| **Baseline (ST-GAT)** | **0.992** |
| Low Attention (K=2) | 0.941 |
| High Dropout (γ=0.6) | 0.925 |
| Short Window (τ=0.5) | 0.963 |
| High LR (η=10⁻²) | 0.884 |
| No GRU | 0.912 |

---

## Citation

```bibtex
@article{javed2024stgat,
  title={Spatiotemporal Graph Attention Networks for Real-Time DDoS Mitigation 
         in Software-Defined Networks},
  author={Javed, Zeeshan and Majeed, Rizwan and Shafeeq, Usman 
          and Cho, William C. and Kim, Gon-Woo},
  year={2024}
}
```

---

## Acknowledgments

Supported by the National Research Foundation of Korea (NRF), 
grant No. 2022R1A2C1010123.
