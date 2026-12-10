# Vision Label Studio

A browser-based image annotation workspace for axis-aligned object detection boxes.

## Annotation workflow
- Loads a local image in the browser.
- Draws bounding boxes and assigns custom object classes.
- Stores coordinates normalized to 0–1.
- Validates labels, positive dimensions and normalized bounds before export.
- Exports a descriptive native JSON format or COCO object-detection JSON with pixel-space boxes, categories, image dimensions and annotation areas.

## Privacy and limitations
Images remain in the browser; no image recognition model or automatic labeling service is connected. Annotations are human-created. COCO export targets bounding-box detection; segmentation masks are not generated. YOLO export is not currently included.

## Development
`npm install` · `npm run dev` · `npm run build`

## Knowledge base
The modular technical reference is maintained in [`docs/kb/`](docs/kb/README.md). Start with the index at [`docs/kb/00-index.md`](docs/kb/00-index.md).
