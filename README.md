# Montreal Forced Aligner (MFA) - Assignment 

This repository contains the implementation of forced alignment using Montreal Forced Aligner (MFA) to automatically align speech audio with text transcriptions at word and phoneme levels.

## Installation (Windows + Conda)

### 1. Create and Activate Environment
```bash
conda create -n aligner -c conda-forge montreal-forced-aligner
conda activate aligner
```

### 2. Download Models
```bash
mfa model download acoustic english_us_arpa
mfa model download dictionary english_us_arpa
mfa model download g2p english_us_arpa
```

### 3. Verify Installation
```bash
mfa version
```

## Dataset Structure

```
project/
├── wav/              # Audio files (.wav)
├── transcripts/      # Text files (.txt, same name as audio)
└── output/           # Generated TextGrid files
```

**Note**: Each `.wav` file must have a matching `.txt` file with the same name.

## Usage

### Step 1: Validate Dataset
```bash
conda activate aligner
mfa validate wav/ transcripts/ english_us_arpa
```

### Step 2: Run Alignment
```bash
mfa align wav/ transcripts/ english_us_arpa english_us_arpa output/
```

### Step 3: View Results
- Open Praat
- Load both `.wav` and `.TextGrid` files
- Select both → **View & Edit**

## Out-of-Vocabulary (OOV) Handling

### If OOV Words Found:

1. **Create OOV word list** (`oov_words.txt`)
   ```
   word1
   word2
   ```

2. **Generate pronunciations**
   ```bash
   mfa g2p english_us_arpa oov_words.txt oov_dict.dict
   ```

3. **Re-run alignment**
   ```bash
   mfa align wav/ transcripts/ english_us_arpa oov_dict.dict output/
   ```

## Output

Each audio file generates a **TextGrid** file with two tiers:
- **Words**: Word-level timestamps
- **Phones**: Phoneme-level timestamps

### Example Output:
```
Words:  0.00-0.45 HELLO  |  0.45-0.90 WORLD
Phones: 0.00-0.10 HH | 0.10-0.25 AH | 0.25-0.40 L | 0.40-0.45 OW ...
```

## Repository Contents

```
├── wav/                  # Audio files
├── transcripts/          # Transcription files
├── output/              # TextGrid files
├── screenshots/         # Praat visualizations
├── Report.docx          # Assignment report
└── README.md
```

## Key Commands Reference

| Task | Command |
|------|---------|
| Activate environment | `conda activate aligner` |
| Validate data | `mfa validate wav/ transcripts/ english_us_arpa` |
| Run alignment | `mfa align wav/ transcripts/ english_us_arpa english_us_arpa output/` |
| Handle OOV | `mfa g2p english_us_arpa oov_words.txt oov_dict.dict` |
| Clean temp files | `mfa clean` |

## Troubleshooting

**Environment not found?**
```bash
conda init
# Restart terminal, then activate again
```

**MFA command not recognized?**
```bash
conda activate aligner
mfa version
```

## References
- [MFA Documentation](https://montreal-forced-aligner.readthedocs.io/)
- [Praat Download](https://www.fon.hum.uva.nl/praat/)
