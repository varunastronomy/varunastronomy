<div align="center">
  <h1><img src="assets/profile/portfolio-banner.webp" width="1440" alt="M. Varun · Scientific Software Developer · Geospatial ML · Earth Observation"></h1>

  I build Python pipelines for satellite imagery, from data preparation and model validation to GIS-ready maps.

  PhD Research Scholar · CHRIST (Deemed to be University), Bengaluru, India

  [![Software](https://img.shields.io/badge/Research_Software-21_Featured_Projects-D9A659?style=for-the-badge)](#research-software-command-deck)
  [![Research](https://img.shields.io/badge/Peer--Reviewed_Research-4_Papers-E3BD79?style=for-the-badge)](#-peer-reviewed-science)
  [![GitHub](https://img.shields.io/badge/GitHub-varunastronomy-1D1913?style=for-the-badge&logo=github)](https://github.com/varunastronomy)

  [Satellite vision and language](#satellite-vision-and-language) · [Satellite analytics](#satellite-analytics) · [Geospatial intelligence](#geospatial-intelligence) · [CPU inference capstone](#cpu-inference-capstone) · [Orbit classification](#orbit-classification) · [Orbit estimation](#orbit-estimation) · [Spacecraft telemetry](#spacecraft-telemetry) · [Earth observation](#earth-observation)
</div>

## Satellite vision and language

### Satellite Spatial VQA

10/24 correct for the base model, tuned model, and shuffled-image control. [Code and results](https://github.com/varunastronomy/satellite-spatial-vqa)

<p align="center">
  <a href="https://github.com/varunastronomy/satellite-spatial-vqa"><img src="assets/projects/satellite-vision-language/vqa-cover.webp" width="960" alt="Satellite Spatial VQA cover using real satellite imagery"></a>
</p>

<p align="center">
  <a href="https://github.com/varunastronomy/satellite-spatial-vqa"><img src="assets/projects/satellite-vision-language/vqa-demo.gif" width="960" alt="Animated replay of Satellite Spatial VQA results"></a>
</p>

<sub><a href="https://github.com/varunastronomy/satellite-spatial-vqa/blob/main/DATA_SOURCES.md">Imagery and model credits</a></sub>

### Satellite Building Grounding

4/6 correct across three SpaceNet 7 sites with two supplied boxes per image. [Code and results](https://github.com/varunastronomy/satellite-building-grounding)

<p align="center">
  <a href="https://github.com/varunastronomy/satellite-building-grounding"><img src="assets/projects/satellite-vision-language/grounding-cover.webp" width="960" alt="Satellite Building Grounding cover using real satellite imagery"></a>
</p>

<p align="center">
  <a href="https://github.com/varunastronomy/satellite-building-grounding"><img src="assets/projects/satellite-vision-language/grounding-demo.gif" width="960" alt="Animated replay of Satellite Building Grounding results"></a>
</p>

<sub><a href="https://github.com/varunastronomy/satellite-building-grounding/blob/main/DATA_SOURCES.md">Imagery and model credits</a></sub>

### Satellite Change Captioning

3/6 correct across three SpaceNet 7 pairs and their reversed versions. [Code and results](https://github.com/varunastronomy/satellite-change-captioning)

<p align="center">
  <a href="https://github.com/varunastronomy/satellite-change-captioning"><img src="assets/projects/satellite-vision-language/captions-cover.webp" width="960" alt="Satellite Change Captioning cover using real satellite imagery"></a>
</p>

<p align="center">
  <a href="https://github.com/varunastronomy/satellite-change-captioning"><img src="assets/projects/satellite-vision-language/captions-demo.gif" width="960" alt="Animated replay of Satellite Change Captioning results"></a>
</p>

<sub><a href="https://github.com/varunastronomy/satellite-change-captioning/blob/main/DATA_SOURCES.md">Imagery and model credits</a></sub>

### Satellite Image Retrieval

Relevant tile ranked first for 2/4 queries. Mean nDCG@5 was 0.682 across galleries of 3 to 7 tiles. [Code and results](https://github.com/varunastronomy/satellite-image-retrieval)

<p align="center">
  <a href="https://github.com/varunastronomy/satellite-image-retrieval"><img src="assets/projects/satellite-vision-language/retrieval-cover.webp" width="960" alt="Satellite Image Retrieval cover using real satellite imagery"></a>
</p>

<p align="center">
  <a href="https://github.com/varunastronomy/satellite-image-retrieval"><img src="assets/projects/satellite-vision-language/retrieval-demo.gif" width="960" alt="Animated replay of Satellite Image Retrieval results"></a>
</p>

<sub><a href="https://github.com/varunastronomy/satellite-image-retrieval/blob/main/DATA_SOURCES.md">Imagery and model credits</a></sub>

## Satellite analytics

### Urban Form Mapping with Sentinel-1 and Sentinel-2

62.8% fused accuracy over 5,605 patches in six held-out cities, with a measured radar fallback. [Project and results](https://github.com/varunastronomy/satellite-analytics-portfolio/tree/main/02-urban-form-mapping)

<p align="center">
  <a href="https://github.com/varunastronomy/satellite-analytics-portfolio/tree/main/02-urban-form-mapping"><img src="assets/projects/satellite-analytics/urban-form-cover.webp" width="1440" alt="Whole-city urban form benchmark with paired radar and optical samples."></a>
</p>

<p align="center">
  <a href="https://github.com/varunastronomy/satellite-analytics-portfolio/tree/main/02-urban-form-mapping"><img src="assets/projects/satellite-analytics/sensor-fallback-replay.gif" width="1280" alt="Looping six-city demonstration comparing fused predictions with radar-only fallback."></a>
</p>

<p align="center"><sub>Sentinel imagery from <a href="https://github.com/zhu-xlab/So2Sat-LCZ42">So2Sat LCZ42</a> · <a href="https://creativecommons.org/licenses/by-sa/4.0/">CC BY-SA 4.0</a></sub></p>

### Reproducible Satellite Inference Runner

Resumed a real mixed batch after SIGTERM with matching artifact hashes. A single changed input reprocessed one job. [Project and results](https://github.com/varunastronomy/satellite-analytics-portfolio/tree/main/03-satellite-inference-runner)

<p align="center">
  <a href="https://github.com/varunastronomy/satellite-analytics-portfolio/tree/main/03-satellite-inference-runner"><img src="assets/projects/satellite-analytics/runner-cover.webp" width="1440" alt="Four-job satellite inference benchmark with measured processing time and memory."></a>
</p>

<p align="center">
  <a href="https://github.com/varunastronomy/satellite-analytics-portfolio/tree/main/03-satellite-inference-runner"><img src="assets/projects/satellite-analytics/resume-replay.gif" width="1440" alt="Looping recovery demonstration showing per-run cache reuse and changed inputs."></a>
</p>

## Geospatial intelligence

### Urban Growth Intelligence

Bengaluru built-up expansion benchmark with 112,560 held-out raster cells. [Project and results](https://github.com/varunastronomy/agt-geospatial-intelligence/tree/main/Projects/01-urban-growth-intelligence)

<table>
  <tr>
    <td width="50%" align="center"><a href="https://github.com/varunastronomy/agt-geospatial-intelligence/tree/main/Projects/01-urban-growth-intelligence"><img src="assets/projects/geospatial-intelligence/urban-results.png" width="390" alt="Built-up growth reference map and held-out model scores"></a><br><strong>Holdout maps</strong></td>
    <td width="50%" align="center"><a href="https://github.com/varunastronomy/agt-geospatial-intelligence/tree/main/Projects/01-urban-growth-intelligence"><img src="assets/projects/geospatial-intelligence/urban-growth.gif" width="390" alt="Five GHSL built-surface epochs from 2000 to 2020"></a><br><strong>Built-up growth replay</strong></td>
  </tr>
</table>

### Sentinel-1 Ground Motion

Coherence-screened line-of-sight displacement from public Sentinel-1 interferograms over Campi Flegrei. [Project and results](https://github.com/varunastronomy/agt-geospatial-intelligence/tree/main/Projects/02-sentinel1-deformation)

<table>
  <tr>
    <td width="50%" align="center"><a href="https://github.com/varunastronomy/agt-geospatial-intelligence/tree/main/Projects/02-sentinel1-deformation"><img src="assets/projects/geospatial-intelligence/sentinel1-results.png" width="390" alt="Relative displacement rate and Sentinel-1 coherence"></a><br><strong>Displacement and coherence maps</strong></td>
    <td width="50%" align="center"><a href="https://github.com/varunastronomy/agt-geospatial-intelligence/tree/main/Projects/02-sentinel1-deformation"><img src="assets/projects/geospatial-intelligence/sentinel1-ground-motion.gif" width="390" alt="Eleven measured epochs of relative ground displacement"></a><br><strong>Relative displacement replay</strong></td>
  </tr>
</table>

### Climate Heat Exposure

Population-weighted heat exposure across 26 warm seasons in the Bengaluru region. [Project and results](https://github.com/varunastronomy/agt-geospatial-intelligence/tree/main/Projects/03-climate-heat-exposure)

<table>
  <tr>
    <td width="50%" align="center"><a href="https://github.com/varunastronomy/agt-geospatial-intelligence/tree/main/Projects/03-climate-heat-exposure"><img src="assets/projects/geospatial-intelligence/climate-results.png" width="390" alt="Bengaluru area heat-exposure map and district-level uncertainty"></a><br><strong>Exposure and uncertainty maps</strong></td>
    <td width="50%" align="center"><a href="https://github.com/varunastronomy/agt-geospatial-intelligence/tree/main/Projects/03-climate-heat-exposure"><img src="assets/projects/geospatial-intelligence/climate-heat-exposure.gif" width="390" alt="Annual heat exposure from 2000 to 2025"></a><br><strong>Warm-season heat replay</strong></td>
  </tr>
</table>

## CPU inference capstone

<p align="center">
  <a href="https://github.com/varunastronomy/space-data-cpu-inference"><img src="assets/projects/cpu-inference-capstone/cover.webp" width="760" alt="CPU inference pipeline cover showing two replay paths and their shared report format"></a>
  <br><strong><a href="https://github.com/varunastronomy/space-data-cpu-inference">Reproducible CPU Inference for Space Data</a></strong>
  <br><sub>Orbit estimation and abstention, archived NASA/JPL telemetry replay, and FP32 versus INT8 evidence · 82.8 ms p95 for a simulated orbit request.</sub>
</p>

<table>
  <tr>
    <td width="50%" align="center"><a href="https://github.com/varunastronomy/space-data-cpu-inference#orbit-classification-and-abstention"><img src="assets/projects/cpu-inference-capstone/orbit-policy.gif" width="100%" alt="Loop showing how the capstone accepts a supported synthetic orbit and withholds a larger unfamiliar orbit"></a><br><strong>Orbit decision replay</strong></td>
    <td width="50%" align="center"><a href="https://github.com/varunastronomy/space-data-cpu-inference#cpu-latency-size-and-memory"><img src="assets/projects/cpu-inference-capstone/cpu-tradeoffs.gif" width="100%" alt="Loop comparing full precision and INT8 ONNX models by file size and p95 request latency"></a><br><strong>FP32 and INT8 CPU benchmark</strong></td>
  </tr>
</table>

<p align="center"><sub><a href="https://github.com/varunastronomy/space-data-cpu-inference#results">Measured results</a> · <a href="https://github.com/varunastronomy/space-data-cpu-inference#run-both-examples">Run both examples</a></sub></p>

## Orbit classification

<p align="center">
  <a href="https://github.com/varunastronomy/orbit-family-classification"><img src="assets/projects/orbit-family-classification/cover.webp" width="760" alt="Synthetic orbit classification benchmark with a scatter plot of held-out orbital inclination and eccentricity"></a>
  <br><strong><a href="https://github.com/varunastronomy/orbit-family-classification">Orbit Family Classification with Calibrated Abstention</a></strong>
  <br><sub>706 synthetic trajectories · physics feature ablation · confidence testing on four unfamiliar orbit families.</sub>
</p>

<table>
  <tr>
    <td width="50%" align="center"><a href="https://github.com/varunastronomy/orbit-family-classification#animated-demos"><img src="assets/projects/orbit-family-classification/physics-ablation.gif" width="100%" alt="Loop comparing model performance with and without orbital features"></a><br><strong>Physics feature ablation</strong></td>
    <td width="50%" align="center"><a href="https://github.com/varunastronomy/orbit-family-classification#animated-demos"><img src="assets/projects/orbit-family-classification/abstention-replay.gif" width="100%" alt="Loop comparing confidence-only decisions with orbital support checks and showing an unfamiliar family that the checks miss"></a><br><strong>When the model abstains</strong></td>
  </tr>
</table>

<p align="center"><sub><a href="https://github.com/varunastronomy/orbit-family-classification#held-out-results">Held-out results and failure cases</a></sub></p>

## Orbit estimation

<p align="center">
  <a href="https://github.com/varunastronomy/sparse-orbit-estimation-benchmark"><img src="assets/projects/sparse-orbit-estimation/cover.webp" width="760" alt="Sparse-observation orbit estimation benchmark cover showing a simulated orbit and marked observation gaps"></a>
  <br><strong><a href="https://github.com/varunastronomy/sparse-orbit-estimation-benchmark">Sparse-Observation Orbit Estimation</a></strong>
  <br><sub>36 held-out synthetic trajectories · 71.4 m position RMSE and 95.0% uncertainty coverage in the gap scenario.</sub>
</p>

<table>
  <tr>
    <td width="50%" align="center"><a href="https://github.com/varunastronomy/sparse-orbit-estimation-benchmark#animated-demos"><img src="assets/projects/sparse-orbit-estimation/gap-replay.gif" width="100%" alt="Loop comparing constant-velocity and physics-based prediction errors through a simulated measurement gap"></a><br><strong>Observation gap replay</strong></td>
    <td width="50%" align="center"><a href="https://github.com/varunastronomy/sparse-orbit-estimation-benchmark#animated-demos"><img src="assets/projects/sparse-orbit-estimation/gate-tradeoff.gif" width="100%" alt="Loop comparing a Kalman filter's response to biased sensor readings and unexpected orbital motion"></a><br><strong>Sensor bias and unexpected motion</strong></td>
  </tr>
</table>

<p align="center"><sub><a href="https://github.com/varunastronomy/sparse-orbit-estimation-benchmark#results">Benchmark results and limitations</a></sub></p>

## Spacecraft telemetry

<p align="center">
  <a href="https://github.com/varunastronomy/spacecraft-telemetry-anomaly-detection#animated-examples"><img src="assets/projects/spacecraft-telemetry-anomaly-detection.webp" width="760" alt="Concept illustration for Spacecraft Telemetry Anomaly Detection, showing a research satellite above Earth"></a>
  <br><strong><a href="https://github.com/varunastronomy/spacecraft-telemetry-anomaly-detection">Spacecraft Telemetry Anomaly Detection</a></strong>
  <br><sub>Historical ESA and NASA/JPL anomaly benchmarks with a restartable shadow replay.</sub>
</p>

<table>
  <tr>
    <td width="50%" align="center"><a href="https://github.com/varunastronomy/spacecraft-telemetry-anomaly-detection#animated-examples"><img src="assets/projects/spacecraft-telemetry-anomaly-detection/nasa-telemetry-replay.gif" width="100%" alt="Loop of archived SMAP telemetry with a labeled anomaly and alerts inside and outside the reference interval"></a><br><strong>NASA/JPL telemetry replay</strong></td>
    <td width="50%" align="center"><a href="https://github.com/varunastronomy/spacecraft-telemetry-anomaly-detection#animated-examples"><img src="assets/projects/spacecraft-telemetry-anomaly-detection/shadow-policy-results.gif" width="100%" alt="Loop comparing measured false alerts, missed events, and shadow replay recovery checks"></a><br><strong>Alert tradeoff and rollback checks</strong></td>
  </tr>
</table>

<p align="center"><sub>Concept cover by ImageGen · GIFs use historical telemetry and recorded results · <a href="https://github.com/varunastronomy/spacecraft-telemetry-anomaly-detection/blob/main/assets/shadow-policy-summary.webp">Alert comparison</a> · <a href="https://github.com/varunastronomy/spacecraft-telemetry-anomaly-detection#results">Benchmark results</a></sub></p>

## Earth observation

<p align="center">
  <a href="https://github.com/varunastronomy/sentinel-urban-change#satellite-images-and-gifs"><img src="assets/projects/sentinel-urban-change.webp" width="760" alt="Urban change detection using two real Sentinel-2 acquisitions over Chongqing and a candidate change overlay"></a>
  <br><strong><a href="https://github.com/varunastronomy/sentinel-urban-change">Urban Change Detection with Sentinel-2</a></strong>
  <br><sub>Compare two satellite images and export candidate urban changes as a GeoTIFF and GIS polygons.</sub>
</p>

<table>
  <tr>
    <td width="50%" align="center">
  <a href="https://github.com/varunastronomy/sentinel-flood-mapping"><img src="assets/projects/sentinel-flood-mapping.webp" width="100%" alt="Open Flood Mapping at 10 m, a Sentinel-1 and terrain benchmark"></a>
  <br><strong><a href="https://github.com/varunastronomy/sentinel-flood-mapping">Flood Mapping at 10 m with Sentinel-1 and Terrain Data</a></strong>
  <br><sub>Native-resolution benchmark on 103 satellite tiles from 38 events, with eight activations held out for testing.</sub>
  <br><sub>AI-generated project illustration · <a href="https://github.com/varunastronomy/sentinel-flood-mapping#results-on-eight-new-holdout-events">Measured results</a></sub>
    </td>
    <td width="50%" align="center">
  <a href="https://github.com/varunastronomy/early-season-crop-mapping"><img src="assets/projects/early-season-crop-mapping.webp" width="100%" alt="Open Early-season Crop Mapping, a Sentinel-2 project on classifying farm parcels"></a>
  <br><strong><a href="https://github.com/varunastronomy/early-season-crop-mapping">Early-season crop mapping</a></strong>
  <br><sub>Sentinel-2 crop classification benchmarked on 120,000 parcel-years, with a batch pipeline for new fields.</sub>
  <br><sub>AI-generated project illustration · <a href="https://github.com/varunastronomy/early-season-crop-mapping#satellite-views-of-the-2018-holdout">Real satellite maps and results</a></sub>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td width="50%" align="center"><a href="https://github.com/varunastronomy/sentinel-urban-change#satellite-images-and-gifs"><img src="assets/projects/sentinel-urban-change/chongqing-change-review.gif" width="100%" alt="Loop of real Chongqing imagery, model predictions, and benchmark errors"></a><br><strong>Chongqing before, after and reference check</strong></td>
    <td width="50%" align="center"><a href="https://github.com/varunastronomy/sentinel-urban-change#satellite-images-and-gifs"><img src="assets/projects/sentinel-urban-change/brittany-geotiff-to-gis.gif" width="100%" alt="Loop of real Brittany imagery, the change raster and exported GIS polygons"></a><br><strong>Brittany GeoTIFF to GIS demo</strong></td>
  </tr>
</table>

<p align="center"><sub>Modified Copernicus Sentinel data 2017–2018 · <a href="https://github.com/varunastronomy/sentinel-urban-change#benchmark-results">Benchmark results and sources</a></sub></p>

<table>
  <tr>
    <td width="50%" align="center"><a href="https://github.com/varunastronomy/sentinel-flood-mapping#satellite-and-holdout-animations"><img src="assets/projects/sentinel-flood-mapping/radar-to-flood-map.gif" width="100%" alt="Loop showing real Sentinel-1 radar before and after a flood, model predictions, and reference comparison"></a><br><strong>Real radar and flood predictions</strong></td>
    <td width="50%" align="center"><a href="https://github.com/varunastronomy/sentinel-flood-mapping#results-on-eight-new-holdout-events"><img src="assets/projects/sentinel-flood-mapping/eight-event-benchmark.gif" width="100%" alt="Loop comparing measured flood IoU across eight unseen events"></a><br><strong>Held-out benchmark results</strong></td>
  </tr>
</table>

<p align="center"><sub>Radar imagery contains modified Copernicus Sentinel data 2021–2022. Source and validation details are in the project.</sub></p>

## About me

My Earth observation portfolio covers early-season crop classification, flood extent mapping, and urban change detection with Sentinel imagery. I test models on held-out data, document where they succeed and fail, and export results as GeoTIFFs and GIS polygons. My PhD research in X-ray astronomy adds experience with mission data, statistical inference, and uncertainty analysis.

<div align="center">
  <img src="assets/varun-cosmic-command-center.png" width="100%" alt="Cosmic research command centre representing scientific software and mission-data analysis">
</div>

```text
MISSION DATA → CALIBRATION → TIMING + SPECTRA → INFERENCE → PEER-REVIEWED SCIENCE
     🛰️             ⚙️              📈               🧠                🌌
```

<div align="center">
  <img src="assets/research-workflow.gif" width="100%" alt="Synthetic workflow from space data through analysis and interpretation">
  <br><sub><b>Synthetic portfolio visualisation:</b> conceptual workflow, not observational data.</sub>
</div>

## Dynamic universe

These loops connect the portfolio's software themes to the astrophysical systems being studied.

<table>
  <tr>
    <td width="50%" align="center"><img src="assets/dynamic-universe/neutron-star-burst.gif" width="100%" alt="Synthetic thermonuclear burst on an accreting neutron star"><br><b>Thermonuclear neutron-star burst</b><br><sub>Runaway surface burning motivates burst timing, morphology, spectroscopy, and oscillation searches.</sub></td>
    <td width="50%" align="center"><img src="assets/dynamic-universe/spinning-black-hole.gif" width="100%" alt="Synthetic rotating black hole and relativistic accretion flow"><br><b>Rotating black hole</b><br><sub>Relativistic accretion links high-energy observations to compact-object geometry and strong gravity.</sub></td>
  </tr>
  <tr>
    <td width="50%" align="center"><img src="assets/dynamic-universe/neutron-star-jets.gif" width="100%" alt="Synthetic accreting neutron star with bipolar jets"><br><b>Neutron-star jets</b><br><sub>Accretion, magnetic fields, and outflows connect timing and spectral state evolution.</sub></td>
    <td width="50%" align="center"><img src="assets/dynamic-universe/stellar-flare.gif" width="100%" alt="Synthetic magnetic flare above a stellar surface"><br><b>Magnetic stellar flare</b><br><sub>Transient detection and time-resolved analysis reveal rapid energy release in magnetised plasma.</sub></td>
  </tr>
  <tr>
    <td colspan="2" align="center"><img src="assets/dynamic-universe/accreting-binary.gif" width="70%" alt="Synthetic binary system transferring matter into an accretion disk"><br><b>Accreting compact binary</b><br><sub>Roche-lobe overflow feeds the disc–compact-object system that underpins the portfolio's mission pipelines, HIDs, timing, and spectroscopy.</sub></td>
  </tr>
</table>

> **Visualisation note:** These are AI-created conceptual illustrations with subtle presentation animation. They are not numerical simulations, observational data, or scale-accurate physical models.

## Technical flight deck

<p align="center">
  <img src="https://img.shields.io/badge/Python-Scientific_Computing-3776AB?style=flat-square&logo=python&logoColor=white">
  <img src="https://img.shields.io/badge/Linux-Research_Automation-FCC624?style=flat-square&logo=linux&logoColor=black">
  <img src="https://img.shields.io/badge/HEASoft-Mission_Analysis-143D59?style=flat-square">
  <img src="https://img.shields.io/badge/XSPEC-Spectral_Inference-702963?style=flat-square">
  <img src="https://img.shields.io/badge/Stingray-X--ray_Timing-00A6A6?style=flat-square">
  <img src="https://img.shields.io/badge/Astropy-FITS_%26_Time-FF7A00?style=flat-square&logo=astropy&logoColor=white">
  <img src="https://img.shields.io/badge/GitHub_Actions-Validation-2088FF?style=flat-square&logo=githubactions&logoColor=white">
</p>

**Mission experience:** NICER · NuSTAR · AstroSat · RXTE · Insight-HXMT · XPoSat · IXPE<br>
**Methods:** event processing · GTIs · HIDs · power spectra · FFT/\(Z^2\) searches · PyXspec · MCMC · uncertainty propagation

## Research-software command deck

### Mission processing and products

| Project | Capability |
|---|---|
| [Varun's Custom NICER Pipeline](https://github.com/varunastronomy/varun-custom-nicer-pipeline) | Fault-isolated observation reduction and product orchestration |
| [Spectral Product Generation](https://github.com/varunastronomy/spectral-product-generation) | Concurrent spectra, backgrounds, responses, and grouping |
| [PhotonForge](https://github.com/varunastronomy/photonforge-xray-light-curves) | GTI-aware source, background, and net light curves |
| [NuSTAR Archive Downloader](https://github.com/varunastronomy/nustar-public-archive-downloader) | Public-catalogue queries and concurrent AWS acquisition |
| [HXMT Processing Orchestrator](https://github.com/varunastronomy/custom-hxmt-processing-orchestrator) | Transparent research-stage HE/ME/LE orchestration template |

### Timing and transient signals

| Project | Capability |
|---|---|
| [BurstScope](https://github.com/varunastronomy/burstscope-xray-characterisation) | Burst morphology, timing landmarks, and GTIs |
| [Burst Oscillation Search](https://github.com/varunastronomy/burst-oscillation-search) | Trial-aware FFT and \(Z^2_1\) candidate search |
| [mHz QPO Search](https://github.com/varunastronomy/mhz-qpo-search) | Energy-resolved Lomb–Scargle exploration |
| [kHz QPO Search](https://github.com/varunastronomy/khz-qpo-search) | Multi-observation high-frequency search |
| [RMS Spectrum Analyzer](https://github.com/varunastronomy/rms-spectrum-analyzer) | GTI-aware PDS and energy-resolved fractional RMS |
| [X-ray Dip Classifier](https://github.com/varunastronomy/xray-dip-classifier) | Interactive dipping-event annotation |

### Spectroscopy and inference

| Project | Capability |
|---|---|
| [XSpecFit](https://github.com/varunastronomy/xspecfit-spectral-fitting) | PyXspec fitting, confidence reporting, and review |
| [FluxTrace](https://github.com/varunastronomy/fluxtrace-xray-flux-analysis) | Total, intrinsic, bolometric, and component fluxes |
| [PyXspec MCMC Explorer](https://github.com/varunastronomy/pyxspec-mcmc-explorer) | Goodman–Weare chains and posterior visualisation |
| [Accretion Rate Calculator](https://github.com/varunastronomy/accretion-rate-calculator) | Uncertainty-aware accretion diagnostics |
| [Spectral Radius Calculator](https://github.com/varunastronomy/spectral-radius-calculator) | Model-dependent disk and blackbody radii |

### State evolution and visualisation

| Project | Capability |
|---|---|
| [Hardness Intensity Generator](https://github.com/varunastronomy/hardness-intensity-generator) | Background-subtracted HIDs and FITS tables |
| [HID Parameter Animator](https://github.com/varunastronomy/hid-parameter-animator) | Time-ordered HID and parameter animations |
| [Parameter Trend Explorer](https://github.com/varunastronomy/xray-parameter-trend-explorer) | Interactive all-pairs trend screening |

> Each project documents assumptions, dependencies, permission terms, and validation boundaries. Syntax success is not presented as scientific validation.

## Live repository index

Automatically refreshed daily and available on demand.

<!-- REPOSITORY_INDEX_START -->
- [accretion-rate-calculator](https://github.com/varunastronomy/accretion-rate-calculator) — Independent X-ray astronomy research software by M. Varun.
- [burst-oscillation-search](https://github.com/varunastronomy/burst-oscillation-search) — Search X-ray burst event data for trial-corrected FFT and Z-squared oscillation candidates.
- [burstscope-xray-characterisation](https://github.com/varunastronomy/burstscope-xray-characterisation) — Interactive Python workflow for measuring timing landmarks and generating GTIs from thermonuclear X-ray burst light curves.
- [custom-hxmt-processing-orchestrator](https://github.com/varunastronomy/custom-hxmt-processing-orchestrator) — Independent X-ray astronomy research software by M. Varun.
- [fluxtrace-xray-flux-analysis](https://github.com/varunastronomy/fluxtrace-xray-flux-analysis) — Measure model-dependent X-ray fluxes and uncertainties across observation sets with PyXspec.
- [hardness-intensity-generator](https://github.com/varunastronomy/hardness-intensity-generator) — Generate background-subtracted X-ray hardness-intensity diagrams and reusable FITS products.
- [hid-parameter-animator](https://github.com/varunastronomy/hid-parameter-animator) — Independent X-ray astronomy research software by M. Varun.
- [khz-qpo-search](https://github.com/varunastronomy/khz-qpo-search) — Independent X-ray astronomy research software by M. Varun.
- [mhz-qpo-search](https://github.com/varunastronomy/mhz-qpo-search) — Independent X-ray astronomy research software by M. Varun.
- [nustar-public-archive-downloader](https://github.com/varunastronomy/nustar-public-archive-downloader) — Independent X-ray astronomy research software by M. Varun.
- [photonforge-xray-light-curves](https://github.com/varunastronomy/photonforge-xray-light-curves) — PhotonForge: concurrent, GTI-aware X-ray light-curve generation and background subtraction
- [pyxspec-mcmc-explorer](https://github.com/varunastronomy/pyxspec-mcmc-explorer) — Independent X-ray astronomy research software by M. Varun.
- [rms-spectrum-analyzer](https://github.com/varunastronomy/rms-spectrum-analyzer) — Measure GTI-aware, energy-resolved X-ray fractional RMS with Stingray.
- [spectral-product-generation](https://github.com/varunastronomy/spectral-product-generation) — Concurrent, GTI-aware generation and organization of X-ray spectra, responses, backgrounds, and analysis products.
- [spectral-radius-calculator](https://github.com/varunastronomy/spectral-radius-calculator) — Independent X-ray astronomy research software by M. Varun.
- [varun-custom-nicer-pipeline](https://github.com/varunastronomy/varun-custom-nicer-pipeline) — M. Varun's independent, fault-tolerant Python pipeline for NICER data reduction and Level-3 product orchestration.
- [xray-dip-classifier](https://github.com/varunastronomy/xray-dip-classifier) — Independent X-ray astronomy research software by M. Varun.
- [xray-parameter-trend-explorer](https://github.com/varunastronomy/xray-parameter-trend-explorer) — Independent X-ray astronomy research software by M. Varun.
- [xspecfit-spectral-fitting](https://github.com/varunastronomy/xspecfit-spectral-fitting) — Automate multi-observation X-ray spectral fitting, uncertainty reporting, and review with PyXspec.
<!-- REPOSITORY_INDEX_END -->

## Peer-reviewed science

### First-author research

- **Discovery of a 459 Hz Burst Oscillation in XTE J1810−189 with NICER** — *The Astrophysical Journal* 995, 153 (2025). [DOI](https://doi.org/10.3847/1538-4357/ae21d3)
- **Spectral and Type I X-ray Burst Studies of M15 X-2 Using NICER Observations** — *Journal of High Energy Astrophysics* 49, 100461 (2026). [DOI](https://doi.org/10.1016/j.jheap.2025.100461)
- **Spectral and Type I X-ray Burst Studies of 4U 1702−429 Using AstroSat Observations** — *MNRAS* 529, 2234–2241 (2024). [DOI](https://doi.org/10.1093/mnras/stae636)

### Co-authored research

- **First Polarimetric View of GX 349+2 with IXPE** — *The Astrophysical Journal* 985, 229 (2025). [DOI](https://doi.org/10.3847/1538-4357/add330)

## What I bring to an engineering team

- Python and Linux automation for satellite imagery and space mission archives
- Held-out model evaluation, error analysis, and documented precision–recall tradeoffs
- GeoTIFFs, vector exports, and quality reports that analysts can inspect in a GIS
- Checkpointed processing and reproducible analyses for complex datasets

## Professional direction

Open to geospatial machine learning, Earth observation, scientific software engineering, and space-data engineering roles.

<div align="center">

### `observe → question → build → validate → discover`

[![Explore repositories](https://img.shields.io/badge/Explore-varunastronomy-37C7FF?style=for-the-badge&logo=github&logoColor=white)](https://github.com/varunastronomy?tab=repositories)

<sub>Only professional identity, institutional affiliation, publications, and public GitHub work are presented. No personal contact information is published.</sub>
</div>
