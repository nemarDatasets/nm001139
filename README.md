[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001139-blue)](https://doi.org/10.82901/nemar.nm001139)

# Scream's roughness grants privileged access to the brain during sleep.

## What this dataset is

BIDS (raw) EEG dataset: Scream's roughness grants privileged access to the brain during sleep.. This deposit contains 17 participant(s); 53 EEG recording(s); task(s): emosleepexppostsleep50hz, emosleepexppresleep, emosleepexppresleep50hz, emosleepexpsleep150hz, emosleepexpsleep50hz, emosleepexpsleepbis50hz, emosleeppostsleep50hz, emosleeppresleep50hz, emosleepsleep50hz, exppostsleep, exppostsleep50hz, exppostsleepbis50hz, exppresleep, exppresleep50hz, expsleep50hz, expsleeplasthalfhour50hz. Source record: https://zenodo.org/records/8407716.
The dataset contains EEG recordings pre- (with the presleep tag), during (with the sleep tag) and post- (with the postsleep tag) sleep during a evening to morning experimental session. During the EEG recordings, participants were exposed to sounds with various emotional intensity. Half of the stimuli were pseudo-words uttered with an angry or neutral voice. Details about these stimuli can be found here: https://doi.org/10.1093/texcom/tgac003. The other half of the stimuli were vocalizations shouted loudly or screamed. For more information by https://doi.org/10.1016/j.cub.2015.06.043

This BIDS dataset contains 53 recordings (53 BrainVision) from 17 subject labels, 169.3 h of data in total (measured from the file headers).


## Citation and contact

Legendre, Guillaume Yann Theodore, Moyne, Maeva, Domínguez-Borràs, Judith, Kumar, Samika, Sterpenich, Virginie, Schwartz, Sophie, Arnal, Luc Henri. "Scream's roughness grants privileged access to the brain during sleep.". https://zenodo.org/records/8407716. This deposit is a signal-identical BIDS conversion of that release.

## Source
Upstream record: Scream's roughness grants privileged access to the brain during sleep., https://doi.org/10.5281/zenodo.8407716 (CC-BY-4.0), retrieved 2026-12-05.
Associated publication: https://doi.org/10.1093/texcom/tgac003

Participant count: the associated publication (https://doi.org/10.1093/texcom/tgac003) reports a final group of 13 participants, of whom 10 had reliable overnight EEG, while the upstream file names carry 17 distinct subject numbers; the Zenodo record does not state why the numbers differ or which subject numbers were excluded, and the labels are used as-is with no mapping added.

## What was converted
- Every EEG/physiological recording in EDF, BDF, BrainVision or WFDB format found in the upstream record, one BIDS recording per upstream file. Subject, session, task and run labels come from the upstream file and folder names.
- BrainVision files (header, marker and data file) are copied unmodified apart from file renaming and the references between the three files; the markers are also listed in `events.tsv`.

- The free-text `[Comment]` block of the BrainVision headers (amplifier set-up and impedance table, which the NEMAR identifier screen flags as possible names) was emptied (the `[Comment]` section header is kept, its text is removed) in all 3 headers; channel table, markers and data are unchanged.

- Anonymisation edit in BrainVision marker files: the acquisition date/time field of the `New Segment` marker is set to `19000101000000000000` in 53 of the 53 .vmrk files (the NEMAR identifier sanitiser replaces the recording date); marker positions, types and descriptions are unchanged.

## What was left out
Everything that is not a raw recording: stimulus files, analysis code, derived or preprocessed data, documents, spreadsheets and archives. See the upstream record above for those files. No per-subject demographics were added: `participants.tsv` lists the subject labels only.

## Conversion

Packaged as BIDS EEG (`DatasetType`: `raw`) with BIDS sidecars without altering the underlying signal values. Sidecar sampling frequency: 500.0 Hz.

## Licence and ethics status (2026-12-05)

- Licence recorded for this deposit: CC-BY-4.0 (matching the open licence stated by the source record).
- Ethics approvals recorded in dataset_description.json: Finally, all participants gave written informed consent, and the experimental protocol was approved by the local Ethical Committee of the University of Geneva, in accordance with the Declaration of Helsinki. (https://doi.org/10.1093/texcom/tgac003).

## At a glance

- 17 participant(s); 53 EEG recording(s); task(s): emosleepexppostsleep50hz, emosleepexppresleep, emosleepexppresleep50hz, emosleepexpsleep150hz, emosleepexpsleep50hz, emosleepexpsleepbis50hz, emosleeppostsleep50hz, emosleeppresleep50hz, emosleepsleep50hz, exppostsleep, exppostsleep50hz, exppostsleepbis50hz, exppresleep, exppresleep50hz, expsleep50hz, expsleeplasthalfhour50hz; device (sidecar): Brain Products; sampling 500.0 Hz (conversion is signal-identical; details in Conversion above).
