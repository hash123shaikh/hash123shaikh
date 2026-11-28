<div align="center">

<a href="https://hash123shaikh.github.io/"><img src="assets/banner.svg" alt="Hasan Shaikh. I build AI that can tell, before treatment, how a head and neck cancer will behave." width="100%"></a>

[![Portfolio](https://img.shields.io/badge/Portfolio-hash123shaikh.github.io-F0787F?style=for-the-badge&logo=google-chrome&logoColor=white)](https://hash123shaikh.github.io/)
[![Google Scholar](https://img.shields.io/badge/Google_Scholar-4285F4?style=for-the-badge&logo=google-scholar&logoColor=white)](https://scholar.google.com/citations?user=9jjwZ8cAAAAJ)
[![ORCID](https://img.shields.io/badge/ORCID-A6CE39?style=for-the-badge&logo=orcid&logoColor=white)](https://orcid.org/0009-0009-3806-613X)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/hasann-shaikh)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:hasanshaikh3198@gmail.com)
[![CV](https://img.shields.io/badge/CV-PDF-14315A?style=for-the-badge&logo=adobeacrobatreader&logoColor=white)](https://hash123shaikh.github.io/files/CV_Hasan_Shaikh.pdf)

</div>

<img src="assets/h-about.svg" alt="Who is this?" width="100%">

I teach machines to read cancer scans, and then I check whether they are telling the truth.

I am a data scientist in the **Quantitative Imaging Research and AI Lab ([QIRAIL](https://qirail.cmcvellore.edu.in/))**, Department of Radiation Oncology, **Christian Medical College, Vellore**, one of India's leading cancer centres. My work asks one question over and over: **before we treat, can we tell who is likely to relapse?**

I built a radiomics signature that predicts head and neck cancer recurrence (AUC 0.82), graph neural networks that predict outcome from the primary and nodal tumour, a segmentation model that outlines tumours from CT alone, and the data pipelines behind a 1,400+ patient imaging study. Then I reproduced a published AI model: its released weights matched the paper, but retrained models drifted and its accuracy dropped on our patients. Building models and testing them: both are the job.

<a href="mailto:hasanshaikh3198@gmail.com"><img src="assets/phd.svg" alt="I am looking for a PhD position in medical imaging and AI for oncology" width="100%"></a>

<img src="assets/h-how.svg" alt="How my work runs" width="100%">

<img src="assets/pipeline.svg" alt="Five steps: scan, outline, measure, select, predict" width="100%">

A planning CT goes in. A 3D nnU-Net outlines the tumour. PyRadiomics turns the outline into about a hundred numbers on shape, brightness and texture. Feature selection, including metaheuristic search, keeps the few that are stable and useful. A model then estimates recurrence risk *before treatment*.

<img src="assets/h-focus.svg" alt="What I work on" width="100%">

- **Generalisable medical imaging AI** across scanners, institutions and populations
- **Foundation models and multimodal learning** for medical imaging
- **Explainable and trustworthy clinical AI**
- **Reproducibility and external validation**: CLAIM and TRIPOD+AI assessments
- **Agentic AI** for reproducible imaging research
- **Radiomics and graph neural networks** for outcome prediction in head and neck cancer
- **CT-based tumour segmentation** with 3D CNNs and nnU-Net
- **DICOM/PACS engineering** and clinical data pipelines (Orthanc, XNAT, AWS S3)

<img src="assets/h-pubs.svg" alt="Publications" width="100%">

| # | Work | Status |
|---|---|---|
| 1 | Graph neural networks on primary and nodal tumour radiomics for outcome prediction in head and neck cancer: a multicentre external validation study. *Arabian Journal for Science and Engineering* | Submitted ([code](https://github.com/hash123shaikh/Radiomics_Graph_Attention_Network_HNC)) |
| 2 | Independent reproduction and external validation of image-based deep learning prognostic models for head and neck cancer. *Scientific Reports* | Under submission ([code](https://github.com/hash123shaikh/reproducibility-hnc-cnn)) |
| 3 | Anatomy-guided skip-connection recalibration for CT-based head and neck tumor auto-segmentation. *International Journal of Biomedical Imaging* | Under submission |
| 4 | Metaheuristic-driven machine learning pipelines for radiomics-based prediction of locoregional recurrence in head and neck cancer. *AIHC, Springer LNEE, 2025* | Accepted ([PDF](https://hash123shaikh.github.io/files/HNC_AIHC2025_NIT_Calicut%20-%20Metaheuristic_Radiomics.pdf)) |
| 5 | Development & validation of a prospective radiomics-clinical signature for locoregional recurrence in locally advanced head and neck cancer. *Radiotherapy and Oncology* 218 (Suppl.), ESTRO 2026, Stockholm | **Digital poster highlight** ([DOI](https://doi.org/10.1016/S0167-8140(26)01979-1)) |
| 6 | Automated segmentation of head and neck cancer from CT images using 3D convolutional neural networks. *medRxiv, 2026* | [Preprint](https://doi.org/10.64898/2026.03.12.26347996) |
| 7 | Cancer survival prediction using artificial intelligence: current status and future prospects. *Data Science in the Medical Field, Elsevier, 2025* | [Book chapter](https://doi.org/10.1016/B978-0-443-24028-7.00016-7) |

Full list on [Google Scholar](https://scholar.google.com/citations?user=9jjwZ8cAAAAJ) and [ORCID](https://orcid.org/0009-0009-3806-613X).

<img src="assets/h-talks.svg" alt="Talks and posters" width="100%">

1. **Poster**, 14th Research Day, CMC Vellore, October 2024: *Can CT radiomics predict recurrence in head and neck cancer? Early results from a prospective imaging trial.*
2. **Oral, third prize**, 2nd National Symposium on Health Data and AI, CMC Vellore, March 2025: *Automated segmentation of head and neck cancer from CT images using 3D nnU-Net.*
3. **Talk**, 15th Research Day, CMC Vellore, October 2025: *Before we treat, can we tell? A locoregional recurrence signature in head and neck cancer.* ([slides](https://hash123shaikh.github.io/files/15th%20Research%20Day%20Talk%20%40%20CMCV%20-%20Hasan%20Shaikh.pdf))
4. **Paper**, AIHC 2025, NIT Calicut, December 2025: *Metaheuristic-driven radiomics for recurrence prediction.*
5. **Digital poster highlight**, ESTRO 2026, Stockholm, Sweden, May 2026.
6. **Talk, second prize**, 16th Research Day, CMC Vellore, 2026: *Can reproducibility be achieved? External validation of image-based prognostic models for head and neck cancer.*

<img src="assets/h-community.svg" alt="Building the community" width="100%">

- **Workshop on Radiomics and Auto Segmentation**: I organised all three editions at CMC Vellore (14 to 15 November 2025, 27 to 28 March 2026, 18 to 19 September 2026), hands-on training for clinicians, medical physicists and researchers. [Certificate](https://drive.google.com/file/d/1Ucz1SRs9rlKJfk40z3huo22ITtUeCwLx/view?usp=drive_link) for the first edition.
- **Head and Neck Cancer Survivorship Program**: organised at CMC Vellore, 12 to 13 September 2025.
- **2nd Annual Winter Symposium on Health Data and AI**: organising team, March 2025.

<img src="assets/h-path.svg" alt="The path" width="100%">

<img src="assets/path.svg" alt="Timeline of education and work" width="100%">

<img src="assets/h-tools.svg" alt="Toolbox" width="100%">

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PyRadiomics](https://img.shields.io/badge/PyRadiomics-FF6F00?style=flat-square&logo=python&logoColor=white)
![nnU-Net](https://img.shields.io/badge/nnU--Net-blueviolet?style=flat-square)
![MedSAM](https://img.shields.io/badge/MedSAM-9cf?style=flat-square)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![PyG](https://img.shields.io/badge/PyTorch_Geometric-3C2179?style=flat-square)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikit-learn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

**Imaging:** 3D Slicer · ITK-SNAP · Orthanc PACS · XNAT · DICOM · NIfTI  
**ML:** PyTorch · PyTorch Geometric · TensorFlow · Keras · scikit-learn · PyRadiomics · nnU-Net  
**Methods:** radiomics · metaheuristic optimisation · graph neural networks  
**Infra:** Docker · GitHub · PostgreSQL · AWS S3 · Bash

<img src="assets/h-believe.svg" alt="What I believe" width="100%">

- AI will eventually automate radiation oncology end to end: delivery, planning, auto-segmentation, adaptive radiotherapy and a paperless, AI-driven medical record. We are close.
- The biggest impact of medical AI will not be in well-resourced hospitals. It will be where expert clinicians are scarce.

<img src="assets/h-talk.svg" alt="Let's talk" width="100%">

I like talking with researchers, clinicians, engineers and anyone curious about AI in healthcare. Research, PhD opportunities, collaborations: all welcome.

📍 Vellore, Tamil Nadu, India · ✉️ [hasanshaikh3198@gmail.com](mailto:hasanshaikh3198@gmail.com) · 🌐 [hash123shaikh.github.io](https://hash123shaikh.github.io/)

<img src="assets/footer.svg" alt="Making medical imaging AI trustworthy, one model at a time." width="100%">
