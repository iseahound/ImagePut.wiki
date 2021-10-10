## Image

If you don't know what the input type is, but want to use some of the flags below, you can specify ```image``` as the type. For example, ```ImagePutWindow({image: a_variable, scale: 2})``` allows you to scale the image without declaring a specific type. 

## Crop

Create an array with 4 members. This is normally [x, y, w, h] when all values are positive. Any negative values are interpreted as "from the edge". A width of -10 crops 10 pixels from the right of the image. If any of these values are percentages, they should be entered as strings. For example, ["-10%", "-10%", "-10%", "-10%"] would be cropping 10% from every edge. 

## Scale

This is a real number starting from zero. This uses GDI+ HighQualityBicubic. 

## ForceDecodeImagePixels

Defaults to false. This value can be set globally. If this value is true, then the image will be decompressed into pixels, from the input file format, and then recompressed if required. Because there are two compression steps, by default ImagePut will attempt to send the file as-is. The benefits of enabling this flag is to validate that only images are being sent. Disabling this flag may cause a 10-50x slowdown for some functions. 

## ForcePushImageToMemory

Defaults to false. This value can be set globally. If this value is true, then the image will be loaded into memory. This is generally useful if your return type is a pointer to a bitmap, as it will ask that the image data be copied immediately. Enabling this flag may increase peak memory usage, but not significantly (unless bitmap pointers are being kept). 