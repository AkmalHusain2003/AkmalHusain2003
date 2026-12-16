<!-- Profile banner: one visual element, followed by concise professional positioning. -->
<p align="center">
  <img
    src="https://capsule-render.vercel.app/api?type=waving&color=0:102A43,100:2563EB&height=190&section=header&text=Muhammad%20Akmal%20Husain&fontSize=34&fontColor=FFFFFF&animation=fadeIn&fontAlignY=35&desc=Data%20%7C%20AI%20%7C%20Machine%20Learning%20%7C%20Analytics%20%7C%20Scientific%20Computing&descAlignY=57&descSize=14"
    alt="Muhammad Akmal Husain — Data and AI, Machine Learning, Analytics, and Scientific Computing"
    width="100%"
  />
</p>

<p align="center">
  <a href="https://akmalhusain2003.github.io">
    <img src="https://img.shields.io/badge/Portfolio-Visit-2563EB?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio" />
  </a>
  <a href="https://www.linkedin.com/in/muhammad-akmal-husain-8298b7209/">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="https://orcid.org/0009-0000-4703-6252">
    <img src="https://img.shields.io/badge/ORCID-0009--0000--4703--6252-A6CE39?style=for-the-badge&logo=orcid&logoColor=white" alt="ORCID" />
  </a>
  <a href="mailto:akmalhusain2003@gmail.com">
    <img src="https://img.shields.io/badge/Email-Contact-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
</p>

<p align="center">
  Data Science · Data Analytics · AI/ML Engineering · Python-focused Data Engineering · Applied Research
</p>

## About Me

I am a computational scientist with an **M.Sc. in Computational Science (GPA: 3.98/4.00)** and a **B.Sc. in Astronomy** from Institut Teknologi Bandung. I work across data analysis, statistical modelling, machine learning, and scientific software development.

My experience includes analysing noisy and high-dimensional datasets, developing supervised and unsupervised learning methods, evaluating models with controlled experiments, and building reusable Python tools. I have applied these skills to scientific data, medical images, and audio signals. I am interested in bringing rigorous analytical thinking and practical engineering to data- and AI-driven problems across industries.

## Roles I Am Exploring

| Area | Relevant capabilities and experience |
|---|---|
| **Data Analyst** | Data preparation, exploratory and statistical analysis, signal processing, visualisation, uncertainty analysis, and communicating quantitative findings. |
| **Data Scientist** | Supervised and unsupervised learning, probabilistic modelling, feature analysis, model evaluation, and experimentation. |
| **Machine Learning Engineer** | Reusable Python ML components, model implementation, benchmarking, numerical optimisation, and performance-aware computation. |
| **AI Engineer** | Deep-learning workflows for image and audio data, model evaluation, and integration of ML components into practical workflows. |
| **Data Engineer / Analytics Engineer** | Python-based data processing, modular pipelines, memory-aware computation, and chunked HDF5 data storage. I am continuing to build experience with production data platforms and database systems. |

## Selected Projects

### [ENTRAP — Topology-assisted clustering](https://github.com/AkmalHusain2003/ENTRAP_Cython)

A machine-learning framework combining density-based clustering with Mahalanobis candidate ranking, persistent-entropy analysis, and adaptive neighbourhood sizing. Developed to investigate ambiguous observations that density-based clustering labels as noise.

- **Synthetic evaluation:** 99 fields containing approximately 0.1–4 million sources; approximately **1.00 precision**, **0.74 median recall**, and **0.85 median F1** against known labels.
- **Real-data evaluation:** recovered **13–94% more candidate members** than baseline HDBSCAN across 10 Gaia DR3 datasets.
- **Engineering trade-off:** measured single-run runtime was **14–30×** that of baseline HDBSCAN, making optimisation an explicit area of further work.

`Python` `HDBSCAN` `Ripser` `Numba` `Cython` `C/NumPy`

### [GUMM — Gaussian–Uniform Mixture Model](https://github.com/AkmalHusain2003/GUMM)

A probabilistic classification model fitted with Expectation-Maximization (EM), designed to distinguish Gaussian-structured populations from a uniform background. It estimates posterior membership probabilities and supports automatic threshold selection.

- **Synthetic evaluation:** across three scenarios and 20 random seeds per scenario, median recall ranged from **0.84–0.93**, precision from **0.71–0.83**, and adjusted Rand index from **0.48–0.74**.
- **Real-data application:** evaluated on a 23,651-source dataset and compared with an independent colour–magnitude-diagram diagnostic.
- Includes OpenMP parallelisation and a scikit-learn-style interface.

`Python` `Cython` `Expectation-Maximization` `OpenMP` `NumPy`

### [EASLT — Enhanced Automatic Shifted Log Transformer](https://github.com/AkmalHusain2003/enhanced-automatic-shifted-log) · [PyPI](https://pypi.org/project/EASLT/)

A scikit-learn-compatible preprocessing package that selects shifted-log parameters for skewed numerical data, including zero and negative values, with adaptive winsorisation and inverse transformation.

`Data Preprocessing` `Python` `SciPy` `Numba` `Monte Carlo`

### [ASPIRE — Kepler-221 simulation and transit pipeline](https://github.com/AkmalHusain2003/ASPIRE)

Co-developed in a three-person research team at the Anton Pannekoek Institute for Astronomy, University of Amsterdam. The pipeline processes AMUSE/Huayno N-body integrations into synthetic transit light curves and transit-timing-variation analyses.

- Implemented transit-aware adaptive time stepping.
- Streamed outputs to chunked, gzip-compressed HDF5 files to avoid accumulating full time series in memory.

`Python` `AMUSE` `Huayno` `Astropy` `HDF5` `Data Pipelines`

### [Brain MRI Classification with Deep Learning + TDA](https://github.com/AkmalHusain2003/brain-tumor-tda-gradcam)

An experimental supervised image-classification workflow combining VGG19 features, Grad-CAM++, and persistent-homology descriptors.

- Reported **94.4% accuracy** and **0.991 AUC** on a held-out test set of 36 images. The small test set limits conclusions about generalisation.

`PyTorch` `VGG19` `Grad-CAM++` `Persistent Homology`

### [Speech Denoising with Deep Learning](https://github.com/AkmalHusain2003/Simple-Denoising-Using-Deep-Learning)

A supervised speech-enhancement workflow evaluated with perceptual quality and intelligibility metrics.

- In a single held-out utterance demonstration at 0 dB input SNR, PESQ improved from **1.34 to 2.45** and STOI from **0.884 to 0.922**. This is a demonstration, not a broad benchmark.

`Deep Learning` `Audio Processing` `PESQ` `STOI`

## Experience Highlights

- **Graduate Researcher / Machine Learning Engineer — Institut Teknologi Bandung:** developed and evaluated ENTRAP and GUMM for noisy, high-dimensional astronomical datasets.
- **Data Analyst – Signal Processing & Statistical Modelling — Institut Teknologi Bandung:** reconstructed spatial signals, developed sigma-clipping workflows, applied nonlinear least-squares fitting, and propagated parameter uncertainties.
- **Research Intern — ASPIRE Programme, University of Amsterdam:** co-developed a simulation-to-light-curve pipeline and implemented memory-aware output handling.
- **Laboratory Assistant — Machine Learning & Data Mining, ITB:** supported graduate students with data preprocessing, neural networks, CNNs, SVM, KNN, and K-Means.

## Technical Skills

<p align="center">
  <img src="https://skillicons.dev/icons?i=anaconda,python,c,linux,git,github,tensorflow,pytorch,sklearn,latex" alt="Anaconda, Python, C, Linux, Git, GitHub, TensorFlow, PyTorch, Scikit-Learn, and LaTeX" />
</p>

| Category | Tools and methods |
|---|---|
| **Programming** | Python, Cython, C, SQL (basic), LaTeX |
| **Data analysis** | NumPy, Pandas, SciPy, Matplotlib, Seaborn, statistical analysis, signal processing |
| **Machine learning** | scikit-learn, PyTorch, supervised learning, unsupervised learning, CNN, U-Net, BiLSTM |
| **Statistical modelling** | Gaussian mixtures, Expectation-Maximization, Monte Carlo, uncertainty analysis, anomaly detection |
| **Performance & data processing** | Numba, OpenMP, joblib, h5py/HDF5, Linux, Git |
| **Specialised methods** | HDBSCAN, persistent homology, Ripser, Grad-CAM++ |

## Publications

1. **Husain, M. A.**, Andika, I. T., & Arifyanto, M. I. (2026). [A quasar–companion system without AGN outflow at *z* ∼ 6: the case of PSO J083 + 11](https://doi.org/10.1093/mnras/stag811). *Monthly Notices of the Royal Astronomical Society*, 549(1), stag811. **First author.**
2. **Husain, M. A.**, Ferdinand, Arifyanto, M. I., & Hakim, M. I. (2026). [Analysis of a Septuple Open Cluster System and Its Extended Family in Gaia DR3](https://doi.org/10.1017/S1743921325105243). *Proceedings of the International Astronomical Union*, 21(S398), 58–62. **First author.**

## Currently Exploring

- Applying machine learning and statistical methods to business and operational datasets.
- Building stronger data-engineering capabilities for reliable, maintainable data workflows.
- Large Language Models, tool-using AI systems, and Agentic AI.

<p align="center">
  <a href="https://github.com/AkmalHusain2003?tab=repositories">Explore my repositories</a>
  &nbsp;·&nbsp;
  <a href="https://akmalhusain2003.github.io">View my portfolio</a>
  &nbsp;·&nbsp;
  <a href="mailto:akmalhusain2003@gmail.com">Get in touch</a>
</p>

<p align="center">
  <sub>Data analysis · Statistical learning · Machine learning · Python-based scientific software</sub>
</p>
