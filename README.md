# PET Clinic

A hands-on learning repository for Privacy Enhancing Technologies (PETs). This project provides practical examples and implementations to help developers understand when and how to apply different privacy-preserving techniques.

## Motivation

As data-driven applications become ubiquitous, the need to protect sensitive information while still extracting valuable insights has never been greater. Privacy Enhancing Technologies offer solutions that enable computation on protected data, but choosing the right technique for a given scenario can be challenging.

This repository serves as a practical guide to understanding five fundamental PETs:

- **Secure Multi-Party Computation (SMPC)** - Compute on distributed data without revealing inputs
- **Trusted Execution Environments (TEE)** - Hardware-based isolation for secure processing
- **Federated Learning** - Train models across decentralized data sources
- **Differential Privacy (DP)** - Add calibrated noise to protect individual records
- **Homomorphic Encryption (HE)** - Perform computations on encrypted data

## Use Case Overview

| Technology | Privacy Model | Performance | Use Case Examples |
|------------|---------------|-------------|-------------------|
| SMPC | Cryptographic | Moderate | Secure auctions, private set intersection, joint analytics |
| TEE | Hardware-based | High | Confidential computing, secure enclaves, key management |
| Federated Learning | Distributed | Variable | Cross-device ML, healthcare collaboration, edge computing |
| Differential Privacy | Statistical | High | Census data, analytics, ML training with privacy guarantees |
| Homomorphic Encryption | Cryptographic | Low | Encrypted search, private inference, secure outsourcing |

## Decision Tree for Choosing a PET

```
Start: What is your primary constraint?

1. Data cannot leave its source location
   |
   +-- Need to train ML models? --> Federated Learning
   |
   +-- Need to compute aggregates/analytics? --> SMPC

2. Need mathematical privacy guarantees for published results
   |
   +-- Releasing statistics or ML models? --> Differential Privacy

3. Data must remain encrypted during processing
   |
   +-- Can tolerate high computational overhead? --> Homomorphic Encryption
   |
   +-- Need near-native performance? --> TEE

4. Multiple parties must jointly compute without trusting each other
   |
   +-- --> SMPC

5. Need hardware-level isolation and attestation
   |
   +-- --> TEE
```

### Quick Selection Guide

| Requirement | Recommended PET |
|-------------|-----------------|
| Train ML on data from multiple organizations | Federated Learning |
| Publish aggregate statistics with privacy | Differential Privacy |
| Compute on encrypted cloud data | Homomorphic Encryption |
| Joint computation, no trusted third party | SMPC |
| Maximum performance with hardware trust | TEE |

## Project Structure

```
pet_clinic/
├── 01_SMPC/                  # Secure Multi-Party Computation examples
├── 02_TEE/                   # Trusted Execution Environment examples
├── 03_FederatedLearning/     # Federated Learning examples
├── 04_DP/                    # Differential Privacy examples
├── 05_HE/                    # Homomorphic Encryption examples
├── docs/                     # Additional documentation
├── docker/                   # Docker configurations for examples
├── requirements.txt          # Python dependencies
└── README.md
```

## Getting Started

1. Clone this repository
2. Navigate to the use case folder of interest
3. Follow the README in each folder for specific setup instructions

## Prerequisites

- Python 3.9+
- Docker (optional, for containerized examples)

## License

This project is for educational purposes.
