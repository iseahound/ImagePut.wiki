Let's start with the example from [here](https://www.autohotkey.com/docs/v2/lib/Gui.htm#ExImageViewer) that uses [Gui.AddPicture](https://www.autohotkey.com/docs/v2/lib/GuiControls.htm#Picture):

![1](https://github.com/iseahound/ImagePut/assets/9779668/3bee23fe-b482-4027-9a69-ffedd94159c3)

And compare that with ImagePut:

![Animation](https://github.com/iseahound/ImagePut/assets/9779668/1eaac5e9-6cbe-450d-9684-d2c608817ab4)

Wow! What a difference.

    #Requires AutoHotkey v2.0
    #include ImagePut.ahk

    image := FileSelect(,, "Select an image:", "Images (bmp; *.dib; *.rle; *.jpg; *.jpeg; *.jpe; *.jfif; *.gif; *.emf; *.wmf; *.tif; *.tiff; *.png; *.ico; *.heic; *.hif; *.webp)")

    ; Make the GUI resizable and not affected by DPI scaling.
    app := Gui("-DPIScale +Resize")

    ; Sets the image filepath as the window title.
    app.Title := image

    ; Create a dummy text control to repurpose for ImagePut's functionality.
    display := app.Add("Text", "xm+0")

    ; Must resize the viewable area of the control.
    display.move(,,ImageWidth(image), ImageHeight(image))

    ; Use ImagePut to create a child window, and set the parent as the text control.
    image_hwnd := ImageShow(image,, [0, 0], 0x40000000 | 0x10000000,, display.hwnd)

    ; Show the image
    app.Show("xCenter y0 AutoSize")