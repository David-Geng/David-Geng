# Zeyu Geng

**ECG Signal Processing · Multi-View Learning · IoT Sensing**  
Internet of Things Engineering, School of Artificial Intelligence, Xiamen Institute of Technology  
[ORCID](https://orcid.org/0009-0009-0120-8253) · [Email](mailto:gzytjbsl@gmail.com)

My research focuses on reliable prediction from incomplete sensor data. Which measurements matter most when sensing time, computing power or access to reference data is limited?

## TinyMI · Single-lead ECG classification

**Selected for the 2026 National Undergraduate Innovation and Entrepreneurship Training Program**

Our team developed TinyMI, a compact model that combines heartbeat shape and timing to classify single-lead ECG beats into five categories. On the MIT-BIH Arrhythmia Database, we used separate patients for training and testing and compared four models across five runs.

| Model parameters | Mean AUC | Sensitivity to ventricular ectopic beats |
| --- | --- | --- |
| 13,200 | 0.920 | 90.6% |

Removing the timing branch reduced sensitivity to ventricular ectopic beats by **9.1 percentage points** on average. We also evaluated supervised adaptation on the INCART database. The next step is to measure latency, memory use and energy consumption on portable hardware.

## Research in progress

- **Incomplete multi-view fusion.** When some inputs are missing, how does adjusting class probabilities toward a reference distribution affect prediction risk? This work identifies conditions under which the adjustment changes the predictions a model can learn.
- **IoT air quality monitoring.** Building on work on temperature correction and cross-site calibration of PM₂.₅ sensors, this project examines how a gateway can schedule limited reference checks when replies arrive late.
- **Photovoltaic power and grid operation.** Our analysis uses measured perovskite solar power output to identify when different voltage models lead to different decisions about curtailing generation on distribution feeders.
- **ECG waveform analysis.** A protocol under development uses the PhysioNet QT Database to assess T-wave peak detection and disagreement between annotators.

Manuscripts are in preparation. Prospective submission venues include ICML and *Information Fusion*.

## Selected team honors

| Competition | Result |
| --- | --- |
| 8th Global Campus AI Algorithm Elite Competition · Nanjing, 2026 | **Second Prize, National Finals** |
| 28th China Robot and Artificial Intelligence Competition · AI Innovation | Third Prize, National Finals |
| 2026 RoboCom Robot Developer Competition · Application Scenario Analysis | Third Prize, National Finals |
| 13th National College Student Next-Generation Information and Communication Technology Competition · 5G+ Innovative Applications | Merit Award, National Finals |
| 2026 FLTRP Guocai Cup “Understanding Contemporary China” · Emerging Engineering | Silver Award, Fujian Division · National Finalist |

## Industry experience

Former intern at Coca-Cola.
