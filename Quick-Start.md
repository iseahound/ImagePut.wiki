## Getting the Latest Version (Method #1)

1. Download a copy of the repository as a [zip file](https://github.com/iseahound/ImagePut/archive/refs/heads/master.zip).
2. Extract. 
3. Double click demo.ahk. Choose whichever version of AutoHotkey you prefer. You should see the following dancing GIF. Right click the GIF to close. (It's a bit tricky since there are transparent frames.)

![cute anime girl dancing.gif](https://user-images.githubusercontent.com/9779668/218520443-129c64e1-42ae-4bfc-8fbc-94a7d40c9634.gif)

## Stable Release (Method #2)

Download the latest stable release here: https://github.com/iseahound/ImagePut/releases

## Copy the script file (Method #3)

1. 
    1. AutoHotkey v1: Save and rename this [file](https://raw.githubusercontent.com/iseahound/ImagePut/master/ImagePut%20(for%20v1).ahk) as ImagePut.ahk 
    2. AutoHotkey v2: Download this [file](https://raw.githubusercontent.com/iseahound/ImagePut/master/ImagePut.ahk) as ImagePut.ahk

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

3. Run the above script. You should see a randomly generated image on screen. Press `Win` + `c` or `Win` + `s` to activate the hotkeys.

## Accepted Image Types (or Image "Formats"):

* base64
    * URI
* bitmap (pBitmap)
* buffer
    * ptr, stride, height
    * ptr, width, height
    * ptr, size, stride
    * ptr, size, width
    * ptr, size, height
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
    * gif (supports animations)
    * emf (read only)
    * wmf (read only)
    * tif, tiff
    * png
    * ico (read only)
    * heic, hif
    * webp (read only, supports animations)
    * avif, avifs (read only)
    * **The following formats are rendered:**
        * pdf
        * svg
* hbitmap
* hex
* hicon / hcursor
* hwnd
* monitor
* object
    * `.pBitmap`
    * `.hwnd`
    * `.ptr`
* randomaccessstream
* screenshot
    * `[x, y, w, h]`
    * `[x, y, w, h, window]` - Relative to a window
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
* wicbitmap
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

#### See Details: [Input Types & Output Functions](https://github.com/iseahound/ImagePut/wiki/Input-Types-&-Output-Functions#input-types)

Supported encodings / compression formats are listed under file.

No set order of evaluation is guaranteed. To see the current order of evaluation, please look at the function ImageType on the latest version of ImagePut.

> Known Issue: If there is a file and window with the same name, the file will always be resolved first. Use `ImageShow({window: MyHwnd})` to select the window.

## Complete Function List

* [ImagePutBase64(image, extension?, quality?)](https://github.com/iseahound/ImagePut/wiki/Input-Types-&-Output-Functions#imageputbase64image-extension-quality)
* [ImagePutBitmap(image)](https://github.com/iseahound/ImagePut/wiki/Input-Types-&-Output-Functions#imageputbitmapimage)
* [ImagePutBuffer(image)](https://github.com/iseahound/ImagePut/wiki/Input-Types-&-Output-Functions#imageputbufferimage) - Creates a pixel buffer for PixelSearch and ImageSearch. 
* [ImagePutClipboard(image)](https://github.com/iseahound/ImagePut/wiki/Input-Types-&-Output-Functions#imageputclipboardimage)
* [ImagePutCursor(image, xHotspot?, yHotspot?)](https://github.com/iseahound/ImagePut/wiki/Input-Types-&-Output-Functions#imageputcursorimage-xhotspot-yhotspot)
* [ImagePutDC(image, alpha?)](https://github.com/iseahound/ImagePut/wiki/Input-Types-&-Output-Functions#imageputdcimage-alpha)
* [ImagePutDesktop(image, title?, pos?, style?, styleEx?, parent?, playback?, cache?)](https://github.com/iseahound/ImagePut/wiki/Input-Types-&-Output-Functions#imageputdesktopimage-title-pos-style-styleex-parent-playback-cache)
* [ImagePutEncodedBuffer(image, extension?, quality?)](https://github.com/iseahound/ImagePut/wiki/Input-Types-&-Output-Functions#imageputencodedbufferimage-extension-quality)
* [ImagePutExplorer(image, default?)](https://github.com/iseahound/ImagePut/wiki/Input-Types-&-Output-Functions#imageputexplorerimage-default)
* [ImagePutFile(image, filepath?, quality?)](https://github.com/iseahound/ImagePut/wiki/Input-Types-&-Output-Functions#imageputfileimage-filepath-quality)
* [ImagePutHBitmap(image, alpha?)](https://github.com/iseahound/ImagePut/wiki/Input-Types-&-Output-Functions#imageputhbitmapimage-alpha)
* [ImagePutHex(image, extension?, quality?)](https://github.com/iseahound/ImagePut/wiki/Input-Types-&-Output-Functions#imageputheximage-extension-quality)
* [ImagePutHIcon(image)](https://github.com/iseahound/ImagePut/wiki/Input-Types-&-Output-Functions#imageputhiconimage)
* [ImagePutRandomAccessStream(image, extension?, quality?)](https://github.com/iseahound/ImagePut/wiki/Input-Types-&-Output-Functions#imageputrandomaccessstreamimage-extension-quality)
* [ImagePutSafeArray(image, extension?, quality?)](https://github.com/iseahound/ImagePut/wiki/Input-Types-&-Output-Functions#imageputsafearrayimage-extension-quality)
* [ImagePutScreenshot(image, alpha?)](https://github.com/iseahound/ImagePut/wiki/Input-Types-&-Output-Functions#imageputscreenshotimage-alpha)
* [ImagePutSharedBuffer(image, name?)](https://github.com/iseahound/ImagePut/wiki/Input-Types-&-Output-Functions#imageputsharedbufferimage-name)
* [ImagePutStream(image, extension?, quality?)](https://github.com/iseahound/ImagePut/wiki/Input-Types-&-Output-Functions#imageputstreamimage-extension-quality)
* [ImagePutUri(image, extension?, quality?)](https://github.com/iseahound/ImagePut/wiki/Input-Types-&-Output-Functions#imageputuriimage-extension-quality) - Uniform Resource Identifier
* [ImagePutUrl(image, extension?, quality?)](https://github.com/iseahound/ImagePut/wiki/Input-Types-&-Output-Functions#imageputurlimage-extension-quality) - Uploads to Imgur.
* [ImagePutWallpaper(image)](https://github.com/iseahound/ImagePut/wiki/Input-Types-&-Output-Functions#imageputwallpaperimage)
* [ImagePutWICBitmap(image)](https://github.com/iseahound/ImagePut/wiki/Input-Types-&-Output-Functions#imageputwicbitmapimage)
* [ImagePutWindow(image, title?, pos?, style?, styleEx?, parent?, playback?, cache?)](https://github.com/iseahound/ImagePut/wiki/Input-Types-&-Output-Functions#imageputwindowimage-title-pos-style-styleex-parent-playback-cache)


#### Extra Functions:

* [ImageShow(image, title?, pos?, style?, styleEx?, parent?, playback?, cache?)](https://github.com/iseahound/ImagePut/wiki/Input-Types-&-Output-Functions#imageshowimage-title-pos-style-styleex-parent-playback-cache) - Basically shows the image without the window border. Great for animated GIFs.
* ImageWidth(image)
* ImageHeight(image)
* ImageDestroy(image) - Cleans up the effects of any of the above output functions. Pass in the return values to destroy the image.
* ImageEqual(images*) - Compare any number of images.

#### See Details: [Cropping and Scaling Images](https://github.com/iseahound/ImagePut/wiki/Crop,-Scale,-&-Other-Flags#crop)

#### See Details: [PixelSearch and ImageSearch](https://github.com/iseahound/ImagePut/wiki/PixelSearch-and-ImageSearch#pixelsearch)