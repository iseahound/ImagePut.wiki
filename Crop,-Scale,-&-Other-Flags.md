## Format

The format for passing flags is to use an object. Specify `image` as the type to cover all possible inputs. 

    ImagePutWindow({image: "cats.jpg", scale: 2})

## Crop

Create an array with 4 members. The crop array is [x, y, w, h] when all values are positive. 

    ImagePutWindow({image: 0, crop: [100, 100, 250, 250]})

Any negative values are interpreted as "from the edge". For example, a width of -10 crops 10 pixels from the right of the image. 

    ImagePutWindow({image: 0, crop: [-10, -10, -10, -10]})

If any of these values are percentages, they should be entered as strings. The following code crops 10% from the edge. 

    ImagePutWindow({image: 0, crop: ["-10%", "-10%", "-10%", "-10%"]})

## Scale

The scaling algorithm uses GDI+ HighQualityBicubic. This can be a real number starting from zero. 

    ImagePutWindow({image: 0, scale: 2.5}) ; Scale by a factor of 2.5x. 

To scale to a specific width and height, use a 2-member array. 

    ImagePutWindow({image: 0, scale: [640, 480]}) ; Resize to 640 x 480. 

To calculate a missing edge, use a size array and replace one of the parameters with any string. This keeps the original aspect ratio. 

    ImagePutWindow({image: 0, scale: ["", 480]}) ; Resize to a height of 480.

## ForceDecodeImagePixels

Defaults to false. This value can be set globally. If this value is true, then the image will be decompressed into pixels, from the input file format, and then recompressed if required. Because there are two compression steps, by default ImagePut will attempt to send the file as-is. The benefits of enabling this flag is to validate that only images are being sent. Disabling this flag may cause a 10-50x slowdown for some functions. 

## ForcePushImageToMemory

Defaults to false. This value can be set globally. If this value is true, then the image will be loaded into memory. This is generally useful if your return type is a pointer to a bitmap, as it will ask that the image data be copied immediately. Enabling this flag may increase peak memory usage, but not significantly (unless bitmap pointers are being kept). 