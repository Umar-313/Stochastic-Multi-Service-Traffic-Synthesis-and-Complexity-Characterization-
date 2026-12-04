**Towards 6G-Enabled Smart Cities: Stochastic Multi-Service Traffic Synthesis and Complexity Characterization**





**Project Overview:**



The primary objective of this project is the stochastic synthesis and statistical characterization of next-generation 6G  network traffic across five heterogeneous service profiles i.e  massive Machine-Type Communications (mMTC), Ultra-Reliable Low-Latency Communications (URLLC), enhanced Mobile Broadband (eMBB), Tactile Internet, and Vehicle-to-Everything (V2X) communications.



To  capture the distinct temporal, burstiness, and heavy-tailed dynamics of each 6G service slice, dedicated stochastic processes and parametric statistical distributions are formulated for each traffic profile 



1. **mMTC**: Diurnal-modulated non-homogeneous Poisson process for massive periodic sensor reporting.  

2. **URLLC:** Two-state Markov-Modulated Poisson Process (MMPP) capturing ultra-sparse idle regimes and sudden high-intensity mission-critical bursts.

3. &#x20;**eMBB:** Diurnal-modulated heavy-tailed Pareto process modeling high-throughput broadband traffic. 

4. **Tactile Internet:** Stationary Gamma process representing low-jitter, tightly bounded haptic and teleoperation control streams.

5. **V2X:** Diurnal-modulated Weibull process reflecting cooperative vehicular telemetry and mobility-driven packet arrivals.



To ensure rigorous empirical fidelity and reproducibility, the synthesized traffic dataset is evaluated through a three-tier statistical validation framework comprising six complementary validation tests



1. **Stationarity \& Variance Diagnostics (Tier 1):** Augmented Dickey-Fuller (ADF) unit-root test, Kwiatkowski-Phillips-Schmidt-Shin (KPSS) stationarity test, and rolling-window variance stability analysis.



**2. Distributional \& Dispersion Fidelity (Tier 2):** Normalized 1st Wasserstein Distance ($W\_1$) against theoretical parametric distributions and Fano Factor over-dispersion indexing.



**3. Long-Range Dependence \& Algorithmic Complexity (Tier 3):** Multi-window Detrended Fluctuation Analysis (DFA) for Hurst exponent ($H$) estimation (benchmarked against randomized shuffled sequence controls), alongside mean-binarized Normalized Shannon Entropy ($H\_s$) and Normalized Lempel-Ziv Complexity ($C$).







Two types of ML models are used in this project for traffic prediction:



Our code have five Main Modules. Below simulation steps given:



\# ---------------------------

\# 1. ENVIROMENT SETTING

\# ---------------------------



\# -----------------------------

\# 2. DATA GENERATION ENGINE

\# -----------------------------



\# -----------------------------

\# 3. SIX TESTING ENGINES

\# -----------------------------



\# -------------------------------------------------------

\# 4. EXECUTE SIMULATION \& CHARACTERIZATION PIPELINE

\# -------------------------------------------------------



\# -------------------------

\# 5.  PLOTTING Results

\# -------------------------









**Citation:**



If our research is useful for your work, Kindly, cite our paper



&#x20;A.Umar,R.Nordin,S.Aslam,NW.Hlaing, "Towards 6G-Enabled Smart Cities: Stochastic Multi-Service Traffic Synthesis and Complexity Characterization" Smart Cities 2026, X, XXXX-XXXX.https://doi.org/XX.XXXX/smartcitiesXXXXXXX







MDPI Link |https://doi.org/XX.XXXX/smartcitiesXXXXXXX



@Article{smartcities-XXXXXXX,

Author  = {Umar, Abdullah and Nordin, Rosdiadee and Aslam, Saad and Hlaing, Ngu War},

Journal = {Smart Cities},

Title   = {Towards 6G-Enabled Smart Cities: Stochastic Multi-Service Traffic Synthesis and Complexity Characterization},

Year    = {2026},

Vlume={},

Nmber={},

Pages={32}

Kywords={6G multi-service traffic, IMT-2030 (ITU-R M.2160), 3GPP Release 20/21, synthetic data generation, Smart City, eMBB, URLLC, mMTC, V2X, Tactile Internet, Green AI

Doi={https://doi.org/XX.XXXX/smartcitiesXXXXXXX}





**Reproducibility \& Monte Carlo Variance Note:**



The stochastic traffic generation (generate\_6g\_traffic\_profiles) and reference distribution sampling (fit\_wasserstein\_b) model random arrival, burst, and empirical sampling processes. While hypothesis test decisions (ADF/KPSS stationarity regimes), long-range dependence trends (DFA Hurst exponent vs. shuffled control), and complexity rankings remain consistent across runs, minor numerical fluctuations can occur in finite-sample Monte Carlo draws (such as the 2,000-sample Wasserstein reference draw) when executed independently without a fixed draw seed. All reported manuscript tables and figures correspond to the baseline simulation run archived with the study.

&#x20;

