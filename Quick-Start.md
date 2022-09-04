### Instructions

1. Download and extract the [zip file](https://github.com/iseahound/ImagePut/archive/refs/heads/master.zip).

2. Double click demo.ahk

OR

Download the latest release here: https://github.com/iseahound/ImagePut/releases

### Manual

1. Save and rename [this file](https://raw.githubusercontent.com/iseahound/ImagePut/master/ImagePut%20(for%20v1).ahk) to ImagePut.ahk

2. Create a new AutoHotkey script in the same directory as ImagePut.ahk
```
#Include *i ImagePut.ahk          ; Rename from ImagePut (for v1).ahk
#Include *i ImagePut (for v1).ahk ; If you forgot to rename it

; Show an image from url
hwnd := ImageShow("https://picsum.photos/200")

; Press Win + c to capture screen to file
#c:: filepath := ImagePutFile(0)  ; , ImageShow(filepath)

; Capture the current window and save it to desktop and clipboard.
#s:: ImagePutClipboard(ImagePutFile("A", A_Desktop))
```

3. You should see a randomly generated image on screen. Press `Win` + `c` or `Win` + `s`.

## Overview list:

#### Accepts:

* base64
    * URI
* buffer
* clipboard
    * CF_BITMAP
    * CF_DIB
    * CF_DIBV5
    * png
    * gif (implemented, not activated)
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
* object
    * `.hwnd`
    * `.pBitmap`
* pdf
    * file
    * url
* RandomAccessStream
* screenshot
* stream
    * IStream
    * IWICStream
    * MemoryStream
    * FileStream
    * Anything that inherits from IStream
* sprite
    * file
    * url
* url
* wallpaper
* wicBitmap
    * Only certain 32-bit compatible formats
* window
    * `A` - Current Active Window
    * window title
    * ahk_id
    * ahk_class
    * ahk_exe
    * ahk_pid
    * ahk_group
    * Any combination of the above
    * hwnd

Supported encodings / compression formats are listed under file.

Known Issue: If there is a file and window with the same name, the file will always be resolved first. Use `ImageShow({window: MyHwnd})` to select the window.

#### Outputs:

* ImagePutBase64(image, extension, quality)
* ImagePutBitmap(image)
* ImagePutBuffer(image)
* ImagePutClipboard(image)
* ImagePutCursor(image, xHotspot, yHotspot)
* ImagePutDC(image, alpha)
* ImagePutDesktop(image)
* ImagePutExplorer(image, default)
* ImagePutFile(image, filepath, quality)
* ImagePutHBitmap(image, alpha)
* ImagePutHex(image, extension, quality)
* ImagePutHIcon(image)
* ImagePutRandomAccessStream(image, extension, quality)
* ImagePutSafeArray(image, extension, quality)
* ImagePutScreenshot(image, alpha)
* ImagePutStream(image, extension, quality)
* ImagePutURI(image, extension, quality)
* ImagePutWallpaper(image)
* ImagePutWICBitmap(image)
* ImagePutWindow(image, title, pos, style, styleEx, parent)
* ImageShow(image, title, pos, style, styleEx, parent)

#### See Details: [Input Types & Output Functions](https://github.com/iseahound/ImagePut/wiki/Input-Types-&-Output-Functions)

#### Extra Functions:

* ImageWidth(image)
* ImageHeight(image)
* ImageDestroy(image)
* ImageEqual(images*) - Any number of images to compare.

#### See Details: [Cropping and Scaling Images](https://github.com/iseahound/ImagePut/wiki/Crop,-Scale,-&-Other-Flags#crop)

#### See Details: [PixelSearch and ImageSearch](https://github.com/iseahound/ImagePut/wiki/PixelSearch-and-ImageSearch#pixelsearch)