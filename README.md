# Vision Label Studio

A browser-based computer-vision annotation and pretrained object-detection workspace.

## Image workflow
- Loads local images in the browser.
- Runs a pretrained COCO-SSD Lite MobileNet detector directly in the browser using TensorFlow.js on the CPU.
- Converts model detections into normalized bounding boxes and class labels that can be reviewed and edited.
- Supports manual box drawing, custom classes and undo.
- Checks annotation bounds, high-overlap pairs using intersection-over-union (IoU), and very small boxes.
- Exports native annotation JSON, COCO detection JSON and YOLO-format detection labels.

## Model and evaluation limits
The detector is pretrained; this repository does not train or fine-tune the model. The first detection run requires an internet connection to retrieve the model weights. Inference runs in the user's browser on the CPU; no image upload to an application server is required. COCO-SSD is a general object detector, so it may not recognize specialist defects or unusual components. Confidence scores are not a substitute for human verification. YOLO export is label-format export, not YOLO model inference or training. Segmentation masks are not generated.

## Development
`npm install` · `npm run dev` · `npm run build`

## Knowledge base
The modular technical reference is maintained in [`docs/kb/`](docs/kb/README.md). Start with [`docs/kb/00-index.md`](docs/kb/00-index.md).
