## Buffers

Use ImagePutBuffer to create a pixel buffer.
    
    pic := ImagePutBuffer(0) ; Screen Capture.
    pic := ImagePutBuffer("A") ; Window Capture.
    pic := ImagePutBuffer("cats.jpg") ; Open a file.

#### [Getter and Setter](https://github.com/iseahound/ImagePut/wiki/PixelSearch-and-ImageSearch#pixelgetcolor--pixelsetcolor)
* Get pixel: `pic[x, y]` Returns the ARGB value of the pixel. 
* Set pixel: `pic[x, y] := 0x00FF00` (RGB values are converted to ARGB)

#### Properties

* width, height - Get the width and height of the image.
* ptr - The pointer to the byte array holding the image.
* size - The size of the byte array.
* pBitmap - A GDI+ Bitmap reference to the byte array.

#### Basic Methods
* crop(x, y, w, h) - Copies the cropped image into a new BitmapBuffer.
* show(window_border, title, pos, style, styleEx, parent) - Shows the image on screen. To display window borders, use `show(1)`. For other parameters, see [ImageShow](https://github.com/iseahound/ImagePut/wiki/Input-Types-&-Output-Functions#imageputwindowimage-title-pos-style-styleex-parent).

#### Advanced Methods
* [PixelSearch](https://github.com/iseahound/ImagePut/wiki/PixelSearch-and-ImageSearch#pixelsearch)
* [ImageSearch](https://github.com/iseahound/ImagePut/wiki/PixelSearch-and-ImageSearch#imagesearch)
* Colorkey(color, replacement) - Replaces one **ARGB** color with another **ARGB** color.
* SetAlpha(alpha) - Sets the alpha channel of the entire image.
* Transcolor(color, alpha) - Changes the alpha of a single RGB color. All pixels with the same RGB value and different alpha values will have their transparency changed to a single alpha value. 

## PixelGetColor / PixelSetColor

    ; Returns the color of the pixel.
    pic := ImagePutBuffer("https://picsum.photos/300/300")
    pic.show()
    MsgBox % pic[0, 0] ; Top Left pixel
    MsgBox % pic[100, 100]

## PixelSearch

    ; Display the image and move the cursor to the found pixel.
    pic := ImagePutBuffer(0)
    xy := pic.PixelSearch(0x1235FF)
    ImageShow(pic)
    MouseMove xy[1], xy[2]

    ; Using variation.
    xy := pic.PixelSearch2(0x1235FF, 3) ; variation of 3. 
    ImageShow(pic)
    MouseMove xy[1], xy[2]

## ImageSearch

    pic := ImagePutBuffer(0)
    xy := pic.ImageSearch("test_image.png")
    ImageShow(pic)
    MouseMove xy[1], xy[2]

If you need to run image search multiple times, create a buffer for the second image so it will be faster.

    test_image := ImagePutBuffer("test_image.png")
    xy := pic.ImageSearch(test_image)
    ImageShow(pic)
    MouseMove xy[1], xy[2]