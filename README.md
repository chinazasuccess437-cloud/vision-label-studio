# Vision Label Studio

A browser-based image annotation workspace for creating normalized bounding-box labels.

## Annotation workflow
- Loads a local image in the browser.
- Draws and edits axis-aligned bounding boxes.
- Supports custom object classes and per-class annotation counts.
- Validates non-empty labels, positive box dimensions and normalized bounds.
- Exports image dimensions, normalized coordinates, class counts and validation metadata as JSON.

## Coordinate contract
Coordinates are normalized to the range 0–1 relative to the displayed image. The exported metadata includes the source image's natural pixel dimensions when available.

## Privacy and limitations
Images remain in the browser; no image recognition model or automatic labeling service is connected. Annotations are human-created labels. This tool does not yet export COCO or YOLO datasets.

## Development
`npm install` · `npm run dev` · `npm run build`
