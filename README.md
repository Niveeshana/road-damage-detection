# AI-Based Road Damage Detection and Visualisation System

> A computer vision prototype that detects common road damage from uploaded images and videos and presents the results through a visualisation dashboard.

## Problem Statement

Road damage such as cracks and potholes requires regular monitoring and inspection. Reviewing large numbers of road images manually can require considerable time and effort.

This project uses a YOLO-based object detection model to identify road damage and a Streamlit dashboard to display annotated results and detection statistics. It is designed to support preliminary road-condition review and does not replace professional inspection.

## Evidence of the Problem

- The Ministry of Works Malaysia describes road maintenance activities that include pothole patching and scheduled inspections.  
  Source: https://www.kkr.gov.my/en/information-on-road-maintenance
- The MyJalan KKR application allows the public to report road defects using photographs and location information.  
  Source: https://www.malaysia.gov.my/en/categories/safety-and-community/road-safety/myjalan-kkr-application

## Initial Related Work / Existing Approaches

- **Maeda et al. (2018):** Road Damage Detection and Classification Using Deep Neural Networks with Smartphone Images.  
  https://doi.org/10.1111/mice.12387
- **Arya et al. (2021):** Deep Learning-Based Road Damage Detection and Classification for Multiple Countries.  
  https://doi.org/10.1016/j.autcon.2021.103935
- **Arya et al. (2024):** RDD2022 — A Multi-National Image Dataset for Automatic Road Damage Detection.  
  https://doi.org/10.1002/gdj3.260

## Engineering Gap / Limitation

The project focuses on combining road damage object detection with an accessible dashboard for image and video review. It also considers input validation, model evaluation, class imbalance, and the limitations of applying a model trained on a multi-national dataset to local road conditions.

## Project Objectives

- O1: Prepare and document the RDD2022 dataset for model development and evaluation.
- O2: Develop a YOLO-based model to detect four road damage categories.
- O3: Evaluate the model using precision, recall, average precision, mean average precision, and inference time.
- O4: Develop a Streamlit dashboard for image and video upload, annotated results, and detection statistics.
- O5: Evaluate the prototype's functionality and limitations.

## Target Users

- Road maintenance teams
- Local authorities and infrastructure managers
- Civil engineers and road inspectors
- Researchers and students

## Data Sources

- RDD2022 Road Damage Dataset: https://figshare.com/articles/dataset/RDD2022_-_The_multi-national_Road_Damage_Dataset_released_through_CRDDC_2022/21431547
- RDD2022 Research Article: https://doi.org/10.1002/gdj3.260
- Ministry of Works Malaysia — Information on Road Maintenance: https://www.kkr.gov.my/en/information-on-road-maintenance
- MyJalan KKR Application: https://www.malaysia.gov.my/en/categories/safety-and-community/road-safety/myjalan-kkr-application

## Responsible AI Considerations

- False positive and false negative detections.
- Dataset bias and limited generalisation to local road conditions.
- Privacy risks from faces and vehicle registration numbers in images or videos.
- The need for human review before maintenance decisions are made.

## Weekly Progress

| Week | Focus | Deliverable | Status |
|---|---|---|---|
| W1 | System map + project scope | README + docs | ✅ |