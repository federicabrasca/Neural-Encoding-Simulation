# Neural Encoding & Aging Simulation

A computational neuroscience project exploring how **neural latency shifts** (associated with aging) affect information encoding using **Spike-Triggered Averaging (STA)**.

This project uses **stochastic simulation** to model neural responses and analyzes signal processing degradation without explicit biological decay, isolating the temporal variable.

## Scientific Context
Aging is often linked to slower cognitive processing. By introducing artificial latency shifts in a simulated neuron model, we investigated:
* How delayed responses alter the **Spike-Triggered Average (STA)**.
* Whether the brain's ability to "lock on" to specific stimulus features degrades purely due to timing offsets.

## 💻 Key Algorithms & Techniques
* **Stochastic Simulation:** Generated synthetic stimulus data using Gaussian processes.
* **Signal Processing:** Implemented **Convolution** and **Cross-Correlation** to reconstruct receptive fields.
* **Statistical Analysis:** Used **Z-scoring** and standard error estimation to validate significant features in noisy data.
* **FFT (Fast Fourier Transform):** Frequency domain analysis of the stimulus.

## 🛠️ Technologies & Libraries
* **Python** (NumPy, Pandas)
* **SciPy** (Signal processing, FFT, Stats)
* **Matplotlib** (Data visualization)