## Hi, I'm Samuele

Applied Physics master's student at the University of Catania, studying at the intersection of **medical physics**, **Monte Carlo simulation** and **deep learning**.

- 🔬 Interested in radiopharmaceutical dosimetry, radiotherapy and medical imaging
- 🧠 Building deep learning models for 3D medical images (PET, CT, SPECT)
- ⚛️ Simulating radiation transport with Geant4, GATE and EGSnrc
- 📫 Reach me through [![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)](https://github.com/samkiwi18) or [![Email](https://img.shields.io/badge/Email-D14836?style=flat&logo=gmail&logoColor=white)](mailto:samuele.caggia@studium.unict.it)

### 🛠️ Skills

**Languages**
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat&logo=cplusplus&logoColor=white)
![LaTeX](https://img.shields.io/badge/LaTeX-008080?style=flat&logo=latex&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat&logo=gnubash&logoColor=white)

**Deep learning**
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)
![MONAI](https://img.shields.io/badge/MONAI-1f6feb?style=flat)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat&logo=pandas&logoColor=white)

**Physics and simulation**
![Geant4](https://img.shields.io/badge/Geant4-2b6cb0?style=flat)
![GATE](https://img.shields.io/badge/GATE_10-2b6cb0?style=flat)
![EGSnrc](https://img.shields.io/badge/EGSnrc%20%2F%20DOSXYZnrc-2b6cb0?style=flat)
![ROOT](https://img.shields.io/badge/ROOT-2b6cb0?style=flat)
![matRad](https://img.shields.io/badge/matRad-2b6cb0?style=flat)

**Tools**
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat&logo=jupyter&logoColor=white)
![Google Colab](https://img.shields.io/badge/Colab-F9AB00?style=flat&logo=googlecolab&logoColor=white)

### 🧪 What I work on

- **Monte Carlo dosimetry**: voxel phantoms from CT, dose kernels and S-values, validation against published data
- **Pharmacokinetic modelling**: PBPK models, time-activity curves, time-integrated activity
- **Medical image deep learning**: 3D segmentation and regression with SwinUNETR, uncertainty estimation, deformable image registration
- **Dose calculation engines**: Collapsed Cone Convolution for photons, on CPU (C++) and GPU (Array API)
- **Language models**: training transformers from scratch, from data pipeline to evaluation and release
- **Statistics for validation**: frozen test splits, paired bootstrap, Bayesian updating

### 🤝 Open-source contributions

- **[matRad](https://github.com/e0404/matRad)**: Collapsed Cone Convolution photon dose engine with a C++/MEX core and
  EGSnrc-generated kernels, plus bug reports found along the way —
  [e0404/matRad#942](https://github.com/e0404/matRad/pull/942)
- **[pyRadPlan](https://github.com/e0404/pyRadPlan)**: GPU-ready Collapsed Cone Convolution engine written against the
  Array API (NumPy, CuPy, PyTorch) —
  [pull request](https://github.com/e0404/pyRadPlan/pulls?q=is%3Apr+author%3Asamkiwi18)

### 📌 Featured projects

**[lu177-psma-predictive-dosimetry](https://github.com/samkiwi18/lu177-psma-predictive-dosimetry)**
Predictive dosimetry for [¹⁷⁷Lu]Lu-PSMA therapy: a virtual cohort built from public PSMA PET/CT, a PBPK model,
GATE Monte Carlo dose and a SwinUNETR network, personalised with a single post-therapy SPECT.
`Python` `PyTorch` `MONAI` `GATE` `Geant4`

**[adaptive-radiotherapy-dir](https://github.com/samkiwi18/adaptive-radiotherapy-dir)**
Deformable CT/CBCT registration for adaptive radiotherapy: a diffeomorphic SwinUNETR network refined per patient by
test-time optimization, with dose recalculation in matRad and gamma/DVH validation on a public 4D-Lung case.
`Python` `PyTorch` `MONAI` `matRad` `DICOM-RT`

**[A_really_tiny_LLM](https://github.com/samkiwi18/A_really_tiny_LLM)**
Language models trained from scratch on Colab: 30M parameters on TinyStories and 124M (GPT-2 small size) on 10B tokens
of FineWeb-Edu, beating GPT-2 124M on HellaSwag (acc_norm 0.316 vs 0.296), then fine-tuned for chat on smol-smoltalk.
Tested, CI-checked and released with verified weights.
`Python` `PyTorch` `Transformers` `Colab`
