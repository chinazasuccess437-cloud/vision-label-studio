# Annotation Geometry and Export Formats

## Coordinate convention
For an image of width W and height H, use a top-left origin: x increases rightward and y increases downward. A pixel box is represented by x_min, y_min, x_max, y_max with:
- box width = x_max - x_min
- box height = y_max - y_min
- centre x = (x_min + x_max)/2
- centre y = (y_min + y_max)/2

Require positive width and height and bounds inside the image. Define whether right/bottom edges are exclusive or inclusive and use that convention consistently.

## YOLO normalized box
YOLO detection rows commonly use:
class_id x_center y_center width height
where x_center and width are divided by image width W, and y_center and height are divided by image height H. Values are normalized to [0,1] for valid in-image boxes. Class IDs are zero-based and must match the dataset's class-name order.

Conversion from pixel corners:
x_c=(x_min+x_max)/(2W)
y_c=(y_min+y_max)/(2H)
w=(x_max-x_min)/W
h=(y_max-y_min)/H

## COCO detection format
COCO annotations typically store a pixel bounding box as [x_min,y_min,width,height], an annotation ID, image ID, category ID, and optionally area, iscrowd, segmentation, and other fields. COCO category IDs are identifiers and should not be assumed to be contiguous or zero-based. The categories array maps IDs to names.

## Dataset integrity
- Every annotation references an existing image ID.
- Every category ID exists in categories.
- Every image has valid width and height.
- Every box is finite, positive-area and within image bounds.
- IDs are unique within their respective collections.
- File names and image dimensions correspond to the actual source image.
- Empty-label images must be represented consistently, not silently dropped.

## Common conversion errors
- Using normalized values in a pixel-coordinate format.
- Swapping width and height.
- Mixing x/y centre with top-left coordinates.
- Shifting class IDs between exports.
- Forgetting to transform boxes after crop, resize, or flip.
