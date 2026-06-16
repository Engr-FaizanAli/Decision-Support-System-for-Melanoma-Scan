# Architecture

## System View

```mermaid
flowchart TD
    A[Lesion image upload] --> B{Input type}
    B -->|Raw camera image| C[Hair removal]
    C --> D[U-Net lesion segmentation]
    D --> E[ROI extraction]
    B -->|Preprocessed ROI| E2[Bypass preprocessing]
    E --> F[High-recall melanoma classifier]
    E2 --> F
    G[Clinical questionnaire] --> H[Clinical risk index]
    F --> I[Weighted decision layer]
    H --> I
    J[Optional diameter estimate] --> G
    I --> K[Triage recommendation]
    I --> L[Review artifacts and audit data]
```

## Components

### Streamlit Review App

The Streamlit interface provides a practical review workflow for dermatology users:

- case metadata
- image upload
- input type selection
- clinical questionnaire
- optional diameter measurement
- result panel
- preprocessing artifact review
- raw decision JSON

### Orchestration Layer

The orchestration layer coordinates the workflow:

- preprocess image when needed
- call classifier model
- evaluate clinical questionnaire
- combine model and clinical signals
- produce typed result output

### Image Preprocessing

Raw camera images pass through:

- hair detection
- Telea inpainting
- lesion segmentation
- ROI crop extraction

The classifier receives a lesion-centered ROI crop rather than an arbitrary raw image.

### Model Inference

The image model is a high-recall ResNet50-based classifier trained for melanoma screening. The operating threshold is selected to favor sensitivity.

The model output is presented as model confidence, not as a diagnosis.

### Clinical Evaluation

Clinical questions add context that image-only models cannot capture, such as:

- lesion evolution
- symptoms
- patient history
- family history
- exposure risk

The clinical risk index is calculated from weighted positive answers.

### Decision Layer

The system combines:

- model confidence
- clinical risk index
- raw clinical escalation threshold

The combined output determines whether a case is marked likely benign, melanoma suspected, or urgent review.

## Reviewability

The system was designed so that the user can inspect:

- original image
- preprocessed image
- segmentation overlay
- classifier ROI
- clinical answers
- raw score components
- final recommendation

This is important for trust, debugging, and clinical workflow review.

## Deployment Considerations

For production use, the following would be required:

- clinical validation
- model calibration
- threshold tuning
- data governance
- access control
- audit logging
- PHI-safe storage
- secure deployment environment
- dermatologist review and approval

This case study demonstrates the engineering and workflow design, not a certified medical device.
