[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001246-blue)](https://doi.org/10.82901/nemar.nm001246)

# Nocturnal Sleep Polysomnography and EEG in Children and Adolescents (DREAM De Gennaro Dataset)

## Overview
This BIDS `raw` dataset contains **30** full-night laboratory polysomnography and electroencephalography (`PSG+EEG`) EDF recordings (**200.79 hours** total header-measured duration; `250.0 Hz` sampling rate across `32` channels, `task-nocturnalsleep`) from **30** children and adolescents (aged 9-14 years; developmental dyslexia participants recruited at the Child and Adolescents Neuropsychiatric Unit of the Bambino Gesu Children's Hospital and age-matched community controls) contributed by Luigi De Gennaro and Serena Scarpelli (Sapienza University of Rome) to the **Dream EEG and Mentation (DREAM)** database.

## Upstream Source Citation & Rights
- **Upstream title (Figshare v1 registry string)**: `DeGennaro_Children&Adolescents` (expanded in BIDS `Name` to state modality, setting/task, and study population)
- **Upstream creators**: Luigi De Gennaro, Serena Scarpelli
- **Pinned dataset release**: DOI `10.6084/m9.figshare.22220701.v1`, Version `1` (https://figshare.com/articles/dataset/DeGennaro_Children_Adolescents/22220701/1)
- **Originating study publication**: Scarpelli, S. et al. (2021). *Sleep-Dependent Memory Consolidation and Dream Recall in Children and Adolescents*. Brain Sciences, 11(1), 73. https://doi.org/10.3390/brainsci11010073
- **DREAM database publication**: Wong, W. et al. (2025). *A dream EEG and mentation database*. Nature Communications. https://doi.org/10.1038/s41467-025-61945-1
- **License**: Creative Commons Attribution 4.0 International (`CC-BY-4.0`, registered in DataCite rights for `10.6084/m9.figshare.22220701.v1`)

## What Is Included vs. Omitted in This BIDS Conversion
- **Converted**: All **30** nocturnal sleep PSG/EEG `.edf` recordings (`sub-*`, `task-nocturnalsleep`, `250.0 Hz`, `32` channels per recording) from the upstream `Data.zip` release, with 256-byte EDF header patient/recording/date fields anonymized (`01.01.85`), accompanied by BIDS channel/EEG JSON sidecars, `participants.tsv` (30 participant IDs), and `derivatives/neuralreport/` QC summary.
- **Omitted**: Non-recording DREAM summary index spreadsheets (`Records.csv` / archive container `Data.zip`), available at the pinned Figshare Version 1 release (https://figshare.com/articles/dataset/DeGennaro_Children_Adolescents/22220701/1).

## Ethics Approvals
- **Originating Sapienza University of Rome study (`10.3390/brainsci11010073`)**: "The study has been approved by the Institutional Review Board of the Department of Psychology (#0001266) and was conducted in accordance with the Declaration of Helsinki."
- **DREAM database project (`10.1038/s41467-025-61945-1`)**: "The Dream EEG and Mentation database project was approved by the Monash University Human Research Ethics Committee (Project ID 31269)."
