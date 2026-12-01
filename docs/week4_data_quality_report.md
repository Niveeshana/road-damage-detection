# Topic 4 – Data Quality and Responsible Data Practices Report

## Project Information

| Item | Details |
|---|---|
| Course | SAIA 3113 – AI Engineering |
| University | Universiti Teknologi Malaysia |
| Project | AI-Based Road Damage Detection and Visualisation System |
| Student | NIVEESHANA A/L BALACHANDRAN |
| Matric Number | A24AI0072 |
| Section | 2 |
| Dataset | RDD2022 / RDD_SPLIT |
| Model Framework | YOLO / Ultralytics |

## 1. Introduction

This report presents the data quality assessment and responsible data practices for the AI-Based Road Damage Detection and Visualisation System.

The project uses road images and YOLO-format annotations to identify four road damage categories:

- D00 – Longitudinal crack
- D10 – Transverse crack
- D20 – Alligator crack
- D40 – Pothole

The purpose of Topic 4 is to examine the reliability, consistency, completeness, representation and governance of the prepared dataset before proceeding to model development and evaluation.

The assessment covers image readability, annotation validity, manifest consistency, class distribution, duplicate detection, source coverage and data governance.

## 2. Data Quality Assessment

### 2.1 Dataset Inventory

The available evidence produced three different record totals:

| Evidence source | Records |
|---|---:|
| Processed image manifest (`image_manifest.csv`) | 41 |
| Topic 3 JSON manifest (`week3_manifest.json`) | 82 |
| Visual inventory | 100 |

The visual inventory contained 100 prepared images, 100 original source images and 100 matching label files.

All 100 prepared images were readable, and all 100 corresponding label files were readable.

These totals represent different evidence collections and must not be treated as one reconciled dataset total.

### 2.2 Image Validation

The image validation process checked whether prepared images existed and could be opened successfully.

| Validation item | Result |
|---|---:|
| Prepared images inspected | 100 |
| Prepared images found | 100 |
| Prepared images missing | 0 |
| Readable prepared images | 100 |
| Unreadable prepared images | 0 |
| Original source images found | 100 |
| Original source images missing | 0 |

The results indicate that all images in the 100-record visual inventory were accessible and readable during the validation process.

This result does not establish that every image in the complete project dataset has been validated.

### 2.3 Annotation Validation

The YOLO annotation validation checked annotation line formatting and coordinate values.

| Validation item | Result |
|---|---:|
| Readable label files | 100 |
| Valid-format annotation lines | 146 |
| Malformed annotation lines | 0 |
| Invalid coordinate lines | 0 |
| Annotations with class ID outside the current four-class mapping | 4 |

The four-class mapping currently used in this project is D00, D10, D20 and D40.

Four annotation records contained class ID 4, which is outside the current four-class mapping. However, this should be treated as an unresolved class-mapping issue until the authoritative dataset configuration is checked.

The annotation records should not be silently deleted or reassigned without confirming their intended class definitions.

## 3. Class Distribution Analysis

The extracted annotation distribution was:

| Class ID | Road damage category | Count |
|---|---|---:|
| 0 | D00 – Longitudinal crack | 56 |
| 1 | D10 – Transverse crack | 43 |
| 2 | D20 – Alligator crack | 15 |
| 3 | D40 – Pothole | 28 |
| 4 | Outside current mapping | 4 |
| **Total** | | **146** |

Considering only the 142 annotations belonging to the four intended classes:

- D00: 56 (39.44%)
- D10: 43 (30.28%)
- D20: 15 (10.56%)
- D40: 28 (19.72%)

D20 has the lowest annotation count among the intended categories.

This indicates a potential class imbalance that may affect model learning and detection performance. However, class-count differences alone do not prove that the system is unfair or biased.

Further evaluation should examine class-specific precision, recall and detection performance.

## 4. Manifest Consistency

Two manifest sources were examined:

- `data/processed/image_manifest.csv`
- `data/week3_manifest.json`

The processed CSV contained 41 records, whereas the JSON manifest contained 82 records.

The path comparison showed:

| Manifest comparison | CSV | JSON | Shared |
|---|---:|---:|---:|
| Original source image paths | 41 | 82 | 41 |
| Prepared output image paths | 41 | 82 | 41 |

The path sets were not identical. There were 41 JSON-only paths for both original source images and prepared outputs.

This indicates that the two manifests require further reconciliation before they can be considered fully consistent.

The additional JSON records should be investigated to determine whether they represent another processing version, additional records or a different manifest scope.

## 5. Duplicate Detection

Exact duplicate detection was performed on the 100-record visual inventory using calculated image hashes.

| Duplicate check | Result |
|---|---:|
| Exact duplicate groups | 0 |
| Cross-split exact duplicate groups | 0 |

No exact duplicate groups were detected within the inspected visual inventory.

However, the result applies only to the 100 records inspected. Near-duplicate images, resized copies and visually similar images require additional checks.

The inventory's split information also requires reconciliation with the processed image manifest before making dataset-wide cross-split duplicate claims.

## 6. Data Coverage and Representation

The visual inventory contained 100 records with the derived filename group `China_Drone`.

This group was derived from filename prefixes. It should not be interpreted as verified geographic metadata or proof that every image originated from a specific country or location.

The processed image manifest contained:

| Split | Records |
|---|---:|
| Train | 13 |
| Validation | 15 |
| Test | 13 |
| **Total** | **41** |

The separate visual inventory reported all 100 records as test records. These two split summaries have not yet been reconciled.

Therefore, the project should not claim complete geographic or split coverage until the manifest differences have been investigated.

The dataset may not represent Malaysian road conditions adequately. This is an important limitation when considering deployment in Malaysia.

## 7. Responsible Data Practices

### 7.1 Data Ownership and Licensing

The dataset's ownership, licence, permission for redistribution and applicable usage restrictions have not been independently verified.

**Status: Not verified.**

The original `RDD_SPLIT` dataset and prepared images should therefore remain outside the public Git repository until the applicable rights and redistribution conditions are confirmed.

### 7.2 Privacy and Security

The project should avoid collecting or exposing unnecessary personal information.

Any road images containing identifiable faces, vehicle registration numbers or other potentially sensitive information should be reviewed before public sharing or deployment.

The project repository should not contain API keys, access tokens, private credentials or confidential local paths.

### 7.3 Human Oversight

The system is intended to support road damage inspection and visualisation.

Its predictions should be reviewed by a human inspector before being used for maintenance decisions. The system should not independently determine road repair priorities or replace professional inspection.

### 7.4 Bias and Limitations

The dataset may have imbalanced damage categories and limited geographic coverage.

In particular, the low number of D20 annotations and the filename-derived source information require attention.

The model's performance should be evaluated separately for each damage category and under different road and environmental conditions.

## 8. Data Quality Improvement Plan

| Identified issue | Recommended action |
|---|---|
| Different manifest record counts | Reconcile CSV and JSON manifest records |
| Four annotations with class ID 4 | Verify the authoritative class mapping |
| Low D20 annotation count | Review class representation and model performance |
| Unverified dataset rights | Confirm licence and redistribution permission |
| Unreconciled split information | Verify source and prepared split assignments |
| Unknown near-duplicate risk | Conduct perceptual-hash or visual similarity checks |
| Limited source coverage | Document geographic and environmental limitations |
| Potential sensitive information | Review images before public release |

## 9. Impact on Project Requirements

The data quality assessment provides evidence about the prepared dataset, but it does not establish that the trained model meets its performance requirements.

| Requirement | Target | Topic 4 evidence status |
|---|---|---|
| NFR1 – mAP@0.5 | At least 70% | Not assessed by data validation |
| NFR2 – Precision and recall | Both at least 65% | Not assessed by data validation |
| NFR3 – Inference time | At most 2 seconds | Not assessed by data validation |
| RAI1 – Recall | At least 65% | Requires model evaluation |
| RAI2 – Confidence display | 100% of detections | Requires application testing |
| RAI3 – Limitations and class reporting | Document all four classes and limitations | Documented in project report |
| RAI4 – Unauthorised external transmissions | 0 | Requires application/network testing |
| RAI5 – Human-review notice | 100% of result views | Requires application testing |

## 10. Quality-Gate Decision

**Quality-gate decision: [FILL IN FROM THE VERIFIED WEEK 4 QUALITY-GATE RESULT].**

The decision should reflect the unresolved manifest differences, class ID 4 mapping, split reconciliation and dataset rights status.

No final approval should be claimed until the required verification has been completed.

## 11. Conclusion

Topic 4 assessed image readability, annotation formatting, class distribution, manifest consistency, duplicate detection, data coverage and responsible data practices.

The inspected visual inventory showed that all 100 prepared images and corresponding label files were readable. No malformed annotation lines or invalid coordinate lines were identified in the extracted results.

However, manifest differences, four annotations outside the current class mapping, unverified dataset rights and unresolved split information remain important issues.

These findings provide a basis for improving dataset reliability and governance before model training and evaluation.

The system remains a decision-support tool that requires human oversight.