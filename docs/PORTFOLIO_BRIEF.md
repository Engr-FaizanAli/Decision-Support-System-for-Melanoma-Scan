# Portfolio Brief

## Title

Decision Support System for Melanoma Scan

## One-Line Summary

Built a dermatologist-facing decision-support workflow that combines high-recall image analysis, structured clinical evaluation, optional diameter estimation, and reviewable preprocessing artifacts for melanoma triage.

## Role

AI/ML application engineer and system designer.

## Responsibilities

- Designed the end-to-end decision-support workflow.
- Integrated image preprocessing and model inference into a review application.
- Created clinical questionnaire scoring and weighted decision logic.
- Designed the Streamlit interface for practical case review.
- Added technical and user-facing documentation.
- Added safeguards around score interpretation and diagnostic limitations.

## Technical Highlights

- High-recall melanoma model workflow
- U-Net lesion segmentation
- Hair removal and inpainting
- ROI extraction for classifier input
- Structured clinical questionnaire
- Weighted risk-index output
- Optional camera-calibrated diameter measurement
- Reviewable preprocessing artifacts
- Audit-friendly result schema

## Product Highlights

- Built for dermatologist review rather than autonomous diagnosis.
- Explains model score, clinical risk index, and final threshold.
- Allows clinical context to influence triage.
- Preserves image-processing artifacts for trust and debugging.
- Separates raw-camera input from classifier-ready ROI input.

## Safety And Compliance Mindset

The case study deliberately avoids overclaiming. It frames the system as decision support and highlights the need for:

- clinical validation
- threshold calibration
- secure PHI handling
- clinician oversight
- audit logging

## Why This Project Matters

Many AI demos stop at model prediction. This project shows the surrounding workflow needed for practical clinical review: preprocessing, context capture, interpretability, auditability, and human decision support.

## Public Repository Scope

The public repository contains portfolio documentation only. It excludes implementation code, model files, medical images, patient data, and deployment secrets.
