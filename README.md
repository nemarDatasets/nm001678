[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001678-blue)](https://doi.org/10.82901/nemar.nm001678)

# Data supporting “Behavioural learning engages intrinsic plasticity in the human motor cortex”

This derivative BIDS conversion contains the complete TMS-EMG portion of version 1 of the pinned KORDS data record (37 participants, 185 source-defined blocks, and 35,150 source trial files). The associated manuscript reports acquisition at 5000 Hz, while every deposited source trial is already at 2000.050001 Hz; the upstream downsampling method and software are not documented.

## Source and scope

Source: https://doi.org/10.18742/34807857.v1 (CC BY 4.0). The registered source title is reproduced verbatim in dataset_description.json. All raw TMS-EMG trial files under `data/S1` through `data/S37` were converted. The source behavioural accelerometry files (36 MATLAB files), measured cTMS waveform resource (one MATLAB file), participants demographics beyond the pseudonymous folder key, and the entire derived `results/` tree were omitted because this deposit is scoped to raw EMG. The source archive and MATLAB files are not shipped.

## Participant and label provenance

Each source folder S1-S37 maps one-to-one to sub-01 through sub-37; the source participants table states one row per participant. Session labels preserve the five source block names: ses-pre1 and ses-pre2 are before training, while ses-post1, ses-post2, and ses-post3 are 5, 30, and 60 minutes after training. task-ctms denotes the source-described controllable-pulse TMS measurement. Each original trial boundary is retained in events.tsv, and trial_type is the exact source TrialType string (for example, PW90-100).

## Conversion

Within each participant and source block, the deposited trial arrays were concatenated in TrialNum order. This BIDS conversion applied no additional filtering, resampling, interpolation, re-referencing, or amplitude scaling. The associated manuscript reports that EMG was acquired at 5000 Hz with a 10–2000 Hz hardware bandpass and a 50 Hz Hum Bug noise eliminator. The source-deposited sampling frequency is the time-vector-derived 2000.050001 Hz present in every source block, so the dataset is labeled as a derivative; the source does not document how or when it was downsampled. Source channels EMG1 (abductor pollicis brevis), TMS (trigger), and EMG2 (abductor digiti minimi) are preserved. Physical units are `n/a` because the source registry record and included README do not document them. BDF data records pad each output by less than 0.4 seconds; the source-sample duration is 23.616171 hours and the final header-derived recording duration is 23.620854 hours.

## Ethics

The associated study manuscript states exactly: “The study was approved by the Research Ethics Committee at King’s College London (Project ID: HR-24/25-39903).” The manuscript is https://doi.org/10.64898/2026.11.19.767269 and describes the same 37-participant cohort and source protocol.

## Licence

The source data record assigns CC BY 4.0 to the data. The separately registered analysis-code item uses MIT and was not converted or included.
