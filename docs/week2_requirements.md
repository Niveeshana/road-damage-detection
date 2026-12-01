# Requirements Specification — AI-Based Road Damage Detection and Visualisation System

**Version:** 1.0  
**Student Name:** NIVEESHANA A/L BALACHANDRAN  
**Matric Number:** A24AI0072  
**Course:** SAIA 3113 — AI Engineering  
**Project Type:** Individual

# Section 0 — Project Framing and Application Scope

## 0.1 Problem Evidence

Road damage such as longitudinal cracks, transverse cracks, alligator cracks, and potholes can affect road conditions and driving safety. Manual inspection of road surfaces requires human effort and may take considerable time when large numbers of road images or videos need to be reviewed.

The need for road-condition monitoring is demonstrated by existing road maintenance activities and public road-defect reporting initiatives.

**Evidence 1 — Road maintenance activities**

The Ministry of Works Malaysia provides information about road maintenance activities, including pothole patching and scheduled inspections. This supports the need to identify road defects and monitor road conditions.

Source: https://www.kkr.gov.my/en/information-on-road-maintenance

**Evidence 2 — Public road-defect reporting**

The MyJalan KKR application allows members of the public to report road defects. This demonstrates the importance of identifying and reporting road conditions through supporting information such as photographs and location details.

Source: https://www.malaysia.gov.my/en/categories/safety-and-community/road-safety/myjalan-kkr-application

**Dataset evidence**

The RDD2022 dataset provides road images from multiple countries and annotations for four road damage categories. It provides a suitable starting point for developing and evaluating a road damage object detection model.

Source: https://doi.org/10.1002/gdj3.260

## 0.2 Existing Approaches

**Approach 1 — Manual road inspection**

Road inspectors examine road surfaces and identify visible defects. This approach uses human judgement and can provide contextual understanding of road conditions.

Limitation: Reviewing large numbers of road images manually can require considerable time and effort.

**Approach 2 — Deep learning-based road damage detection**

Maeda et al. (2018) explored road damage detection and classification using deep neural networks and smartphone images.

Source: https://doi.org/10.1111/mice.12387

Limitation: Model performance depends on the training data, image quality, and road environments represented in the dataset.

**Approach 3 — Multi-country road damage detection**

Arya et al. (2021) investigated deep learning-based road damage detection and classification across multiple countries.

Source: https://doi.org/10.1016/j.autcon.2021.103935

Limitation: Differences in road surfaces, lighting, weather, and camera conditions can affect how well a model generalises to new environments.

**Approach 4 — RDD2022 dataset**

Arya et al. (2024) introduced the RDD2022 multi-national road damage dataset, which supports the development and evaluation of automatic road damage detection systems.

Source: https://doi.org/10.1002/gdj3.260

Limitation: Dataset diversity does not guarantee that a model will perform equally well on all local road conditions, including Malaysian roads.

## 0.3 Project / Engineering Gap

Existing research demonstrates that deep learning can be used to detect road damage from images. However, a practical prototype also needs an accessible way for users to upload road images and videos, review detection results, and understand the model's output.

This project addresses the practical engineering need to integrate road damage object detection with an image and video visualisation dashboard. The system will display annotated results, detection labels, confidence scores, and basic statistics.

The project will also consider input validation, model performance, false detections, and limitations caused by dataset bias and differences in road environments.

This is a practical engineering gap for the proposed prototype, rather than a claim that no previous road damage detection system exists.

## 0.4 Project Objectives

**O1:** To prepare and document the RDD2022 dataset for road damage model development and evaluation using a clearly defined data-splitting procedure.

**O2:** To develop a YOLO-based object detection model that identifies four road damage categories: longitudinal cracks, transverse cracks, alligator cracks, and potholes.

**O3:** To evaluate the trained model using precision, recall, average precision, mean average precision, and inference time, and to develop a dashboard for visualising image and video detection results.

## 0.5 Intended Users

1. Road maintenance teams — to support preliminary review of road damage images.
2. Local authorities and infrastructure managers — to support road-condition monitoring.
3. Civil engineers and road inspectors — to review detected road defects.
4. Researchers and students — to explore computer vision applications for road damage detection.

## 0.6 Supported Tasks

The system will support the following tasks:

1. Upload road images in JPG, JPEG, and PNG formats.
2. Upload MP4 videos for road damage analysis.
3. Process video frames at a selected or predefined sampling interval.
4. Detect four road damage categories.
5. Display annotated images and processed video-frame results.
6. Display detected damage labels and confidence scores.
7. Show basic statistics for the detected damage categories.
8. Allow users to download selected detection results.

## 0.7 Information / Knowledge Domain

The system focuses on road surface damage detection using computer vision and object detection.

The four target categories are:

- D00 — Longitudinal crack.
- D10 — Transverse crack.
- D20 — Alligator crack.
- D40 — Pothole.

The main training and evaluation data source is the RDD2022 road damage dataset.

## 0.8 Operating Context

The system is intended to operate as a local or demonstration web application through a Streamlit dashboard.

A user uploads an image or MP4 video through the interface. The application processes the input using the trained object detection model and displays the annotated output and detection statistics.

The initial system is designed for controlled testing and demonstration rather than continuous live road monitoring.

## 0.9 Important Constraints

1. The project is limited to the available time and resources of an individual semester project.
2. The model's performance depends on the quality and diversity of the training dataset.
3. The RDD2022 dataset may not fully represent Malaysian road conditions.
4. Video processing will use frame sampling rather than continuous real-time detection.
5. The system requires sufficient computing resources to run object detection.
6. The prototype will not automatically determine road damage severity.
7. Any additional local road images must be collected and used with appropriate permission.
8. The model's evaluation must use data that is separate from its training data.

## 0.10 Explicit Out-of-Scope Tasks

The system will NOT:

- Perform live CCTV or live road-camera monitoring.
- Automatically identify GPS coordinates of road damage.
- Determine the official severity or repair priority of road damage.
- Make autonomous road maintenance decisions.
- Automatically instruct authorities to close roads.
- Replace professional road inspectors.
- Guarantee detection of every road defect.
- Perform vehicle, pedestrian, or traffic-sign recognition as a project objective.

## 0.11 Evaluation Focus

The project will be evaluated based on whether it can detect the four targeted road damage categories, process supported image and video inputs, and display understandable visual results.

The main evaluation questions are:

1. How accurately can the model detect the four road damage categories on held-out test data?
2. How well does the model balance precision and recall?
3. How quickly can the model process an image or sampled video frame?
4. Can users upload supported image and video files and view the detection results?
5. Does the application handle invalid or unsupported files appropriately?
6. Are false detections, dataset limitations, and privacy risks appropriately considered?


# Section 1 — Functional Requirements

| ID | Requirement — The system SHALL | Scope Boundary — The system SHALL NOT |
|---|---|---|
| FR1 | Allow users to upload road images in JPG, JPEG, and PNG formats for damage detection. | Accept unsupported file formats as valid image inputs. |
| FR2 | Allow users to upload MP4 videos and process selected video frames for road damage detection. | Claim to perform continuous live video monitoring. |
| FR3 | Detect and classify visible road damage into D00, D10, D20, and D40 categories. | Claim to identify damage categories that are not included in the trained model. |
| FR4 | Display annotated images or processed video frames with detection labels and confidence scores. | Present a detection as a confirmed road inspection result without human review. |
| FR5 | Display basic detection statistics, including the number of detections for each damage category. | Present detection counts as an official measurement of road damage severity. |
| FR6 | Allow users to download the available annotated detection results. | Automatically publish uploaded images or results to external platforms. |
| FR7 | Validate uploaded files and display an appropriate error message when an input is unsupported, invalid, or cannot be processed. | Continue processing a file that has failed input validation. |

**Requirement traceability to objectives:**

- FR1 and FR2 support O3 by providing the required image and video input functions.
- FR3 supports O2 by providing the four-category road damage detection capability.
- FR4 and FR5 support O3 by presenting model outputs for user review.
- FR6 supports the usability of the application.
- FR7 supports reliable operation and appropriate input handling.


# Section 2 — Non-Functional Requirements

| ID | Quality Attribute | Requirement | Measurement Method | Metric | Proposed Threshold |
|---|---|---|---|---|---|
| NFR1 | Detection Performance | The system shall achieve an acceptable detection performance on a separate held-out test dataset. | Evaluate model predictions against the ground-truth annotations using the same evaluation configuration. | mAP@0.5 | ≥ 70% |
| NFR2 | Detection Correctness | The system shall maintain an acceptable balance between correct detections and missed road damage instances. | Evaluate predictions against ground-truth annotations on the held-out test dataset. | Precision and Recall | Both ≥ 65% |
| NFR3 | Processing Performance | The system shall process an individual image within a reasonable time under the documented test environment. | Measure inference time for a defined set of test images using the same hardware and configuration. | Average inference time per image | ≤ 2 seconds |
| NFR4 | Input Reliability | The system shall correctly handle supported and unsupported input files. | Test valid images, valid MP4 videos, corrupted files, and unsupported formats. | Successful handling rate for defined test cases | 100% |
| NFR5 | Usability | The system shall display detection results and statistics in a clear and understandable format. | Review the dashboard using a checklist covering upload, result display, labels, confidence scores, and statistics. | Completed usability checklist items | 100% of defined essential items |

## NFR Measurement Notes

1. mAP@0.5 measures the model's average precision across the four road damage categories at an intersection-over-union threshold of 0.5.
2. Precision measures how many predicted detections are correct.
3. Recall measures how many actual annotated road damage instances are detected.
4. Inference time should be measured separately from video upload time and total video processing time.
5. Input reliability should be tested using a predefined set of valid, invalid, corrupted, and unsupported files.
6. The hardware, model configuration, image size, and test conditions must be documented so that processing-time results can be interpreted correctly.

**Note:** These thresholds are initial engineering targets for the prototype. They are not claims about the model's current performance. Actual results will be recorded after implementation and testing.


# Section 3 — Responsible AI Requirements

| ID | Responsible AI Risk | Requirement | Measurement Method | Metric | Proposed Threshold |
|---|---|---|---|---|---|
| RAI1 | False Negative Detection | The system shall maintain an acceptable recall level for the four road damage categories so that missed detections are reduced. | Evaluate class-wise recall on the held-out test dataset. | Overall recall | ≥ 65% |
| RAI2 | False Positive Detection | The system shall provide confidence scores for detected road damage so that users can review uncertain predictions. | Inspect detection outputs and verify that confidence scores are displayed for every reported detection. | Detection confidence display rate | 100% |
| RAI3 | Dataset Bias and Generalisation | The system shall document the dataset's geographic and environmental limitations and report performance separately for each damage category. | Review dataset documentation and calculate class-wise evaluation metrics. | Four-category evaluation coverage | 4 out of 4 classes reported |
| RAI4 | Privacy | The application shall process uploaded images and videos without intentionally publishing identifiable information to external services. | Review the application workflow and inspect whether uploaded files are transmitted to external services. | Unauthorised external file transmissions | 0 |
| RAI5 | Human Oversight | The system shall communicate that its predictions are preliminary detections requiring human review. | Inspect the dashboard and confirm that a clear limitation notice is displayed. | Presence of human-review notice | 100% of result views |

## Responsible AI Implementation Notes

**RAI1 — False negatives:** A missed pothole or crack could cause users to overlook an actual road defect. Recall should be evaluated for each category, not only as an overall value.

**RAI2 — False positives:** Shadows, road markings, and surface patterns may be incorrectly classified as damage. Confidence scores can help users review predictions, but confidence scores do not guarantee correctness.

**RAI3 — Dataset bias:** The model is developed using RDD2022, which contains images from multiple countries. Its performance may differ on Malaysian road surfaces and local environmental conditions.

**RAI4 — Privacy:** Uploaded road images and videos may contain faces or vehicle registration numbers. The prototype should avoid unnecessary external transmission and should not publish identifiable content.

**RAI5 — Human oversight:** The application is a supporting visual inspection tool. Users must not treat its predictions as official road-condition assessments or automatic maintenance decisions.

**Note:** These are proposed requirements and targets. The actual implementation and testing evidence must be recorded during later development.


## Part A Reflection

The most difficult Responsible AI requirement to measure technically is RAI3, which concerns dataset bias and generalisation.

The model is trained using the RDD2022 dataset, which contains road images from different countries and environments. However, the dataset may not fully represent Malaysian road conditions, lighting, weather, and road surface characteristics.

Evaluating the model on the original test dataset can show how well it performs on that dataset, but it cannot fully prove that the model will perform equally well on local Malaysian roads.

To evaluate this risk more effectively, additional representative Malaysian road images would be useful. The model's precision and recall could then be compared across different road environments and damage categories.

This requirement is challenging because obtaining a sufficiently diverse and correctly annotated local dataset may require additional time and resources.