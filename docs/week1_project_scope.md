# Week 1 Project Scope — AI-Based Road Damage Detection and Visualisation System

**Student Name:** NIVEESHANA A/L BALACHANDRAN  
**Matric Number:** A24AI0072  
**Course:** SAIA 3113 — AI Engineering  
**Project Type:** Individual Semester Project

## 1. Project Name

AI-Based Road Damage Detection and Visualisation System

## 2. Domain

Artificial Intelligence, Computer Vision, Road Infrastructure Monitoring, and Intelligent Transportation Systems.

## 3. Problem Statement

Road damage such as cracks and potholes can affect road safety and driving comfort. Identifying road damage through manual inspection can require considerable time and effort, especially when many road images need to be reviewed.

In Malaysia, road maintenance activities include pothole patching and scheduled inspections. The MyJalan application also allows members of the public to report road defects using photographs and location information. These activities show the importance of identifying and reporting road conditions.

This project proposes an AI-based road damage detection and visualisation system that uses computer vision to identify common road damage from uploaded images and videos. The system aims to assist users in reviewing road conditions more efficiently. It is intended as a supporting inspection tool and does not replace professional road inspections or maintenance decisions.

## 4. Evidence of the Problem

**Evidence 1 — Road maintenance activities in Malaysia**

The Ministry of Works describes road maintenance activities such as pothole patching, scheduled inspections, and other maintenance work. This demonstrates the need for road-condition monitoring and the identification of road defects.

**Source:** Ministry of Works Malaysia — Information on Road Maintenance  
https://www.kkr.gov.my/en/information-on-road-maintenance

**Evidence 2 — Public reporting of road defects**

The MyJalan application provides a platform for the public to report road defects and public infrastructure issues. Users can submit photographs and GPS location information. This demonstrates the practical importance of identifying and reporting road defects.

**Source:** Malaysia Government — MyJalan KKR Application  
https://www.malaysia.gov.my/en/categories/safety-and-community/road-safety/myjalan-kkr-application

## 5. Initial Related Work / Existing Approaches

**Study / Solution 1: Road Damage Detection and Classification Using Deep Neural Networks with Smartphone Images**

**Authors:** Maeda et al. (2018)

**Source:** https://doi.org/10.1111/mice.12387

**Description:**

This research explored the use of deep neural networks to detect and classify road damage using smartphone images. It demonstrated the potential of computer vision for automated road damage identification.

**Key limitation relevant to this project:**

The study used an earlier road-damage dataset and research setup. A new implementation still needs to evaluate its model on the selected dataset and application requirements.

**Study / Solution 2: Deep Learning-Based Road Damage Detection and Classification for Multiple Countries**

**Authors:** Arya et al. (2021)

**Source:** https://doi.org/10.1016/j.autcon.2021.103935

**Description:**

This research investigated deep learning methods for road damage detection across multiple countries. It presented a large-scale road damage dataset and explored the use of models for identifying road damage in different geographical settings.

**Key limitation relevant to this project:**

Performance across different countries and road environments may vary. A model trained on one dataset should not automatically be assumed to perform equally well on local Malaysian road conditions.

**Study / Solution 3: RDD2022 — A Multi-National Image Dataset for Automatic Road Damage Detection**

**Authors:** Arya et al. (2024)

**Source:** https://doi.org/10.1002/gdj3.260

**Description:**

RDD2022 is a multi-national road damage image dataset containing images from six countries. It includes four major road-damage categories: longitudinal cracks, transverse cracks, alligator cracks, and potholes. The dataset supports research and development of automatic road damage detection systems.

**Key limitation relevant to this project:**

Although the dataset provides diverse road images, its geographic coverage does not guarantee that a model will perform accurately on every local road environment. The model must be evaluated carefully, and its limitations should be reported.

## 6. Engineering Gap / Limitation

Existing road damage research demonstrates the usefulness of deep learning for identifying road defects. However, a practical prototype also needs a clear workflow for processing input images and videos, displaying detection results, and helping users review the detected damage.

The engineering gap addressed by this project is the development of an integrated prototype that combines object detection with an accessible visualisation dashboard. The system will support image uploads and video processing through frame sampling, display annotated results, and provide basic detection statistics.

The project will also document model performance, input validation, and limitations. In particular, the evaluation must consider class imbalance, possible differences between the training data and local road conditions, and false-positive and false-negative detections.

## 7. Initial Project Objectives

**O1:** To prepare and document the RDD2022 road damage dataset for training and evaluation, using a clearly defined data-splitting procedure.

**O2:** To develop a YOLO-based object detection model for identifying four road damage categories: longitudinal cracks, transverse cracks, alligator cracks, and potholes.

**O3:** To evaluate the model using precision, recall, average precision, mean average precision, and inference time.

**O4:** To develop a Streamlit dashboard that allows users to upload road images and videos, view annotated detection results, and review detection statistics.

**O5:** To evaluate the functionality of the prototype, including image and video input handling, invalid-input handling, and processing performance.

## 8. Target Users

1. Road maintenance teams — to support the review of road images and possible damage locations.
2. Local authorities and infrastructure managers — to assist with preliminary road-condition monitoring.
3. Civil engineers and road inspectors — to support the visual review of possible road defects.
4. Researchers and students — to explore computer vision approaches for road damage detection.

The system is intended to support human inspection and should not be used as the sole basis for road maintenance or safety decisions.

## 9. Data Sources

**Source 1: RDD2022 Road Damage Dataset**

Purpose: Main image dataset for model development and evaluation.

URL: https://figshare.com/articles/dataset/RDD2022_-_The_multi-national_Road_Damage_Dataset_released_through_CRDDC_2022/21431547

**Source 2: RDD2022 Research Article**

Purpose: Dataset documentation, description of road-damage categories, and background for the project.

URL: https://doi.org/10.1002/gdj3.260

**Source 3: Ministry of Works Malaysia — Information on Road Maintenance**

Purpose: Public reference for road maintenance activities and the importance of identifying road defects.

URL: https://www.kkr.gov.my/en/information-on-road-maintenance

**Source 4: MyJalan KKR Application**

Purpose: Public reference for the Malaysian road-defect reporting process and the use of photographs and location information.

URL: https://www.malaysia.gov.my/en/categories/safety-and-community/road-safety/myjalan-kkr-application

The RDD2022 dataset is the main source of model images. The other sources provide project background and domain context; they are not claimed to be training data for the object-detection model.

## 10. Similarities to EduAdvisor

Both projects apply artificial intelligence to a practical problem and aim to provide useful information to users through an application interface.

Both projects also require a defined problem statement, suitable data sources, system development, evaluation, and consideration of Responsible AI risks.

## 11. Differences from EduAdvisor

EduAdvisor is a document-grounded question-answering system that helps students obtain academic information from university documents.

In contrast, the AI-Based Road Damage Detection and Visualisation System is a computer vision project. It analyses images and video frames to identify visible road damage using an object detection model.

EduAdvisor focuses on retrieving and generating text-based answers, while this project focuses on visual object detection and presenting annotated images and detection statistics.

## 12. Responsible AI Risks

**Risk 1 — False Negative Detection**

The model may fail to detect actual road damage, such as a small pothole or a crack with poor visibility.

**Impact:** Users may overlook damaged road areas if they rely too heavily on the system's results.

**Mitigation:** Evaluate recall, inspect false-negative examples, and communicate that the system is only a supporting inspection tool.

**Risk 2 — False Positive Detection**

The model may identify road markings, shadows, or other surface patterns as road damage.

**Impact:** Users may spend time reviewing incorrect detections, which could reduce trust in the system.

**Mitigation:** Evaluate precision, inspect false-positive examples, and display confidence scores with the detections.

**Risk 3 — Dataset Bias and Limited Generalisation**

The RDD2022 dataset contains images from several countries, but road surfaces, lighting, weather, and camera conditions may differ from Malaysian environments.

**Impact:** The model may perform less accurately on road images that differ from its training data.

**Mitigation:** Document the dataset's geographic limitations and evaluate the model using additional representative local images if suitable data becomes available.

**Risk 4 — Privacy**

Images or videos recorded on public roads may contain vehicle registration numbers, faces, or other identifiable information.

**Impact:** Personal information could be exposed if images are stored or shared without appropriate care.

**Mitigation:** Avoid collecting unnecessary personal information, restrict access to stored files, and blur identifiable details where appropriate before sharing examples.

## 13. Project Scope and Limitations

The initial project scope includes:

- Detecting four road damage categories.
- Processing uploaded JPG, JPEG, and PNG images.
- Processing uploaded MP4 videos using frame sampling.
- Displaying annotated images or video-frame results.
- Showing detection labels, confidence scores, and basic per-class statistics.
- Allowing users to download selected results.

The initial prototype does not include:

- Live road-camera monitoring.
- Automatic GPS-based road mapping.
- Road damage severity grading.
- Automatic road repair recommendations.
- Autonomous decisions about road closures or maintenance.

The system is a prototype for supporting visual inspection and research. Its results require human review.