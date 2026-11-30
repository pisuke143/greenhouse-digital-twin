# EDEN — Greenhouse Digital Twin Research Prototype

EDEN (Environmental Digital Twin for Ecosystem Intelligence and Navigation) combines greenhouse telemetry, RGB-D crop observations, physics-guided climate forecasting, and virtual constrained control. This folder packages the historical notebook roadmap, the supplied Kaggle notebook, the supplied run bundle, and a local Three.js replay and scenario twin.

## Current project status

The supplied run is a substantial **research prototype run**, not a fully accepted digital twin. It contains 129,966 telemetry rows, a trained climate checkpoint, three one-step XGBoost baselines, and 1,851 streamed RGB-D pairs. The saved climate run numerically misses two proposed promotion gates, but its forecast scores are also hindsight-conditioned: the model received realized future weather and actuator readings. Those scores do not establish valid forecast skill. Vision training and CQL training were skipped because required calibration, labels, and actuator columns are absent. The MPC result is a surrogate demo with no actuator dispatch.

The audit also found a blocking defect in the saved image index: all 1,851 capture times were collapsed to UTC midnight, and all camera-to-compartment IDs are blank. A corrected notebook is included. Re-run image indexing and processing, with verified camera timezone and camera-to-compartment mapping, before any climate/vision fusion.

## Start here

1. Run `python scripts/serve_twin.py` from this project folder, then open http://127.0.0.1:8765/dashboard/. Three.js modules and the simulation worker require HTTP; do not open index.html with file://. See docs/DIGITAL_TWIN.md.
2. Read docs/RESULTS_AUDIT.md for measured results, failed gates, and data defects.
3. Read docs/PROJECT_STATUS.md for the stage-by-stage completion map.
4. Use Notebooks/EDEN-Kaggle-Streaming-v2.2.0.ipynb as the corrected source for a future Kaggle run. The supplied original is preserved at Notebooks/EDEN-Kaggle-Streaming-Fixed.ipynb.
5. Follow docs/KAGGLE_RUNBOOK.md before rerunning. The corrected notebook has not been run.

## Project contents

- phases/ and Notebooks/ preserve the committed EDEN notebook roadmap through EDEN-08.
- Notebooks/ contains the supplied streaming notebook and corrected v2.2.0 copy.
- results/EDEN_FINAL.zip is the original user-supplied bundle, preserved byte-for-byte.
- reports/, evaluation/, manifests/, configs/, preprocessing/, models/, source_code/, and data/clean_telemetry.parquet are selected, directly reviewable files extracted from the bundle.
- dashboard/ contains a Three.js digital twin with synchronized telemetry replay, six compartments, climate layers, scenario worker, comparison charts, and state export. The earlier results viewer is preserved at dashboard/results.html. All runtime dependencies are vendored locally.
- docs/ records system architecture, run instructions, status, and limitations.

The RGB/depth image caches remain inside the original ZIP to avoid duplicating about 200 MB of files in this folder.

## Reproduction environment

The run manifest records Kaggle GPU execution on a Tesla T4 with Python 3.13.16 and PyTorch 2.11.0+cu130. The local machine used to assemble this folder does not have PyTorch, scikit-learn, joblib, SciPy, installed for model inference. PyArrow was installed to export browser telemetry. Reproduction of the ML pipeline requires Kaggle or a separately provisioned compatible environment. The result ZIP is evidence from the supplied run; the new notebook source is unexecuted.

## Attribution

Maree, S. et al. (2025). 4th Autonomous Greenhouse Challenge: Dwarf Tomato Timeseries and Images, version 1. 4TU.ResearchData. CC BY 4.0. DOI: https://doi.org/10.4121/fa102772-32db-4b30-bace-12f2016722ce.v1.

The official dataset description confirms five-minute timeseries and four RGB-D captures per day per compartment. It does not verify the camera filename timezone or camera-ID crosswalk used in this result bundle; those are intentionally left unresolved.

## No live control

This project sends no commands to physical greenhouse actuators. The MPC output is a virtual demonstration using uncalibrated surrogate dynamics. Do not treat its suggested action as an operational setpoint.


**Forecast metric qualification:** the incoming TFT scores use realized future weather and actuator readings. They are not valid operational forecasting metrics. The corrected notebook is v2.2.0 and is unexecuted.


