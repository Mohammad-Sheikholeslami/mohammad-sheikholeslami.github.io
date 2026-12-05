---
# Display name
title: Mohammad Sheikholeslami

# Name pronunciation (optional)
name_pronunciation: 

# Full name (for SEO)
first_name: Seyed Mohammad
last_name: Sheikholeslami

# Status emoji
status:
  icon: 

# Is this the primary user of the site?
superuser: true

# Role/position/tagline
role: Ph.D. in Electrical and Computer Engineering

# Organizations/Affiliations to display in Biography blox
organizations:
  - name: University of Toronto
    url: https://www.utoronto.ca/

# Social network links
# Need to use another icon? Simply download the SVG icon to your `assets/media/icons/` folder.
profiles:
  - icon: at-symbol
    url: 'mailto:sm.sheikholeslami@mail.utoronto.ca'
    label: E-mail Me
  - icon: brands/google-scholar
    url: https://scholar.google.ca/citations?hl=en&user=MKLh1VUAAAAJ
  - icon: brands/github
    url: https://github.com/Mohammad-Sheikholeslami
  - icon: brands/linkedin
    url: http://linkedin.com/in/s-mohammad-sheikholeslami-phd
  # - icon: brands/instagram
   # url: https://www.instagram.com/

education_records:
  - featured: true
    degree: Ph.D. in Electrical and Computer Engineering
    institution: University of Toronto
    location: Toronto, Ontario, Canada
    date_start: 2022-09-01
    date_end: 2025-10-01
    logo: media/icons/custom/uoft.svg
    summary: Research on multimodal federated learning for resource-limited wireless networks, including cell-free massive MIMO systems.
    research_areas:
      - Multimodal Federated Learning
      - Cell-Free Massive MIMO
      - Resource-Efficient AI
    links:
      - label: "Supervisor: Prof. Konstantinos N. Plataniotis"
        url: https://www.ece.utoronto.ca/people/plataniotis-k-n/
      - label: Hierarchical multimodal federated learning
        url: https://doi.org/10.1109/ojcoms.2025.3614440
      - label: Multimodal activity-recognition study
        url: https://doi.org/10.1109/access.2025.3548001
  - degree: M.Sc. in Communications Engineering
    institution: University of Tehran
    location: Tehran, Iran
    date_start: 2017-09-01
    date_end: 2020-09-01
    logo: media/education/university-of-tehran.svg
    summary: Studied data-center energy-cost minimization through smart-grid demand-response programs.
    research_areas:
      - Smart Grids
      - Data-Center Energy Optimization
      - Demand Response
    links:
      - label: "Related publication: cloud data centers and demand response"
        url: https://doi.org/10.1049/stg2.12082
  - degree: B.Sc. in Electrical Power Engineering
    institution: Bu-Ali Sina University
    location: Hamedan, Iran
    date_start: 2013-09-01
    date_end: 2017-08-30
    logo_url: https://basu.ac.ir/documents/20123/0/nav-logo.svg/672df7c7-6af2-9798-975a-41b1435e9280?t=1705146235692
work:
  - position: Teaching Assistant
    company_name: University of Toronto
    company_url: ''
    company_logo: ''
    date_start: 2023-09-01
    date_end: '2025-09-01'
    summary: |2-
      I TAed both undergraduate and graduate courses, mostly related to machine learning and AI. I was the Lead TA for CSC311 in winters 2024 and 2025. 
# Skills
# Add your own SVG icons to `assets/media/icons/`
skills:
  - name: Technical Skills
    items:
      - name: Python
        description: ''
        percent: 80
        icon: devicon/python
      - name: MATLAB
        description: ''
        percent: 100
        icon: devicon/rstudio
      - name: PyTorch
        description: ''
        percent: 40
        icon: devicon/pytorch
  - name: Hobbies
    color: '#eeac02'
    color_border: '#f0bf23'
    items:
      - name: Hiking
        description: ''
        percent: 60
        icon: person-simple-walk
      - name: Dogs
        description: ''
        percent: 100
        icon: dog
      - name: Photography
        description: ''
        percent: 80
        icon: camera

languages:
  - name: English
    percent: 100
  - name: Kurdish
    percent: 100
  - name: Persian
    percent: 100

# Awards.
#   Add/remove as many awards below as you like.
#   Only `title`, `awarder`, and `date` are required.
#   Begin multi-line `summary` with YAML's `|` or `|2-` multi-line prefix and indent 2 spaces below.
awards:
  - title: Edward S. Rogers Graduate Fellowship at the University of Toronto
    url: https://www.ece.utoronto.ca/
    date: '2022-09-01'
    awarder: University of Toronto, ON, Canada
    #icon: "custom/iicon"
    #summary: |
    #  I studied the found a deep passion.
  - title: Graduate Research Fellowship at the University of Toronto
    url: https://www.ece.utoronto.ca/
    date: '2022-09-01'
    awarder: University of Toronto, ON, Canada
  - title: Graduate Research Fellowship at the University of Tehran
    url: https://ut.ac.ir/en
    date: '2017-09-01'
    awarder: University of Tehran
  - title: Nationwide University Entrance Exam for Graduate degree in Electrical Engineering
    date: '2017-05-01'
    summary: Ranked 84th among about 30000 participants.


interests:
  - "Federated Learning"
  - "Multi-modal Foundation Models"
  - "Cell-Free Massive MIMO"
  - "Data Centre Networks"

interest_descriptions:
  "Federated Learning": "Federated Learning allows ML without sharing raw data."
  "Multi-modal Foundation Models": "Large-scale pre-trained models across vision, text, and sensors."
  "Cell-Free Massive MIMO": "Decentralized AI training using dense access points in 6G networks."
  "Data Centre Networks": "Energy Cost Minimization in Data Centres"
papers:
  - number: "P14"
    title: "Hierarchical Multimodal Federated Learning Over Cell-Free Massive MIMO Systems"
    url: "https://doi.org/10.1109/ojcoms.2025.3614440"
    publication_details: "IEEE Open Journal of the Communications Society, 2025"
    figure_extension: "png"
    figure_alt: "Figure 3: Hierarchical federated learning across users, edge control units, and a cloud data center, with device-modality selection and personalized fusion."
    figure_credit: "Fig. 3, Sheikholeslami et al., IEEE Open Journal of the Communications Society (2025)."
    authors: "S. Mohammad Sheikholeslami, P. C. Ng, K. N. Plataniotis"
    summary: "This paper designs and optimizes hierarchical multimodal federated learning for large-scale networks with learning-latency and long-term budget objectives."
    category: "ML over IoT Networks"
    categories: ["Scalable AI over Wireless Networks"]
    tags: ["Cell-Free Massive MIMO", "Hierarchical Multimodal FL", "Resource Allocation"]
    status: "published"
  - number: "P13"
    title: "Multi-Modal Federated Learning Over Cell-Free Massive MIMO Systems for Activity Recognition"
    url: "https://doi.org/10.1109/access.2025.3548001"
    publication_details: "IEEE Access, 2025"
    figure_extension: "png"
    figure_alt: "Figure 1: Multimodal federated learning over cell-free massive MIMO, with user devices, access points, and a central control unit."
    figure_credit: "Fig. 1, Sheikholeslami et al., IEEE Access (2025), CC BY 4.0."
    authors: "S. Mohammad Sheikholeslami, P. C. Ng, J. Abouei, K. N. Plataniotis"
    summary: "This paper fuses multimodal data in a distributed, resource-constrained setting while optimizing learning latency."
    category: "ML over IoT Networks"
    categories: ["Scalable AI over Wireless Networks", "Applied AI"]
    tags: ["Multimodal FL", "Activity Recognition", "Late Fusion"]
    status: "published"
  - number: "P12"
    title: "Communication-Efficient Federated Learning for Hybrid VLC/RF Indoor Systems"
    url: "https://doi.org/10.1109/access.2022.3216710"
    publication_details: "IEEE Access, 2022"
    figure_extension: "png"
    figure_alt: "Figure 1: Smart hybrid VLC/RF indoor environment with ceiling VLC transmitters, a radio-frequency access point, and smart devices."
    figure_credit: "Fig. 1, Sheikholeslami et al., IEEE Access (2022)."
    authors: "S. Mohammad Sheikholeslami, A. Rasti-Meymandi, S. J. Seyed-Mohammadi, J. Abouei, K. N. Plataniotis"
    summary: "This paper develops a joint device-selection and resource-allocation framework for non-IID federated learning data."
    category: "ML over IoT Networks"
    categories: ["Scalable AI over Wireless Networks"]
    tags: ["Hybrid VLC/RF", "Device Selection", "Resource Allocation"]
    status: "published"
  - number: "P11"
    title: "Privacy-Preserving Federated Action Recognition via Differentially Private Selective Tuning and Efficient Communication"
    url: "https://doi.org/10.1109/icip61757.2026.11630399"
    publication_details: "IEEE ICIP, 2026"
    figure_extension: "png"
    figure_alt: "Figure 1: Federated video-learning clients and server, illustrating gradient attacks and communication overhead."
    figure_credit: "Fig. 1, Zakariyya et al., University of Glasgow accepted manuscript, CC BY 4.0."
    authors: "I. Zakariyya, P. C. Ng, K. B. Sivangi, S. Mohammad Sheikholeslami, K. N. Plataniotis, F. Deligianni"
    summary: "This paper develops a communication-efficient federated learning framework for video data using foundation models."
    category: "Multimodal Foundation Models"
    categories: ["Applied AI"]
    tags: ["Video Action Recognition", "Differential Privacy", "Selective Tuning"]
    status: "published"
  - number: "P10"
    title: "Leveraging Foundation Models for Efficient Federated Learning in Resource-restricted Edge Networks"
    url: "https://arxiv.org/abs/2409.09273"
    publication_details: "arXiv, 2024"
    figure_extension: "png"
    figure_alt: "Figure 1: FedD2P workflow for aggregating client knowledge, generating prompts, and distilling a frozen vision-language foundation model."
    figure_credit: "Fig. 1, Atapour et al., arXiv:2409.09273, CC BY 4.0."
    authors: "S. K. Atapour, S. J. Seyedmohammadi, S. Mohammad Sheikholeslami, J. Abouei, K. N. Plataniotis, A. Mohammadi"
    summary: "This paper uses knowledge distillation to integrate foundation models into federated learning for resource-limited devices."
    category: "Multimodal Foundation Models"
    categories: ["Multimodal Foundation Models"]
    tags: ["Foundation Models", "Federated Learning", "Knowledge Distillation", "Edge Networks"]
    status: "preprint"
  - number: "P9"
    title: "Towards Collaborative Multimodal Federated Learning for Human Activity Recognition in Smart Workplace Environments"
    url: "https://doi.org/10.1109/icasspw62465.2024.10627018"
    publication_details: "IEEE ICASSP Workshops, 2024"
    figure_extension: "png"
    figure_alt: "Figure 1: CoMFL coordinates local collaborative training and global federated learning, with a network to reconstruct missing modalities."
    figure_credit: "Fig. 1, Sheikholeslami et al., IEEE ICASSP Workshops (2024)."
    authors: "S. Mohammad Sheikholeslami, P. C. Ng, H. Liu, Y. Yu, K. N. Plataniotis"
    summary: "This paper enables privacy-preserving multimodal data fusion for human activity recognition."
    category: "Multimodal Foundation Models"
    categories: ["Multimodal Foundation Models"]
    tags: ["Multimodal Federated Learning", "Human Activity Recognition", "Privacy-Preserving Fusion"]
    status: "published"
  - number: "P8"
    title: "Multi-Model Federated Learning Optimization Based on Multi-Agent Reinforcement Learning"
    url: "https://doi.org/10.1109/camsap58249.2023.10403421"
    publication_details: "IEEE CAMSAP, 2023"
    authors: "S. K. Atapour, S. J. Seyedmohammadi, S. Mohammad Sheikholeslami, J. Abouei, A. Mohammadi, K. N. Plataniotis"
    summary: "This paper studies multi-agent reinforcement learning for multi-model federated learning optimization."
    category: "Multimodal Foundation Models"
    categories: ["Multimodal Foundation Models"]
    tags: ["Multi-Model Federated Learning", "Multi-Agent Reinforcement Learning", "Optimization"]
    status: "published"
  - number: "P7"
    title: "Large-Scale Federated Learning for Hybrid Cell-Free Massive MIMO and Visible Light Communication Systems"
    url: "https://doi.org/10.1109/pimrc62392.2025.11275256"
    publication_details: "IEEE PIMRC, 2025"
    figure_extension: "png"
    figure_alt: "Figure 1: Federated learning across outdoor cell-free massive MIMO and indoor VLC environments, coordinated by a central control unit."
    figure_credit: "Fig. 1, Sheikholeslami et al., IEEE PIMRC (2025)."
    authors: "S. Mohammad Sheikholeslami, P. C. Ng, K. N. Plataniotis"
    summary: "This paper optimizes federated learning over large-scale networks with both indoor and outdoor users."
    category: "AI Infrastructure"
    categories: ["Scalable AI over Wireless Networks"]
    tags: ["Federated Learning", "Cell-Free Massive MIMO", "Visible Light Communication"]
    status: "published"
  - number: "P6"
    title: "Intelligent Privacy-Preserving Demand Response for Green Data Centers"
    url: "https://doi.org/10.1016/j.epsr.2023.109394"
    publication_details: "Electric Power Systems Research, 2023"
    authors: "A. Alinezhadi, S. Mohammad Sheikholeslami, S. K. Atapour, J. Abouei, K. N. Plataniotis"
    summary: "This paper trains a reinforcement-learning decision-maker to minimize data-center costs without sharing confidential data."
    category: "AI Infrastructure"
    categories: ["Scalable AI over Wireless Networks", "Applied AI"]
    tags: ["Privacy-Preserving Reinforcement Learning", "Demand Response", "Green Data Centers"]
    status: "published"
  - number: "P5"
    title: "Cloud Data Center Participation in Smart Demand Response Programs for Energy Cost Minimisation"
    url: "https://doi.org/10.1049/stg2.12082"
    publication_details: "IET Smart Grid, 2022"
    authors: "S. Mohammad Sheikholeslami, A. M. Rabiei, M. Mohammad-Taheri, J. Abouei"
    summary: "This paper reduces the energy costs of geo-distributed cloud data centers by scheduling workloads across time and regions."
    category: "AI Infrastructure"
    categories: ["Scalable AI over Wireless Networks"]
    tags: ["Cloud Data Centers", "Workload Scheduling", "Demand Response"]
    status: "published"
  - number: "P4"
    title: "Robust Hedging with GAN Distributional Reinforcement Learning"
    publication_details: "To be submitted, 2026"
    summary: "This paper trains GAN-based reinforcement learning for decision-making in highly volatile environments."
    category: "Applied AI"
    categories: ["Applied AI"]
    tags: ["Generative Adversarial Networks", "Distributional Reinforcement Learning", "Robust Hedging"]
    status: "manuscript"
  - number: "P3"
    title: "ISAC-based Trustworthy Federated Learning for Internet of Medical Things"
    publication_details: "To be submitted, 2026"
    summary: "This paper proposes trustworthy federated learning for the Internet of Medical Things using integrated sensing and communication."
    category: "Applied AI"
    categories: ["Applied AI", "Scalable AI over Wireless Networks"]
    tags: ["Trustworthy Federated Learning", "ISAC", "Internet of Medical Things"]
    status: "manuscript"
  - number: "P2"
    title: "MoFLeuR: Motion-based Federated Learning Gesture Recognition"
    url: "https://ieeexplore.ieee.org/abstract/document/10555602"
    publication_details: "IEEE ICHMS, 2024"
    authors: "J. Abouei, S. J. Seyedmohammadi, S. Mohammad Sheikholeslami, A. Mohammadi, K. N. Plataniotis"
    summary: "This paper develops a novel selection scheme to mitigate statistical heterogeneity in gesture recognition."
    category: "Applied AI"
    categories: ["Applied AI", "Multimodal Foundation Models"]
    tags: ["Gesture Recognition", "Federated Learning", "Statistical Heterogeneity"]
    status: "published"
  - number: "P1"
    title: "Sub-Decimeter VLC 3D Indoor Localization With Handover Probability Analysis"
    url: "https://doi.org/10.1109/access.2021.3108173"
    publication_details: "IEEE Access, 2021"
    authors: "S. Mohammad Sheikholeslami, F. Fazel, J. Abouei, K. N. Plataniotis"
    summary: "This paper combines signal processing and deep learning to achieve sub-decimeter localization error from sensor data."
    category: "Applied AI"
    categories: ["Applied AI", "Scalable AI over Wireless Networks"]
    tags: ["VLC Localization", "Handover Probability", "Signal Processing"]
    status: "published"

---



I earned my Ph.D. in Electrical and Computer Engineering from the University of Toronto. My work focuses on enabling reliable, privacy-preserving, and cost-effective advanced machine learning services for end-users, connecting people and systems across the globe. My research explores these systems across connected infrastructures, from edge IoT devices to large-scale data centers, bringing together three core areas: **trustworthy distributed learning**, **next-generation networks**, and **advanced machine learning models**.


