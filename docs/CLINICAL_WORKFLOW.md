# Clinical Workflow

## Intended User

The intended user is a dermatologist or trained clinical reviewer using the tool as decision support during lesion image review.

## Workflow

1. Open the review app.
2. Enter case metadata.
3. Upload a lesion image.
4. Select whether the image is raw camera input or already preprocessed.
5. Optionally enable diameter estimation.
6. Complete the clinical questionnaire.
7. Run assessment.
8. Review the model confidence, clinical risk index, combined risk index, recommendation, and artifacts.

## Result Interpretation

### Model Confidence

The melanoma model confidence is the image classifier output for the melanoma class. It is not a confirmed diagnosis and is not presented as a calibrated patient-specific probability.

### Clinical Risk Index

The clinical risk index is derived from questionnaire answers. It normalizes the weighted clinical score onto a 0 to 1 scale.

### Clinical Score

The clinical score is the raw weighted point total from selected clinical findings.

### Model Recall

Recall is a dataset-level model evaluation metric. It describes how many known melanoma cases were detected at a chosen threshold during evaluation. It is not an individual patient score.

### Combined Risk Index

The combined risk index is a weighted decision-support score that blends the model and clinical signals.

### Final Threshold

The final threshold is the combined-risk cutoff used as one route to melanoma-suspected triage.

## Diameter Measurement

Diameter measurement is optional and experimental. It is useful only when camera setup and physical scale are controlled.

The tool allows reference calibration using:

- millimeters per pixel
- reference distance
- current distance
- camera angle
- contrast threshold

The estimate should be treated as a workflow aid, not a replacement for physical measurement.

## Clinical Safety Notes

The system is not designed to rule out melanoma by itself.

Dermatologist judgment remains central, especially when:

- image quality is poor
- lesion border is unclear
- preprocessing artifacts look incorrect
- clinical signs contradict model output
- patient history indicates elevated risk

## Limitations

- Model confidence is uncalibrated.
- Clinical weights are development defaults.
- Diameter measurement requires calibration.
- Segmentation can fail on unusual images.
- Hair removal can alter visual details if misapplied.
- Clinical validation is required before production use.
