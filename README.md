# Consistent Hashing

A Python implementation and visual demonstration of consistent hashing using binary search.

## Overview

This project demonstrates two approaches to distributed key-value storage:

- **Traditional Hashing** — uses `hash(key) % n` where `n` is the number of nodes. Adding or removing nodes causes most keys to remap, which is expensive.
- **Consistent Hashing** — maps both nodes and keys onto a fixed-size hash ring. Only a small fraction of keys need to be remapped when nodes are added or removed.

## Project Structure

```
consistent-hashing/
├── consistent-hashing.ipynb   # Main notebook with examples and visualizations
├── plot.py                    # Hash ring visualization using matplotlib
├── requirements.txt           # Python dependencies
└── README.md
```

## Getting Started

### 1. Create a virtual environment

```bash
python3 -m venv venv
source venv/bin/activate
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Run the notebook

```bash
jupyter notebook consistent-hashing.ipynb
```

## How It Works

### Traditional Hashing

Nodes are stored in a list and a key is assigned to a node via:

```python
index = sum(bytearray(key.encode('utf-8'))) % len(nodes)
```

When the number of nodes changes, almost all keys map to different nodes.

### Consistent Hashing

Both nodes and keys are hashed onto a ring of fixed size (50 slots by default) using SHA-256:

```python
int(hashlib.sha256(key.encode()).hexdigest(), 16) % total_slots
```

A key is assigned to the first node clockwise from its position on the ring. Adding or removing a node only affects the keys in that node's segment.

### Visualization

The `plot.py` module renders the hash ring as a bar chart:
- **Blue bar** — the item/key being looked up
- **Black bar** — the node the item is assigned to
- **Grey bars** — all other occupied slots

## Storage Nodes

The demo uses 7 simulated storage nodes (A–G), each identified by a unique IP address and mapped to a slot on the hash ring.

## Dependencies

- `numpy`
- `matplotlib`
- `jupyter`
