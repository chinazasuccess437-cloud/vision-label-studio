# Dataset Design, Annotation Quality and Augmentation

## Dataset splits
Separate training, validation and test images before model development. Avoid near-duplicate images, frames from the same video, or images of the same physical object leaking across splits. Group by source, session, device, person, or object when that is the true unit of independence. Keep the test set untouched until final evaluation.

## Class balance
Count images and object instances per class. Image-level frequency and instance-level frequency are different. Rare classes may require targeted collection or class-aware sampling. Oversampling duplicates does not create new visual diversity; synthetic augmentation should be reviewed for label validity.

## Annotation policy
Create a written label taxonomy:
- Define each class and provide positive/negative examples.
- Define object boundaries (visible extent vs estimated full extent).
- Specify treatment of occlusion, truncation, tiny objects, reflections and ambiguous cases.
- Define when to use ignore/crowd regions or abstain.
- Keep category names and IDs stable.

## Quality assurance
Use a review pass on a sample of annotations, plus targeted review of rare and ambiguous classes. Measure agreement with IoU for boxes or suitable mask overlap for segmentation. Disagreements often reveal unclear label definitions rather than careless annotators. Track reviewer, timestamp, schema version and correction history where appropriate.

## Augmentation
Photometric transformations (brightness, contrast, color jitter, blur) alter pixel appearance but not box geometry. Geometric transforms (flip, crop, resize, rotate) must transform labels consistently. Horizontal flips can be invalid when left/right orientation is semantically important. Crops may remove objects; clipping boxes must preserve positive area and follow the annotation policy.

## Data governance
Check image rights, consent, privacy, retention, sensitive content, and license restrictions before collecting or sharing datasets. Strip unnecessary metadata when appropriate. Do not publish private images in public training datasets.
