# Case Study: Dermatologist Decision Support System for Melanoma Scan

## Project Summary

This project is a real-world decision-support concept for dermatology workflows. It helps review skin lesion images by combining computer-vision model output with structured clinical evaluation questions.

The system was designed for dermatologist-assisted triage. It does not diagnose melanoma by itself. Instead, it organizes the image-model signal, clinical risk context, and preprocessing artifacts into a transparent review panel.

## Problem

Dermatology teams often need to evaluate suspicious lesions across inconsistent image conditions. A practical review tool needs to:

- standardize case intake
- preserve reviewable image artifacts
- surface high-risk signals quickly
- avoid hiding clinical context behind a black-box model score
- support auditability and clinician oversight

The challenge was not only to run a model. The system needed to make model output clinically usable by pairing it with context, rationale, and clear warnings.

## Objectives

The project focused on five objectives:

1. Build a dermatologist-facing scan review workflow.
2. Use a high-recall image model so suspicious lesions are not easily missed.
3. Add clinical evaluation questions based on common melanoma warning signs.
4. Provide optional image-based diameter measurement with calibration controls.
5. Keep the final output transparent, reviewable, and suitable for human decision support.

## Solution

The system uses a single high-recall melanoma image model and a structured clinical questionnaire. A weighted final risk index combines both signals.

High-level workflow:

1. User uploads a lesion image.
2. Raw camera image is preprocessed if needed.
3. Hair removal and lesion ROI extraction prepare the classifier input.
4. The melanoma classifier produces a model confidence score.
5. The user answers clinical evaluation questions.
6. The app calculates a clinical risk index.
7. The app combines model and clinical scores.
8. The dermatologist reviews the recommendation, rationale, and image artifacts.

## Clinical Decision-Support Design

The questionnaire includes clinically relevant warning-sign context:

- asymmetry
- irregular border
- uneven color
- diameter greater than 6 mm
- recent evolution
- bleeding, itching, pain, or tenderness
- lesion that looks different from other moles
- new lesion after age 30
- prior skin cancer
- family history of melanoma
- immunosuppression
- many or atypical moles
- history of blistering sunburns
- high UV or tanning bed exposure

Each positive answer contributes weighted points. The raw clinical score is converted into a normalized clinical risk index.

Important distinction:

- Model confidence is an uncalibrated model output.
- Clinical risk index is a questionnaire-derived risk index.
- Combined risk index is a triage score, not a diagnosis.

## Image Processing Workflow

The system supports raw camera images and classifier-ready lesion ROI images.

For raw images, preprocessing includes:

- hair detection
- Telea inpainting for hair removal
- U-Net lesion segmentation
- lesion ROI extraction
- classifier-ready crop generation
- visual artifacts for review

Review artifacts include:

- raw uploaded image
- hair mask
- hair-removed image
- lesion mask
- lesion overlay
- classifier ROI crop

This makes the preprocessing step inspectable instead of invisible.

## Optional Diameter Measurement

The app includes experimental image-based lesion diameter estimation.

The feature is optional because accurate physical measurement depends on camera calibration. The app exposes reference parameters that can be tuned for a specific camera setup:

- reference mm per pixel
- reference camera-to-skin distance
- current camera-to-skin distance
- camera angle from perpendicular
- lesion contrast threshold

The measurement can optionally contribute to the `diameter > 6 mm` clinical signal. The app records whether the estimate was used in the clinical score.

## Output

The system produces:

- triage decision
- model confidence
- clinical risk index
- clinical score
- combined risk index
- final threshold
- recommended action
- rationale
- preprocessing review artifacts
- raw decision data for audit/debug review

Example decision categories:

- `benign_likely`
- `melanoma_suspected`
- `urgent_review`

## Safety Framing

The system is explicitly framed as clinical decision support.

It does not:

- replace dermatologist judgment
- provide a standalone diagnosis
- claim calibrated patient-specific melanoma probability
- publish patient data or medical images

It does:

- surface suspicious cases for review
- preserve rationale and artifacts
- make clinical question weighting transparent
- allow model and clinical thresholds to be tuned later

## Outcome

The final system demonstrates a practical decision-support workflow that goes beyond simple model inference. It shows how a clinical AI tool can combine image analysis, user-provided clinical context, preprocessing quality review, and explainable triage output.

The result is portfolio-ready evidence of applied AI engineering in a healthcare-adjacent workflow, with appropriate safety boundaries and documentation.
