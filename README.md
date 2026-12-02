# Beyond Network Metrics: Learning-Aware Consensus Selection for Dependable Decentralized Federated Learning at the Edge

A framework is proposed to select among BFT consensus protocols (PBFT and HotStuff) that considers both network and DFL learning parameters. The network parameters are communication latency,
packet loss, and transaction queue level. The learning parameters considered are update staleness, model-version divergence, and learning-round progress.

4 strategies are used for evaluation.
8 synthetic scenarios considered.

## Results
FL achieves 98.63% test accuracy after 50 rounds. Learning-aware selection differs from network-aware selection in 19 of 50 rounds (38%). The estimated consensus delay is under 0.4% of the FL execution time. 


## Dependencies

- Python
- numpy
- pandas
- scikit-learn
- matplotlib
- torch 
- torchvision
 
Install them with:

```bash
pip install numpy pandas scikit-learn matplotlib torch torchvision
```

## Execution Flow

The experiments were conducted on an x86 64 system with an Intel Xeon 2.20 GHz CPU, two logical CPUs, and 12 GiB RAM, running Ubuntu 24.04.5 LTS, Python 3.13.18, and CPU-based PyTorch 2.11.0. 
No GPU was used.
Overall execution took approx. 60 minutes.

The notebook files are executed sequentially as mentioned below:

1. `DSN2027_Stage1_FL_FedAvg.ipynb`: DFL implementation that uses MNIST dataset and FedAvg aggregation algorithm.
2. `DSN2027_Stage2_PBFT_Implementation.ipynb`: PBFT simulator implementation file.
3. `DSN2027_Stage3_HotStuff_Implementation.ipynb`: HotStuff simulator implementation file.
4. `DSN2027_Stage4_Adaptive_Consensus_Selection.ipynb`: Learning-aware consensus selection implementation.
5. `DSN2027_Stage5_FL_Consensus_Integration.ipynb`: Integrates DFL and learning-aware consensus selection.
