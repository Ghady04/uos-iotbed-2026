<div align="center">

# UoS-IoTBed-2026

### A testbed-driven benchmark for machine-learning intrusion detection in smart-home IoT networks

<p>
  <img src="https://img.shields.io/badge/IoT-Security-0A84FF?style=for-the-badge" alt="IoT Security" />
  <img src="https://img.shields.io/badge/Machine-Learning-7C3AED?style=for-the-badge" alt="Machine Learning" />
  <img src="https://img.shields.io/badge/Packets-321%2C974-14B8A6?style=for-the-badge" alt="321,974 packets" />
  <img src="https://img.shields.io/badge/Traffic_Classes-4-F97316?style=for-the-badge" alt="4 traffic classes" />
  <img src="https://img.shields.io/badge/RF_Accuracy-96.31%25-64748B?style=for-the-badge" alt="Random Forest accuracy: 96.31 percent" />
</p>

**Real traffic. Reproducible research. Practical IoT security.**

*Research project · University of Sharjah · 2026*

</div>

---

## At a glance

| **321,974** | **4** | **10** | **96.31%** |
|:---:|:---:|:---:|:---:|
| captured packets | traffic classes | selected behavioral features | best four-class accuracy* |

\* Random Forest result reported in a draft of the accompanying research paper; see [Research results](#research-results).

## The project

UoS-IoTBed-2026 is a labeled network-traffic dataset collected from a smart-home IoT testbed for evaluating machine-learning intrusion detection. The study examines normal traffic alongside denial-of-service (DoS) flooding, port scanning, and SSH brute-force activity.

The testbed combines a Raspberry Pi, an IP camera, Zigbee sensors, and a MikroTik router. The accompanying research paper, which is not included in this repository, describes the capture and modeling methodology.

## From testbed to detection

```mermaid
flowchart LR
    A["Smart-home testbed<br/>Raspberry Pi · IP camera · Zigbee · MikroTik"]
    B["Mirrored network traffic"]
    C["Labeled dataset<br/>321,974 packets"]
    D["Behavioral feature extraction<br/>10 selected features"]
    E["Model evaluation<br/>Random Forest · XGBoost · MLP"]
    F["Real-time dashboard<br/>described in the paper"]

    A --> B --> C --> D --> E --> F
```

## Research results

The figures below come from a draft of the accompanying research paper. They summarize its experiments and have not been independently reproduced as part of this repository.

| Experiment | Reported result |
|---|---:|
| Binary classification — Random Forest | **99.78% accuracy** |
| Binary classification — XGBoost | **99.73% accuracy** |
| Four-class classification — Random Forest | **96.31% ± 0.04** |
| Cross-dataset evaluation on testbed — CIC-IDS2017 | **74.80% accuracy** |
| Cross-dataset evaluation on testbed — Bot-IoT | **61.92% accuracy** |

The paper also describes a real-time dashboard for classifying mirrored traffic and generating alerts. **This repository contains the CSV dataset only; it does not include the paper, dashboard implementation, model code, or trained model files.**

## Dataset contents

| Path | Contents |
|---|---|
| [`dataset/full/iot_ids_dataset.csv`](dataset/full/iot_ids_dataset.csv) | Combined dataset |
| [`dataset/normal/final_normal.csv`](dataset/normal/final_normal.csv) | Normal traffic |
| [`dataset/attacks/dos_final.csv`](dataset/attacks/dos_final.csv) | Denial-of-service traffic |
| [`dataset/attacks/portscan_final.csv`](dataset/attacks/portscan_final.csv) | Port-scanning traffic |
| [`dataset/attacks/bf_final.csv`](dataset/attacks/bf_final.csv) | Brute-force traffic |

## Column guide

Each row is one packet. Descriptions below were checked against `dataset/full/iot_ids_dataset.csv`.

| Column | Meaning |
|---|---|
| `frame.number` | Packet number within its original capture; not unique in the combined file |
| `frame.time` | Capture timestamp. Normal traffic uses a `+04` offset; attack traffic uses UTC |
| `frame.len` | Captured frame length in bytes |
| `ip.src`, `ip.dst` | Source and destination IP addresses |
| `ip.proto` | IP protocol number: 1 = ICMP, 2 = IGMP, 6 = TCP, 17 = UDP |
| `ip.ttl` | IP time-to-live |
| `is_tcp`, `is_udp`, `is_igmp` | 1 if the packet uses that protocol, otherwise 0 |
| `src_port`, `dst_port` | Source and destination ports; blank for ICMP and IGMP |
| `tcp.flags` | TCP flags in hexadecimal, for example `0x0002` = SYN; blank for non-TCP packets |
| `payload_length` | Payload length in bytes; blank in a small number of rows |
| `is_well_known_port` | 1 if `dst_port` is below 1024, otherwise 0 |
| `is_iot_port` | 1 if `dst_port` is 1883 or 9000, otherwise 0 |
| `attack` | 0 = normal, 1 = attack |
| `attack_type` | Traffic class; see the table below |

### Traffic classes

| `attack_type` | Class | Packets |
|:---:|---|---:|
| 0 | Normal | 218,680 |
| 1 | Port scanning | 31,957 |
| 2 | Denial of service (DoS) | 41,706 |
| 3 | SSH brute force | 29,631 |

### Notes

- `dataset/normal/final_normal.csv` has no `attack_type` column; its rows have `attack_type` 0 in the combined file.
- In 16,036 rows, `payload_length` is larger than `frame.len`, so the two columns should not be assumed to describe the same length measurement.

## Data and privacy

The selected model features described in the paper exclude source and destination IP addresses and port numbers. **The CSV files themselves retain network metadata**, including packet timestamps, private-network IP addresses, and port information.

## Repository layout

```text
.
├── README.md
└── dataset
    ├── attacks
    │   ├── bf_final.csv
    │   ├── dos_final.csv
    │   └── portscan_final.csv
    ├── full
    │   └── iot_ids_dataset.csv
    └── normal
        └── final_normal.csv
```
