# Preprocessing fMRI Data

Before analyzing fMRI data, you must preprocess it to remove artifacts and, generally, to warp individual subjects' data into a standard space to compare across subjects.

Typical steps:
- Slice timing correction
- Motion correction
- Nuisance signal extraction
  - CSF/WM signal (e.g., aCompCor)
  - DVARS
- Coregistration (linearly register functional data to a higher resolution structural image)
- Segmentation
- Normalization (linearly or nonlinearly warp subject-space data to some standard space)
- Spatial smoothing
- Highpass/Bandpass filtering
- Modeling
  - Task timing information
  - Motion regressors
    - Framewise displacement
    - Derivatives of motion parameters
  - Additional nuisance regressors
    - Censored volumes based on motion or signal change
    - Physio
    - CSF/WM signal
- Contrast generation
  - Linearly combine beta (and sometimes error) maps for conditions of interest and compare statistically
- Group-level analysis