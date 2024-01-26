Let's start with the example from [here](https://www.autohotkey.com/docs/v2/lib/Gui.htm#ExImageViewer) that uses [Gui.AddPicture](https://www.autohotkey.com/docs/v2/lib/GuiControls.htm#Picture):

![1](https://github.com/iseahound/ImagePut/assets/9779668/3bee23fe-b482-4027-9a69-ffedd94159c3)

And compare that with ImagePut:

![Animation](https://github.com/iseahound/ImagePut/assets/9779668/1eaac5e9-6cbe-450d-9684-d2c608817ab4)

Wow! What a difference.

```
ImageShow(image,
          ,[0, 0],0x40000000 | 0x10000000,,Pic2.hwnd)