### Instructions

1. Download and extract the [zip file](https://github.com/iseahound/ImagePut/archive/refs/heads/master.zip).

2. Double click demo.ahk

OR

Download the latest release here: https://github.com/iseahound/ImagePut/releases

### Manual

1. Save and rename [this file](https://raw.githubusercontent.com/iseahound/ImagePut/master/ImagePut%20(for%20v1).ahk) to ImagePut.ahk

2. Create a new AutoHotkey script in the same directory as ImagePut.ahk
```
#Include ImagePut.ahk

; Capture a portion of the screen
ImagePutFile([200, 200, 100, 100])
```

3. You should see a new file!

### Overview list:

Accepts:

* base64
    * URI
* buffer
* clipboard
    * CF_BITMAP
    * CF_DIB
    * CF_DIBV5
    * png
* cursor
* dc
* desktop
* file
    * bmp, dib, rle
    * jpg, jpeg, jpe, jfif
    * gif
    * tif, tiff
    * png
    * ico (untested)
* hBitmap
* hex
* hIcon
* monitor
* pdf
    * file
    * url
* RandomAccessStream
* screenshot
* stream
   * IStream
   * IWICStream
   * MemoryStream
   * Anything that inherits from IStream
* sprite
   * file
   * url
* url
* wallpaper
* wicBitmap
   * Only certain 32-bit compatible formats
* window
    * window title
    * ahk_id
    * ahk_class
    * ahk_exe
    * ahk_pid
    * ahk_group
    * Any combination of the above
    * `A` Current Active Window
    * hwnd

Supported encodings / compression formats are listed under file. 

Outputs:
* ImagePutBase64(image, extension, quality)
* ImagePutBitmap(image)
* ImagePutBuffer(image)
* ImagePutClipboard(image)
* ImagePutCursor(image, xHotspot, yHotspot)
* ImagePutDC(image, alpha)
* ImagePutDesktop(image)
* ImagePutFile(image, filepath, quality)
* ImagePutHBitmap(image, alpha)
* ImagePutHex(image, extension, quality)
* ImagePutHIcon(image)
* ImagePutRandomAccessStream(image, extension, quality)
* ImagePutScreenshot(image, alpha)
* ImagePutStream(image, extension, quality)
* ImagePutURI(image, extension, quality)
* ImagePutWallpaper(image)
* ImagePutWICBitmap(image)
* ImagePutWindow(image, title, pos, style, styleEx, parent)
* ImageShow(image, title, pos, style, styleEx, parent)

See Details: [Input Types & Output Functions](https://github.com/iseahound/ImagePut/wiki/Input-Types-&-Output-Functions)
[ImageEqual(images*)](https://github.com/iseahound/ImagePut/wiki/Input-Types-&-Output-Functions#imageequalimages)
[ImageDestroy(image)](https://github.com/iseahound/ImagePut/wiki/Input-Types-&-Output-Functions#imagedestroyimage)

Extra Functions:

* ImageWidth(image)
* ImageHeight(image)
* ImageDestroy(image)
* ImageEqual(images*) - Any number of images to compare.