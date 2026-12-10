# Vision Label Studio Index

| Question / topic | Document |
|---|---|
| Classification vs detection vs segmentation | [CV tasks](01-computer-vision-tasks-and-detection.md) |
| Bounding boxes, image coordinates, normalization | [Geometry and formats](02-annotation-geometry-and-formats.md) |
| YOLO labels, COCO JSON, category IDs | [Geometry and formats](02-annotation-geometry-and-formats.md) |
| Dataset splits, class imbalance, quality assurance | [Dataset design](03-dataset-design-quality-and-augmentation.md) |
| Augmentation and transformed labels | [Dataset design](03-dataset-design-quality-and-augmentation.md) |
| Training vs inference, pretrained models, transfer learning | [Training and evaluation](04-training-inference-and-evaluation.md) |
| IoU, precision, recall, AP and mAP | [Training and evaluation](04-training-inference-and-evaluation.md) |
| Annotation workflow, review checklist, terms | [Workflow and terminology](05-workflow-checklists-and-terminology.md) |

## Non-negotiable data rules
- Keep the original image dimensions and coordinate convention.
- Validate every box: x_min < x_max, y_min < y_max, and bounds within the image.
- Use one stable class-to-ID mapping for all exports in a dataset.
- Do not report model detection metrics when no model predictions and ground truth have been evaluated.
