# earthquake-analysis
This project implements a streamlined pipeline for seismic waveform analysis using Python and the ObsPy library. The goal is to retrieve, preprocess, analyze, and visualize earthquake data in order to better understand the seismic signals and identify seismic phases.
Data Acquisition

Waveform data is fetched from the IRIS data center using ObsPy’s FDSN client.

Relevant metadata (e.g. station information, event origin time) is also acquired.

Preprocessing

Raw waveforms are cleaned by removing trends (detrending) and mean offsets.

Bandpass filtering is applied to isolate frequency bands of interest and reduce noise.

Analysis & Transformation

Compute spectrograms or other time–frequency representations to examine how signal power varies over time and frequency.

Generate seismograms to observe the waveforms directly.

Employ methods to detect distinct seismic phases (e.g. P‑wave, S‑wave) based on their arrival times and frequency content.

Visualization

Plot seismograms to display raw or filtered waveforms.

Create spectrograms and other frequency‐time plots to reveal features not clearly visible in the time domain.

Annotate visualizations (e.g. marking P/S arrivals) to aid interpretation.

Interpretation

Use the visual and computational results to interpret physical properties of the earthquake signals: phase identification, wave propagation characteristics, signal content, etc.

Compare observations with expected theoretical models or travel‐time curves to validate or refine phase picks.

Outcomes / Purpose:

Demonstrate how seismic data can be processed from raw waveform to interpretable results with open‐source tools.

Provide insights into the structure and characteristics of seismic events through phase detection and time‑frequency analysis.

Create a reproducible workflow that can be extended or adapted for more advanced analysis (e.g. automated event detection, magnitude estimation, tomography).
