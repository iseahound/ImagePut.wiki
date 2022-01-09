## Passing Custom Flags

Step 1. Use an object. Specify `image` as the type to cover all possible inputs. 

    ImagePutWindow({image: "cats.jpg", scale: 2})

Step 2. Done!

## Crop

Create an array with 4 members. The crop array is [x, y, w, h] when all values are positive. 

    ImagePutWindow({image: 0, crop: [100, 100, 250, 250]})

Any negative values are interpreted as "from the edge". For example, a width of -10 crops 10 pixels from the right of the image. 

    ImagePutWindow({image: 0, crop: [-10, -10, -10, -10]})

If any of these values are percentages, they should be entered as strings. The following code crops 10% from the edge. 

    ImagePutWindow({image: 0, crop: ["-10%", "-10%", "-10%", "-10%"]})

Erroneous values that are out of bounds will be substituted with default values. For example, if you want to crop all files in a folder to 500 x 500 pixels, and one of your inputs is an image of the size 200 x 300, that file will not be cropped.

## Scale

The scaling algorithm uses GDI+ HighQualityBicubic. This can be a real number starting from zero. 

    ImagePutWindow({image: 0, scale: 2.5}) ; Scale by a factor of 2.5x. 

To scale to a specific width and height, use a 2-member array. Width and height must be integer values.

    ImagePutWindow({image: 0, scale: [640, 480]}) ; Resize to 640 x 480. 

To calculate a missing edge, use a size array and replace one of the parameters with any string. This keeps the original aspect ratio. 

    ImagePutWindow({image: 0, scale: ["", 480]}) ; Resize to a height of 480.

## Decode

Forces the image to be converted into a bitmap during processing. This ensures the image will be decompressed into pixels. This prevents the default behavior of attempting to send the file as-is. The benefit of enabling this flag is to ensure that only images with valid pixel data are being sent. Setting this flag to true may cause an extreme 10-50x slowdown for some conversions, in exchange for increased security. Defaults to false.

    ; Set default behavior.
    ImagePut.decode := false

    ; Override default behavior.
    ImagePutWindow({image: "cats.jpg", decode: true})

## Validate

Forces the image to be loaded into memory. This is generally useful if your return type is a pointer to a GDI+ bitmap, as it will ask that the image data be copied immediately, instead of returning a reference to the image data. Enabling this flag may increase peak memory usage. If you are referencing the returned bitmap, you should enable this flag, as using a reference to a reference may cause undefined behavior. Defaults to false.

    ; Set default behavior.
    ImagePut.validate := false

    ; Override default behavior.
    ImagePutWindow({image: "cats.jpg", validate: true})