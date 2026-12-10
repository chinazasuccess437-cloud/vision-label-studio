# Training, Inference and Detection Evaluation

## Training versus inference
Training updates model parameters using labelled examples and an optimization objective. Inference runs a fixed trained model on new images to produce predictions. Annotation creates or corrects ground-truth labels; it is not itself model training. A pretrained model can be used for inference without training a new detector, subject to model license, runtime, hardware and privacy constraints.

## Transfer learning
Transfer learning starts from weights learned on a source task/dataset and adapts some or all parameters to a target dataset. It can reduce data and compute requirements, but it still requires representative labelled data, a compatible architecture, careful split hygiene, and validation. Freezing a backbone reduces trainable parameters but may limit adaptation.

## Intersection over Union
For predicted box B_p and ground-truth box B_g:
IoU = area(B_p ∩ B_g) / area(B_p ∪ B_g).
IoU ranges from 0 to 1. It measures overlap, not semantic correctness by itself. Boxes must use the same coordinate space.

## Precision and recall
At a selected confidence and matching threshold:
Precision = TP/(TP+FP)
Recall = TP/(TP+FN)
A true positive requires a class match and sufficient IoU with an unmatched ground-truth instance under the evaluation protocol. One ground-truth object should not be counted as multiple true positives.

## Average precision and mAP
Average Precision summarizes the precision-recall curve for a class. Mean Average Precision averages AP across classes and, in some protocols, across IoU thresholds. Always state the protocol (for example, AP at IoU 0.50 versus COCO-style averaging across IoU 0.50:0.95), class averaging, and whether difficult/crowd objects are handled specially.

## Model selection and reporting
Report dataset source, split strategy, class mapping, image resolution, model and weight provenance, preprocessing, confidence/NMS thresholds, evaluation protocol and per-class metrics. Do not compare mAP values from different protocols as if they were identical.

## Current product boundary
Vision Label Studio currently creates and exports annotations. The knowledge base prepares users and developers for model integration but does not claim inference or training is implemented.
