# Vision Label Studio

A browser-based computer-vision annotation workspace for creating axis-aligned object-detection datasets.

## Annotation workflow
- Loads local images in the browser; image content is not uploaded.
- Draws normalized bounding boxes and assigns custom object classes.
- Validates class labels, positive box dimensions and normalized image bounds before export.
- Exports native annotation JSON, COCO detection JSON and YOLO-format detection labels with class mappings and image dimensions.
- Supports undo and per-class annotation counts.

## Computer-vision scope
This project implements human-in-the-loop dataset annotation and format preparation. It does **not** currently run an image-classification or object-detection model, automatically label images, train a detector, or generate segmentation masks. YOLO export is a label-format export, not YOLO model inference or training.

## Data quality and limitations
Bounding boxes are axis-aligned. The current workflow is single-image focused; a production dataset manager would also need multi-image manifests, split management, duplicate/leakage checks, and dataset-level evaluation. Review exported labels before training.

## Development
`npm install` · `npm run dev` · `npm run build`

## Knowledge base
The modular technical reference is maintained in [`docs/kb/`](docs/kb/README.md). Start with [`docs/kb/00-index.md`](docs/kb/00-index.md).
