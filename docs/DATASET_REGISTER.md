# Dataset Register — Audio Intelligence v0.1

**Project:** Animal Connection AI  
**Scope:** Dog and cat sound-event classification  
**Status:** Research / evaluation only — no dataset has been approved for model training yet.

## 1. Data policy

Before any audio is downloaded into a training workspace or used for training:

1. Confirm the dataset's current license and the license of each individual recording where applicable.
2. Record the source URL, creator/uploader, attribution text, license identifier, and any restrictions.
3. Check that labels actually support the intended task. An animal-presence label is not the same as a bark/meow or vocalization-type label.
4. Keep source recordings and derived files traceable to their original IDs.
5. Do not commit audio archives, model weights, credentials, or large datasets to this Git repository.
6. Do not use non-commercial-only material for a commercial product without separate permission.
7. Split evaluation data by original recording/source where possible to reduce leakage between train and test sets.

## 2. Candidate datasets

### ESC-50

- **Official project:** https://github.com/karoldvl/ESC-50
- **Primary dataset record:** https://dx.doi.org/10.7910/DVN/YDEPUT
- **What it contains:** 2,000 environmental audio recordings, 5 seconds each, across 50 classes; 40 recordings per class.
- **Relevant labels:** `dog` and `cat`.
- **Useful metadata:** filename, fold, target, category, source file, and take.
- **License:** The dataset as a whole is CC BY-NC 3.0. The ESC-10 subset is stated to be CC BY 3.0. Individual clip attribution/license information is also supplied; check it rather than assuming every clip has identical terms.
- **Assessment:** Good small benchmark/smoke-test candidate for distinguishing broad dog/cat sound classes. It is not sufficient by itself for robust real-world dog/cat vocalization understanding, and the non-commercial restriction means it is not approved for commercial training.
- **Decision:** Conditional research-only candidate; inspect exact files and licensing before use.

### FSD50K

- **Dataset information:** https://fsannotator.upf.edu/fsd/release/FSD50K/  
- **Official download record:** https://doi.org/10.5281/zenodo.4060432  
- **Baseline code:** https://github.com/edufonseca/FSD50K_baseline
- **License notes reference:** https://huggingface.co/datasets/Fhrozen/FSD50k
- **What it contains:** A large collection of Freesound audio clips with sound-event labels.
- **License:** Individual clips have different Creative Commons terms, including CC0, CC-BY, CC-BY-NC, and CC Sampling+. Per-clip license metadata is provided. The dataset documentation specifically directs users interested in commercial use to contact the dataset authors. Treat commercial use as **not cleared** until written permission and all per-clip conditions are verified.
- **Assessment:** Potentially useful for expanding sound diversity, but only after verifying exact dog/cat label coverage, clip-level metadata, and each clip's permitted use.
- **Decision:** Unapproved pending taxonomy and per-recording license audit, plus written clarification/permission for the intended commercial use.

## 3. Initial label design (proposal)

Keep the first model task conservative and observable:

- `dog_sound` — dog vocalization/audio event
- `cat_sound` — cat vocalization/audio event
- `other_sound` — other sound or animal
- `uncertain` — insufficient evidence / low confidence

Do not infer emotions, intent, health, or what an animal is "saying" from these labels. Those would require separate datasets, validation, and carefully bounded claims.

A later version may distinguish observable event types such as dog bark, whine, growl, and cat meow, purr, hiss, but only if the training data has reliable labels and enough independent examples.

## 4. Required dataset audit table

For every candidate recording, preserve at least:

| Field | Meaning |
|---|---|
| dataset_id | Stable dataset identifier |
| source_recording_id | Original clip identifier |
| local_filename | Filename in controlled cloud storage |
| species_label | Dog, cat, other, or unknown |
| event_label | Bark, meow, purr, etc., only when supported |
| source_url | Original recording/source page |
| creator | Original uploader/creator |
| license | Exact license identifier |
| attribution | Required credit text |
| commercial_use_allowed | Yes / No / Unclear |
| modification_allowed | Yes / No / Unclear |
| audit_status | Pending / Approved / Rejected |
| notes | Ambiguities and reviewer notes |

## 5. Cloud workflow

1. Inspect dataset documentation and metadata before downloading audio.
2. Create a license and label audit manifest.
3. Download only approved files into a cloud dataset workspace (not Git).
4. Run integrity checks: file readability, duration, sample rate, channels, duplicates, and corrupt files.
5. Inspect class counts and source diversity.
6. Create source-aware train/validation/test splits.
7. Train a small baseline only after the audit is complete.
8. Record dataset versions, code commit, configuration, metrics, and model artifact location.

## 6. Current decision

**No training is authorized by this register yet.** ESC-50 is a limited benchmark candidate; FSD50K is a broader candidate requiring clip-level review. The next implementation task is to prepare a cloud notebook that audits metadata and licenses before any training step.
