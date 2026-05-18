"""
========================================================================================================
PROJECT DESCRIPTION & RUN INSTRUCTIONS
========================================================================================================

PROJECT DESCRIPTION:
This production-grade data science pipeline fulfills the requirements of the Final Project for Computer
Programming 1 for the Electronics Engineering Department at the Technological University of the Philippines.
Mapping to Pillar 1 (Environmental Engineering) based on Student ID ending in 1, this system ingests, 
cleans, processes, and visualizes an environmental engineering dataset tracking water quality and potability
metrics to evaluate pH buffering capacity and total dissolved solids (TDS).

STUDENT INFO:
- Name: Jharianne Santos
- ID Number: TUPM-25-3681
- Institution: Technological University of the Philippines - Manila
- Department: Electronics Engineering Department
- Engineering Pillar: Pillar 1 (Environmental Engineering)
- Research Topic Code: ENV-04 (pH Buffering Capacity & TDS)

REPOSITORY ARCHITECTURE:
The directory structure follows the strict guidelines outlined in the project manual:
EDS_TUPM-25-3681_Santos/
├── data/
│   ├── water_quality.csv         # Raw read-only source dataset
│   └── dataset_cleaned.csv       # Processed, imputed, and engineered checkpoint data
├── outputs/
│   ├── static_1_ph_distribution.png
│   ├── static_2_solids_boxplot.png
│   ├── static_3_correlation_heatmap.png
│   ├── animation_1_water_profile_evolution.html
│   └── animation_2_potability_growth.html
├── main.py
├── requirements.txt
└── README.md
========================================================================================================
"""