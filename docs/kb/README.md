# Vision Label Studio Knowledge Base

Modular computer-vision reference material for image annotation, dataset preparation, and future model-assisted workflows.

## Scope boundary
The current application is an annotation tool: it lets users upload images, draw labelled bounding boxes, validate annotations, and export formats including COCO and normalized YOLO. This knowledge base does not mean the app already performs object detection, segmentation, inference, or model training. Those capabilities require separate implementation and tests.

## Retrieval contract
Use the index to select only relevant topics. Treat the image and user-created annotations as the source of truth. Never infer object identity, hidden defects, or labels from this reference. Keep category IDs stable across a dataset. Distinguish pixel coordinates from normalized coordinates.

## Documents
- `00-index.md`
- `01-computer-vision-tasks-and-detection.md`
- `02-annotation-geometry-and-formats.md`
- `03-dataset-design-quality-and-augmentation.md`
- `04-training-inference-and-evaluation.md`
- `05-workflow-checklists-and-terminology.md`
- `references.md`
