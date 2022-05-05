Use ImagePutBuffer to create a pixel buffer.

    ; Capture the screen.
    pic := ImagePutBuffer(0)

Display the image and move the cursor to the found pixel.

    xy := pic.PixelSearch(0x1235FF)
    ImageShow(pic)
    MouseMove xy[1], xy[2]

Imagesearch Example

    xy := pic.ImageSearch("test_image.png")
    ImageShow(pic)
    MouseMove xy[1], xy[2]

If you need to run image search multiple times, create a buffer for the second image so it will be faster.

    test_image := ImagePutBuffer("test_image.png")
    xy := pic.ImageSearch(test_image)
    ImageShow(pic)
    MouseMove xy[1], xy[2]
