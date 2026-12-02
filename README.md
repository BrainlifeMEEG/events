<h1 align="center">Extract Events from MEG/EEG Raw Data</h1>

<p align="center">
  Detect events on the stimulus channel of raw MEG/EEG data with MNE-Python, optionally select and merge event IDs, and save a BIDS-style events.tsv, an events plot and an HTML report.
</p>

<p align="center">
  <a href="https://github.com/brainlife/abcd-spec"><img src="https://img.shields.io/badge/ABCD_Spec-v1.1-green.svg" alt="ABCD Spec v1.1"></a>
  <a href="https://doi.org/10.25663/brainlife.app.666"><img src="https://img.shields.io/badge/Brainlife-brainlife.app.666-blue.svg" alt="Run on brainlife.io"></a>
  <a href="license.txt"><img src="https://img.shields.io/badge/License-AGPL--3.0-lightgrey.svg" alt="License"></a>
</p>

## At a glance

<!-- brainlife-app:begin (generated from the App manifest; edit the manifest, not this block) -->

> **Detect events on the stimulus channel of raw MEG/EEG data with MNE-Python, optionally select and merge event IDs, and save a BIDS-style events.tsv, an events plot and an HTML report.**

Runs `mne.find_events` on the stimulus channel with the given detection options, keeps or drops event IDs with `mne.pick_events` (`include`/`exclude`), merges IDs with `mne.merge_events` (`event_id_combine`) and optionally restricts and labels events by condition (`event_id_condition`). It writes the events as `events.tsv`, an events plot, an MNE HTML report and a `product.json` summary. Use it to create the events file needed for epoching when events are coded on a trigger channel. It needs raw `.fif` data with a stimulus channel.

| | |
|---|---|
| **Inputs** | `neuro/meeg/mne/raw` |
| **Outputs** | `neuro/meg/fif-override` · `generic/image/png` · `report/html` |
| **Container** | `brainlifemeeg/mne:1.12.1` |
| **Resources** | 14 CPUs · 32 GB memory · 2 h walltime |
| **Run it** | [doi.org/10.25663/brainlife.app.666](https://doi.org/10.25663/brainlife.app.666) |

#### Inputs

| Input | Datatype | Required | Description |
|---|---|---|---|
| `mne` | `neuro/meeg/mne/raw` | yes | Continuous MEG/EEG data in MNE raw .fif format containing a stimulus (trigger) channel. |

#### Outputs

| Output | Datatype | Description |
|---|---|---|
| `out_dir` | `neuro/meg/fif-override` (tag `events`) | BIDS-style events file (`events.tsv`) with the detected (and merged) events. |
| `out_figs` | `generic/image/png` | Events plot (`events_plot.png`). |
| `out_report` | `report/html` | MNE HTML report visualizing the events (`report.html`). |

<details>
<summary><b>Parameters</b> (13)</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| `stim_channel` | string | `""` | Name of the stimulus channel(s) to read triggers from. Blank lets MNE auto-detect the channel. |
| `output` | enum | `required` | Report event `onset`, `offset` or `step` (both). |
| `consecutive` | string | `""` | `increasing` counts adjacent events only when the code increases. Any other non-empty string is treated as true by MNE; blank is treated as false. |
| `min_duration` | number | `required` | Minimum duration (s) of a change on the stim channel to count as an event. |
| `shortest_event` | number | `required` | Minimum number of samples an event must last; shorter events raise an error. |
| `mask` | number | `""` | Integer bitmask applied to the trigger values. Blank disables masking. |
| `mask_type` | enum | `required` | Operation between `mask` and the trigger values: `and` or `not_and`. |
| `uint_cast` | boolean | `""` | If true, cast the stim channel to `uint16` before detection (Neuromag STI101/STI014 workaround). Blank is treated as false. |
| `initial_event` | boolean | `""` | If true, create an event at the first sample when the stim channel is non-zero there. Blank is treated as false. |
| `include` | number or list | `""` | Event ID (number) or list of IDs to keep. Blank keeps all events; takes precedence over `exclude`. |
| `exclude` | number or list | `""` | Event ID (number) or list of IDs to drop. Blank drops nothing; ignored when `include` is set. |
| `event_id_combine` | string | `""` | Merge rules, one per line: source IDs separated by commas, then `:` and the new ID. Blank merges nothing. |
| `event_id_condition` | string | `""` | Condition names for event IDs, written as the body of a Python dict. Keeps only the listed IDs present in the data. Blank keeps all events. |

</details>

<!-- brainlife-app:end -->

## Running the App

### On brainlife.io

Open the App at [doi.org/10.25663/brainlife.app.666](https://doi.org/10.25663/brainlife.app.666), choose a `neuro/meeg/mne/raw` dataset from your project as the `mne` input, set `stim_channel` and the other detection parameters (optionally `event_id_combine` and/or `event_id_condition` to merge or label event IDs) and press **Execute**. The events are saved to your project as `neuro/meg/fif-override` (tag `events`, `out_dir/events.tsv`); the events plot is written to `out_figs/events_plot.png` and the HTML report to `out_report/report.html`.

### Locally

You need [Singularity/Apptainer](https://apptainer.org/) (the App runs in `brainlifemeeg/mne:1.12.1`).

1. Clone this repository:

   ```bash
   git clone --recurse-submodules --branch v1.0 https://github.com/BrainlifeMEEG/events.git
   cd events
   ```

2. Create `config.json` with the path to your input and the parameters (a blank `""` means "not set"):

   ```json
   {
       "mne": "/path/to/sub-01_task-example_raw.fif",
       "stim_channel": "STI101",
       "output": "onset",
       "consecutive": "increasing",
       "min_duration": 0.005,
       "shortest_event": 2,
       "mask": "",
       "mask_type": "and",
       "uint_cast": false,
       "initial_event": false,
       "include": "",
       "exclude": "",
       "event_id_combine": "",
       "event_id_condition": ""
   }
   ```

3. Run `./main`.

## Configuration Parameters

The input file is read from the `mne` config key (see Inputs above); the remaining keys are listed below. Every key is read directly from `config.json`, so a missing key raises a `KeyError` (on brainlife.io all keys are always present); other keys in `config.json` (e.g. `verbose`) are ignored. `load_config()` converts blank strings (`""`) to `null`. In the Default column `""` means a blank value is accepted and has the effect described; `required` means a blank value is not valid.

| key | type | default | description |
|---|---|---|---|
| `stim_channel` | string | `""` | Name of the stimulus channel(s) to read triggers from, passed to `mne.find_events(stim_channel=...)`. Blank (`null`) lets MNE auto-detect the channel (`MNE_STIM_CHANNEL*` config variables, then `STI 014`, then the first `stim`-type channel). |
| `output` | enum | `required` | Whether to report event `onset`, `offset` or `step` (both), passed to `mne.find_events(output=...)`. |
| `consecutive` | string | `""` | Passed unchanged to `mne.find_events(consecutive=...)`. `increasing` counts adjacent events (value changing without returning to zero) only when the second code is greater than the first. Any other non-empty string, including `false`, is treated as true by MNE (every change of value is an event); blank (`null`) is treated as false (only changes from/to zero). |
| `min_duration` | number | `required` | Minimum duration (seconds) of a change on the stim channel to count as an event, passed to `mne.find_events(min_duration=...)`. |
| `shortest_event` | number | `required` | Minimum number of samples an event must last, passed to `mne.find_events(shortest_event=...)`; MNE raises an error if shorter events are found. |
| `mask` | number | `""` | Integer bitmask applied to the trigger values before detecting events, passed to `mne.find_events(mask=...)`. Blank disables masking. |
| `mask_type` | enum | `required` | Operation between `mask` and the trigger values: `and` or `not_and`, passed to `mne.find_events(mask_type=...)`. |
| `uint_cast` | boolean | `""` | If true, cast the stim channel to `uint16` before detecting events (works around a Neuromag STI101/STI014 sign issue), passed to `mne.find_events(uint_cast=...)`. Blank is treated as false. |
| `initial_event` | boolean | `""` | If true, create an event at the first sample when the stim channel is non-zero there, passed to `mne.find_events(initial_event=...)`. Blank is treated as false. |
| `include` | number or list | `""` | Event ID (number) or list of IDs to keep, passed to `mne.pick_events(include=...)`; a quoted string is rejected by MNE. Blank keeps all events; takes precedence over `exclude`. |
| `exclude` | number or list | `""` | Event ID (number) or list of IDs to drop, passed to `mne.pick_events(exclude=...)`; a quoted string is rejected by MNE. Blank drops nothing; ignored when `include` is set. |
| `event_id_combine` | string | `""` | Rules for merging event IDs with `mne.merge_events()`, one rule per line: source IDs separated by commas, then `:` and the new ID, e.g. `1,2,3:100` merges events `1`, `2` and `3` into ID `100`. Rules are applied in the order given. Blank merges nothing. |
| `event_id_condition` | string | `""` | Mapping from condition names to event IDs, written as the body of a Python dict, e.g. `'standard': 1, 'deviant': 2`. Applied after `event_id_combine`; events are restricted to the listed IDs that are present in the data, and the names label the events in the report and plot. Blank keeps all events. |

## Technical Details

Events are detected using [`mne.find_events`](https://mne.tools/stable/generated/mne.find_events.html), then filtered with [`mne.pick_events`](https://mne.tools/stable/generated/mne.pick_events.html) (`include`/`exclude`). Event IDs can be merged using [`mne.merge_events`](https://mne.tools/stable/generated/mne.merge_events.html) (`event_id_combine`), after which `event_id_condition` restricts and labels the events. The resulting events are written to `out_dir/events.tsv` (BIDS events table, via `mne_bids`), added to an MNE report (`out_report/report.html`) and plotted with `mne.viz.plot_events` (`out_figs/events_plot.png`, embedded in `product.json`).

## Citing

If you use this App, please cite it, the software it builds on and brainlife.io:

- Extract Events from MEG/EEG Raw Data. brainlife.io App. [doi:10.25663/brainlife.app.666](https://doi.org/10.25663/brainlife.app.666)
- Gramfort A, et al. MEG and EEG data analysis with MNE-Python. Front Neurosci 7(267):1-13 (2013). [doi:10.3389/fnins.2013.00267](https://doi.org/10.3389/fnins.2013.00267)
- Hayashi S, Caron BA, Heinsfeld AS, et al. brainlife.io: a decentralized and open-source cloud platform to support neuroscience research. *Nature Methods* 21:809–813 (2024). [doi:10.1038/s41592-024-02237-2](https://doi.org/10.1038/s41592-024-02237-2)
- Avesani P, McPherson B, Hayashi S, et al. The open diffusion data derivatives, brain data upcycling via integrated publishing of derivatives and reproducible open cloud services. *Scientific Data* 6:69 (2019). [doi:10.1038/s41597-019-0073-y](https://doi.org/10.1038/s41597-019-0073-y)

## Authors

- Saeed Zahran (https://github.com/zahransa)
- Maximilien Chaumon (https://github.com/dnacombo)

## Funding

[![Wellcome-226486/Z/22/Z](https://img.shields.io/badge/Wellcome-226486%2FZ%2F22%2FZ-purple.svg)](https://wellcome.org/)
[![NIH-NINDS-U24NS140384](https://img.shields.io/badge/NIH_NINDS-U24NS140384-green.svg)](https://reporter.nih.gov/project-details/11261037)
[![NIH-NINDS-UM1NS132207](https://img.shields.io/badge/NIH_NINDS-UM1NS132207-green.svg)](https://reporter.nih.gov/project-details/11411328)
[![NIH-NIBIB-R01EB029272](https://img.shields.io/badge/NIH_NIBIB-R01EB029272-green.svg)](https://reporter.nih.gov/project-details/10262925)
[![NIH-NIBIB-R01EB030896](https://img.shields.io/badge/NIH_NIBIB-R01EB030896-green.svg)](https://reporter.nih.gov/project-details/10428625)
[![NIH-NIMH-R01MH126699](https://img.shields.io/badge/NIH_NIMH-R01MH126699-green.svg)](https://reporter.nih.gov/project-details/10460628)
[![NIH-NIDCD-R01DC020088](https://img.shields.io/badge/NIH_NIDCD-R01DC020088-green.svg)](https://reporter.nih.gov/project-details/11140284)
[![NSF-BCS-1734853](https://img.shields.io/badge/NSF_BCS-1734853-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1734853)
[![NSF-BCS-2203524](https://img.shields.io/badge/NSF_BCS-2203524-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2203524)
[![NSF-IIS-1636893](https://img.shields.io/badge/NSF_IIS-1636893-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1636893)
[![NSF-OAC-2148729](https://img.shields.io/badge/NSF_OAC-2148729-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148729)
[![NSF-IIS-1912270](https://img.shields.io/badge/NSF_IIS-1912270-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1912270)
[![NSF-IIS-2148700](https://img.shields.io/badge/NSF_IIS-2148700-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148700)
[![NSF-OAC-1916518](https://img.shields.io/badge/NSF_OAC-1916518-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1916518)
[![ANR-20-NEUC-0004](https://img.shields.io/badge/ANR-20--NEUC--0004-orange.svg)](https://anr.fr/Project-ANR-20-NEUC-0004/)

<sub>brainlife.io, which runs this App, is publicly funded by Wellcome, the U.S. National Institutes of Health and the U.S. National Science Foundation; acknowledging that support helps keep it running. These Apps were also supported by the French Agence Nationale de la Recherche (ANR-20-NEUC-0004).</sub>

## License

Copyright (c) 2026 MEEG Brainlife team. Licensed under AGPL-3.0, see [license.txt](license.txt).
