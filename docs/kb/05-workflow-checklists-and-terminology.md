# Workflow Checklists and Terminology

## Annotation workflow
1. Load the original image and retain its dimensions.
2. Select a class from the controlled taxonomy.
3. Draw a tight box around the object according to the label policy.
4. Review boundaries, class and occlusion/truncation handling.
5. Validate coordinate bounds and positive area.
6. Review class counts and ambiguous cases.
7. Export and validate YOLO/COCO output against the original images.
8. Preserve the class mapping and dataset version with the export.

## Pre-export checklist
- [ ] Image dimensions are correct.
- [ ] Every box is finite, positive-area and in bounds.
- [ ] Class IDs map to the correct names.
- [ ] Exported labels parse successfully.
- [ ] Empty images are handled consistently.
- [ ] No duplicate or orphan IDs exist.
- [ ] A sample export has been visually round-tripped.

## Glossary
- **Bounding box:** rectangle localizing an object.
- **Class ID:** stable numeric identifier mapped to a class name.
- **Ground truth:** reference annotation used for evaluation.
- **IoU:** overlap ratio between two regions.
- **NMS:** non-maximum suppression for duplicate detections.
- **Inference:** running a fixed model to produce predictions.
- **Transfer learning:** adapting a model initialized from prior training.
- **AP / mAP:** average precision per class / mean across classes or thresholds.
- **Occlusion:** part of an object is hidden by another object.
- **Truncation:** object extends beyond image boundaries.
