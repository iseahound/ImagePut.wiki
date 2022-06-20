## Buffers

Use ImagePutBuffer to create a pixel buffer.
    
    pic := ImagePutBuffer(0)                                   ; Screen Capture
    pic := ImagePutBuffer("A")                                 ; Window Capture
    pic := ImagePutBuffer("cats.jpg")                          ; Open a file
    pic := ImagePutBuffer([200, 200, 30, 50])                  ; Screenshot
    pic := ImagePutBuffer({window: "A", crop: [0, 0, 50, 50]}) ; Window + Crop area 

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

Converts an (x, y) coordinate into a color.

    ; Get color from (x, y)
    pic := ImagePutBuffer("https://picsum.photos/300/300")
    MsgBox % "The color at (100, 100) is " pic[100, 100]

    ; Set color at (x, y)
    pic[100, 100] := 0xFF0000 ; Red
    MsgBox % "The new color at (100, 100) is " pic[100, 100]

    ; Make the red pixel easier to see.
    pic[101, 101] := pic[101, 100] := pic[100, 101] := 0xFF0000
    pic.show() ; or ImageShow(pic)

## PixelSearch

Check if the image contains a color. If the color is found, returns the first [x, y].

    ; Search image for 0x1235FF
    pic := ImagePutBuffer("https://picsum.photos/300/300")
    pic.show() ; or ImageShow(pic)
    if xy := pic.PixelSearch(0x1235FF)
        MouseMove xy[1], xy[2]

Using variation.

    ; Search image for a color similar to 0x1235FF.
    pic := ImagePutBuffer("https://picsum.photos/300/300")
    if xy := pic.PixelSearch2(0x1235FF, 100) ; variation of 100.
    {
        MsgBox % "The color found is " pic[xy*]
        pic.show() ; or ImageShow(pic)
        MouseMove xy[1], xy[2]
    }
    else MsgBox % "Try again"

The syntax `pic[xy*]` uses the unpacking operator `*` as shorthand for `pic[xy[1], xy[2]]`

## ImageSearch

Search for a sub-image. Returns [x, y] of the first match.

    pic := ImagePutBuffer(0) ; Virtual screen
    pic.show() ; or ImageShow(pic)
    if xy := pic.ImageSearch("test_image.png") 
        MouseMove xy[1], xy[2]

Cache the sub-image into a buffer for 2+ calls.

    pic := ImagePutBuffer(0) ; Virtual screen
    subimage := ImagePutBuffer("test_image.png") ; File -> Buffer
    pic.show() ; or ImageShow(pic)
    if xy := pic.ImageSearch(subimage)
        MouseMove xy[1], xy[2]