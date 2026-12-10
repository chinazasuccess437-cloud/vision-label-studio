# Vision Label Studio

A browser-based computer-vision annotation and pretrained object-detection workspace.

## Image workflow
- Loads local images in the browser.
- Runs a pretrained COCO-SSD Lite MobileNet detector directly in the browser using TensorFlow.js on the CPU.
- Converts model detections into normalized bounding boxes and class labels that can be reviewed and edited.
- Exposes a configurable confidence threshold (10–90%) so users can filter lower-confidence predictions before accepting them.
- Records inference latency, total predictions, accepted/rejected counts, mean raw confidence, model variant, runtime backend and per-annotation provenance/confidence in the native JSON report.
- Distinguishes model-generated boxes from manually drawn boxes in the annotation list and export.
- Supports manual box drawing, custom classes and undo.
- Checks annotation bounds, high-overlap pairs using intersection-over-union (IoU), and very small boxes.
- Exports native annotation JSON, COCO detection JSON and YOLO-format detection labels.

## Model and evaluation limits
The detector is pretrained; this repository does not train or fine-tune the model. The first detection run requires an internet connection to retrieve the model weights. Inference runs in the user's browser on the CPU; no image upload to an application server is required. COCO-SSD is a general object detector, so it may not recognize specialist defects or unusual components. The confidence threshold is a filtering control, not a calibration guarantee; confidence scores are not a substitute for human verification. Inference latency is measured in the browser and varies by device, image size, browser and model-loading state. The native JSON report records the selected threshold and run summary so an exported annotation set can be traced to its detector settings. YOLO export is label-format export, not YOLO model inference or training. Segmentation masks are not generated.

## Development
`npm install` · `npm run dev` · `npm run build`

