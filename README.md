# Decision Support System for Melanoma Scan

Portfolio case study for a dermatologist-facing melanoma scan decision-support system.

This repository intentionally contains a case study only. It does not include production source code, model weights, patient images, training data, or deployment secrets.

## Overview

The project demonstrates a clinical decision-support workflow for melanoma triage. It combines a high-recall image model with structured clinical evaluation questions and optional image-based diameter estimation. The goal is to support dermatologist review, not replace clinical judgment.

The system was designed around a practical clinical need: suspicious lesion images often require rapid review, consistent documentation, and transparent rationale. The application helps organize those signals into a single review workflow.

## Case Study

Read the full case study:

- [Case Study](docs/CASE_STUDY.md)
- [Architecture](docs/ARCHITECTURE.md)
- [Clinical Workflow](docs/CLINICAL_WORKFLOW.md)
- [Portfolio Brief](docs/PORTFOLIO_BRIEF.md)

## What Was Built

- Streamlit clinical review interface
- High-recall melanoma image model workflow
- Raw image preprocessing pipeline
- Hair removal and lesion ROI extraction
- Structured clinical questionnaire
- Weighted risk-index calculation
- Optional camera-calibrated diameter estimation
- Audit-friendly review artifacts
- Documentation for clinician-facing usage and technical maintenance

## Key Design Principle

The system is framed as decision support. It does not provide a standalone diagnosis. It produces review recommendations and supporting rationale that should be interpreted by a qualified dermatologist.

## Technology Snapshot

- Python
- Streamlit
- LangChain-style orchestration
- PyTorch model integration
- ResNet50 image classifier
- U-Net lesion segmentation
- OpenCV image preprocessing
- Pydantic data contracts

## Privacy And Safety

This public case-study repository excludes:

- application implementation code
- model checkpoints
- patient data
- lesion images
- generated runtime artifacts
- credentials or deployment configuration

The published material focuses on product thinking, architecture, workflow, and clinical-safety considerations.
