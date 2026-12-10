# Computer Vision Tasks and Object Detection

## Image classification
Classification assigns one or more labels to an entire image. Single-label classification assumes one mutually exclusive class; multi-label classification allows multiple independent labels. Classification does not identify where an object appears.

## Object detection
Object detection predicts object instances, usually as class labels plus bounding boxes and confidence scores. Each prediction is a tuple such as (class, confidence, x_min, y_min, x_max, y_max). Non-maximum suppression (NMS) is commonly used to remove highly overlapping duplicate predictions for the same class, based on an IoU threshold.

## Image segmentation
- Semantic segmentation assigns a class to each pixel but does not distinguish separate instances of the same class.
- Instance segmentation produces a separate mask for each object instance.
- Panoptic segmentation combines semantic and instance-level understanding.

These tasks need different annotation formats and model heads. A bounding-box tool is not automatically a segmentation tool.

## Detection pipeline concepts
A typical detector pipeline includes image preprocessing, model inference, decoding model outputs, confidence filtering, NMS, coordinate rescaling to the original image, and display. The application must document image resizing/letterboxing and reverse the transform correctly so boxes align with the original image.

## Confidence and thresholds
A confidence score is a model output, not a guarantee that the class is correct. Raising a confidence threshold usually reduces low-confidence detections but may miss valid objects. NMS IoU threshold controls suppression of overlapping predictions; it is distinct from the IoU used to score predictions against ground truth.

## Limitations
Small, occluded, blurry, unusual, or out-of-distribution objects can be missed or misclassified. Models can reflect dataset bias. A detector should support human review, not silently replace it in consequential settings.
