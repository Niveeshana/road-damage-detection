# Week 2 Evaluation Criteria — AI-Based Road Damage Detection and Visualisation System

**Version:** 1.0  
**Student Name:** NIVEESHANA A/L BALACHANDRAN  
**Matric Number:** A24AI0072  
**Course:** SAIA 3113 — AI Engineering

## 1. Evaluation Criteria Table

| Objective / Requirement ID | Evaluation Criterion | Capability Bucket | Measurement Method | Metric | Proposed Threshold | User / Business Outcome |
|---|---|---|---|---|---|---|
| O2 / FR3 / NFR1 | Road Damage Detection Performance | Domain-specific capability | Evaluate model predictions against ground-truth annotations using the held-out test dataset. | mAP@0.5 | ≥ 70% | Users receive useful preliminary road damage detection results. |
| O2 / FR3 / NFR2 / RAI1 | Detection Precision and Recall | Domain-specific capability | Calculate precision and recall for the four road damage categories using the held-out test dataset. | Overall precision and recall | Both ≥ 65% | Reduces the likelihood of incorrect detections and missed road damage. |
| O3 / NFR3 | Image Inference Time | Cost and latency | Measure the time taken by the model to process a defined set of individual test images under documented hardware conditions. | Average inference time per image | ≤ 2 seconds | Users can review image detection results without excessive waiting. |
| O3 / FR2 / FR7 / NFR4 | Video and Input Handling | Instruction-following capability | Test supported image and MP4 inputs, corrupted files, and unsupported file formats. | Successful handling rate for defined test cases | 100% | Users can upload supported files and receive appropriate error messages for invalid inputs. |
| O3 / FR4 / FR5 / NFR5 | Result Visualisation | Generation capability | Use a checklist to inspect annotated images, labels, confidence scores, and detection statistics. | Completed essential display checklist items | 100% | Users can understand and review the model's output. |
| O3 / RAI3 | Class-wise Performance Reporting | Domain-specific capability | Calculate and report precision, recall, and average precision separately for all four classes. | Number of classes with reported metrics | 4 out of 4 | Users and developers can identify categories where the model performs poorly. |
| O3 / RAI5 | Human Oversight Notice | Instruction-following capability | Inspect the dashboard result view and verify that the human-review limitation notice is visible. | Presence of notice | 100% of result views | Users are reminded that predictions require human review. |

## 2. Evaluation Methodology

The evaluation will use a held-out test dataset that is kept separate from model training.

The model's object detection performance will be assessed using precision, recall, average precision, and mean average precision. Performance will also be reported separately for the four road damage categories.

Processing time will be measured under documented hardware and model settings. Image inference time and total video processing time will be recorded separately.

Application functionality will be tested using supported image and video formats, as well as invalid and unsupported files. The dashboard will be checked to confirm that annotated results, confidence scores, and detection statistics are displayed correctly.

## 3. Interpretation of Thresholds

The thresholds in this table are initial targets for the proposed prototype. They are not measured results.

If a threshold is not achieved, the result should be reported honestly. The model or application may require further improvement, and the reasons for not meeting the target should be discussed.

## 4. Evaluation Limitations

- Model performance on RDD2022 may not represent performance on all Malaysian roads.
- The inference-time result depends on the hardware and model configuration.
- Confidence scores do not guarantee that a detection is correct.
- A successful application test does not prove that the model is suitable for official road maintenance decisions.
- Additional local data and human inspection would be useful for evaluating real-world generalisation.

## Part B Reflection

The most important evaluation criterion is road damage detection performance, particularly the model's precision and recall.

This criterion is important because the main purpose of the project is to identify road damage from images and videos. If the model produces many false detections, users may waste time reviewing incorrect results. If the model misses actual road damage, users may overlook defects that require attention.

Therefore, precision, recall, and mean average precision provide important evidence about whether the model can perform its intended task.

However, model accuracy alone is not enough. The application must also handle uploaded files correctly and present the detection results clearly. A useful system should combine detection performance, reliable input handling, and understandable visualisation.