# Week 2 — Architecture Decisions and Traceability

**Project:** AI-Based Road Damage Detection and Visualisation System

**Student Name:** NIVEESHANA A/L BALACHANDRAN

**Matric Number:** A24AI0072

**Version:** 1.0

# Section 1 — Architecture Decisions and Trade-offs

## ADR1 — Separate Image and Video Input Processing

**Requirement / Constraint:**

FR1 and FR2 require the system to support both image uploads and MP4 video uploads. Video input requires frame sampling before object detection can be performed on individual frames.

**Alternatives Considered:**

1. Support image uploads only.
2. Process images and videos through one input-handling workflow without distinguishing their processing needs.
3. Provide image processing and video frame sampling as separate input-processing capabilities.

**Selected Option:**

Provide separate image processing and video frame sampling capabilities within the input-processing component.

**Trade-off Accepted:**

This design requires additional processing logic for video inputs. However, it allows the application to support both image and video analysis while keeping the input workflow organised.

## ADR2 — Include Input Validation Before Model Processing

**Requirement / Constraint:**

FR7 and NFR4 require the system to handle supported and unsupported files appropriately.

**Alternatives Considered:**

1. Send every uploaded file directly to the detection model.
2. Validate file type and input readability before model processing.

**Selected Option:**

Include an input-validation component before the image-processing and model-inference stages.

**Trade-off Accepted:**

Input validation adds an additional processing step. However, it helps prevent unsupported or corrupted files from causing processing failures.

## ADR3 — Display Detection Confidence and Annotated Results

**Requirement / Constraint:**

FR4, FR5, RAI2 and RAI5 require understandable results and appropriate human review.

**Alternatives Considered:**

1. Display only the predicted damage category.
2. Display the category, bounding box, and confidence score.
3. Display the category, bounding box, confidence score, and basic category statistics.

**Selected Option:**

Display annotated detection results with labels, confidence scores, and basic category statistics.

**Trade-off Accepted:**

The additional information makes the dashboard more complex. However, it gives users more context when reviewing predictions and helps them identify uncertain detections.

# Section 2 — Initial Requirements Traceability Matrix

| Objective | Requirement | Evaluation Criterion | Architecture Element | Later Evidence |
|---|---|---|---|---|
| O1 / O2 | FR3 / NFR1 | Four-category road damage detection performance | Road Damage Detection Model | Held-out test results, precision, recall and mAP |
| O3 | FR1 / FR2 / FR7 / NFR4 | Image and video input handling | Application Interface, Input Validation and Video Frame Sampling | Supported and unsupported file test results |
| O3 | FR4 / FR5 / RAI2 | Detection result visualisation | Output Processing and Results Dashboard | Screenshots showing annotated results, confidence and statistics |
| O2 | NFR2 / RAI1 | Detection precision and recall | Road Damage Detection Model and Model Evaluation | Class-wise precision and recall results |
| O3 | NFR3 | Image inference time | Road Damage Detection Model | Recorded inference time under documented hardware conditions |
| O3 | RAI5 | Human review notice | Responsible AI Controls and Application Interface | Screenshot showing the limitation notice |

# Section 3 — V1 Architecture Review

The proposed V1 architecture is based on the functional, non-functional, and Responsible AI requirements defined in Part A.

The application interface supports user interaction and file uploads. Input validation checks whether the uploaded files are supported before they enter the processing workflow. Image processing and video frame sampling prepare the input for the road damage detection model.

The detection model identifies the four road damage categories and produces predictions. Output processing prepares the detected labels, bounding boxes, and confidence scores for visualisation. The dashboard then presents annotated results and basic detection statistics.

The dataset and model evaluation components support model development and performance assessment. Responsible AI controls are included to communicate system limitations, support human review, and address privacy and dataset bias concerns.

The architecture is designed to support the initial project requirements without adding unnecessary production-level components.

# Section 4 — Architecture Reflection

The most important architecture decision is the inclusion of input validation before model processing.

This decision is driven by FR7 and NFR4, which require the system to handle invalid and unsupported inputs appropriately.

Without input validation, corrupted or unsupported files may cause the application to fail during processing. Including this component adds a small amount of processing complexity, but improves the reliability of the application.

Another important decision is to include video frame sampling. This allows the system to analyse MP4 videos without requiring continuous real-time processing.

Overall, the architecture prioritises the main project requirements while keeping the V1 design manageable for an individual semester project.